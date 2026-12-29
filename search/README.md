# Lexical search

Install this package with `hirsel add github:hirsel-lang/search/search`.
Hirsel 0.5.2 or later supplies `std@1` and `store@1`.

`hirsel.ai/search@1/search` ranks the rows of a `store` table by BM25. This is form B
of a search index (STORE-SPEC §1.2 "Search form B"): a store aggregate of
statistics on the table, and a store projector that folds the table's rows
into generations of packed posting blocks, which a query reads passage at a
time with block-max bounds. A row is one or more passages; a hit is one
passage of one row.

## Visibility

Use a separate Store database with its own tables, statistics and indexes
for each tenant. Within one database, `Filter`, `allows` and group
qualifiers narrow relevance. They provide no access boundary for scores.
Whole-table queries and `statistics(s)` use the entire corpus. Other rows
can change IDF, mean passage length, prefix and fuzzy expansions and
their refusal at the expansion limit.

For finer permissions, derive a list of authorized primary keys in the
same transaction and call
`search.query_visible(tx, s, keys, clauses, k, params, qualify)`. Use a
single `Should(text)` for a text query. Boolean and phrase clauses use
the same rules as `query_boolean`. Return `Individual` for separate passage
hits, `PerRow` for the best passage of each primary key, `Group(name)` for the
best passage of each named group, or `Excluded` to skip a passage.
`query_prefix_visible`, `query_fuzzy_visible`, `query_rarest_visible` and
`snippet_terms_visible` take the same arguments as their whole-table
counterparts with `keys` inserted after `s`.

Each call deduplicates keys, skips absent rows and analyzes the remaining
source rows directly in this transaction. It uses their vocabulary,
passage counts, lengths and document frequencies, even during an index
rebuild. The result contains no corpus total, facets or cursor. Work
includes batched reads of distinct keys and analysis of visible content.
With more than 128 supplied keys the query first reads groups of 128,
256, 512 and so on, dropping each before the next. This resolves cold
paths before analysis so a restart never reanalyzes earlier groups.
The analysis pass reads at most 128 rows at once.
Only query terms and matching expansions contribute retained postings.
Scratch also holds the distinct keys, a batch of source rows, one row's
analysis and the lengths of matching passages. Snippet weights need no
retained postings. Timing can still vary with other data in the Store.
The caller must refresh authorization when it changes snapshots.

## Declaring

Call `search.declare(mut d, mut t, name, analyzer, terms)` between
`store.declare_table` and `store.finish`. `terms` is a described function
`fn(K, V) -> Result[search.Terms, Capacity]`, normally

```hirsel
type Doc: codec + send { body: String }

fn stop_words() -> List[String] {
    let mut words: List[String] = list.new()
    list.push(mut words, "the")
    words
}

fn analyzer() -> search.Tokenizer {
    search.tokenizer(stop_words())
}

fn body_terms(_id: u64, doc: Doc) -> Result[search.Terms, Capacity] {
    Ok(search.analyze(analyzer(), doc.body))
}
```

and `analyzer` is `analyzer()`.

`search.analyze` makes the whole text one passage, ordinal 0.
`search.passages(analyzer, texts)` takes `(ordinal, text)` pairs in
increasing ordinal (a text whose ordinal does not increase joins the
passage before it) and makes each one a passage; ordinals may leave gaps,
such as a line number or a section id. `search.counted(spans, terms)` builds
the analysis of a row its caller counted itself, and answers `None` for an
analysis no tokenizer could produce. `search.Term` is opaque, so these are
the only ways to make `Terms`, with `search.fields` below.
`search.postings(terms)` counts the postings
a row's analysis writes, one per distinct term per passage that holds it.

`terms` must analyze rows with the analyzer that `declare` receives, because
`query` tokenizes query text with it. An index declared with a
`search.positional` analyzer keeps positions for `Phrase` clauses, and its
`terms` must use that analyzer with `analyze` or `passages`, because a row
without positions fails its fold.

### Field boosts

`search.fields(analyzer, texts)` takes `(ordinal, text, boost)` triples,
joined into passages as `passages` joins texts, and counts each token of a
text `boost` times, in its term's frequency and in its passage's length.
BM25 over the result is simple BM25F (Robertson, Zaragoza and Taylor, 2004)
with one `k1` and `b` across fields, as Lucene's `CombinedFieldQuery`
scores: a title with boost 3 and a body with boost 1 make `red` in the
title worth three in the body, and the title's length three times its
tokens. Boosts are whole numbers, so the index keeps its integer
statistics. `fields` answers `None` for a zero boost, a frequency or length
past `u64`, or a `positional` analyzer, since a boosted token has no single
position.

`declare` puts these records on the table:

- `name.stats`, an aggregate with a corpus group, a passages group and one
  group per term, each a plain count sum. The corpus group sums the rows'
  tokens, the passages group their passages (`N`), and a term's group the
  passages that hold it, its document frequency. It changes in the same
  transaction as the row. The store records the revision of `terms`, so a
  changed analyzer, row codec or default rebuilds it at the next `Migrate`.
  Open the store with `store.bind_declaration` for this: a plain
  `store.declare` over a Directory opened from a checkpoint refuses the
  rebuild with `MigrationFault`.
- `name.tail`, a covering index keyed by the row's primary key. Each
  transaction writes a Bloom filter and a prefix-compressed term dictionary.
  Positional rows append only position deltas in dictionary order. The
  dictionary already gives each term's passages and frequencies, so the
  deltas need no second copy of the terms or counts.
- `name`, a projector over the table, with seven plain Store tables,
  including `name.docs`, which maps each generation's dense IDs to keys, and
  `name.terms`, one TermMeta row per generation and term, holding its open
  block; `name.fences`, the fences of the terms with closed blocks;
  `name.blocks`, the closed posting blocks, keyed by generation, term, and
  the block's last key and passage; `name.mentions`, each generation's
  packed row analyses and delete masks; `name.filters`, each generation's
  key filters over its mentions; and `name.positions`, which only a
  positional index fills, each generation's packed row positions.

An index written by an earlier version of this package is not read: its
tables are undeclared, so declare the projector under a new name (or drop
the old records) and let it rebuild.

### Posting blocks

A term's postings in a generation are in (key, passage) order. A key here is
the `u32` number the index gave the document, not the record's key. They are
packed in blocks of at most 128 keys and 256 postings whose encoded value is
at most 896 bytes, so the store keeps it inline. A block holds, in order:

- the LEB128 counts of its keys and postings;
- its first key, LEB128;
- a flag byte: bit 0 when some key has more than one posting, bit 1 when some
  passage is not 0;
- with more than one key, a column of the other keys, each as its gap past the
  key before it less one;
- with bit 0, each key's posting count less one, LEB128;
- with bit 1, the column of passages: the ordinal where a posting opens its
  key, else its gap past the previous passage less one;
- the column of term frequencies less one;
- the column of the passages' token counts.

A column is patched frame-of-reference (PFOR): a width byte, a LEB128 base, a
LEB128 exception count, the low `width` bits of every value less the base,
then each exception as a 2-byte little-endian index and the LEB128 bits above
`width`. The width is the one that makes the column smallest, counting the
exceptions it leaves, the wider on a tie, so one outlier costs its own
exception rather than widening all 256 postings: a column of 9-bit values
with one 30-bit value packs in about 296 bytes, not 963. A reader under a
`Filter` decodes keys and passages whole and the other two columns only at
the postings the filter keeps.

A term's TermMeta row holds its last block, the open one, with its
frontier: the few (tf, least token count) pairs, at most eight, such that
every posting has a tf at most some pair's and a token count at least its.
It also says whether blocks closed before it. A term whose postings fit one
block therefore owns exactly one row. A larger term's closed blocks go to
`name.blocks`, and its `name.fences` row holds fences over them in posting
order, each the last key and passage of a run of blocks, how many blocks the
run holds and their frontier. A fences row of several fences is at most
896 bytes: when the fences outgrow it, the neighbors covering the fewest
blocks merge, their frontiers bounded together. Only the open block grows, so a fold
page rewrites a term's fences only when one of its blocks closes; a merge,
which writes a fresh generation, writes a term that one block holds in its
TermMeta alone.

### Mentions

A mention is a mask over older generations or a row's packed analysis:
LEB128 passage count; each passage's ordinal (the first absolute, then the
gap past the previous one less one) and token count; LEB128 term count; each
term's UTF-8 length and bytes, its passage count, and per passage the
ordinal, coded as the passages', and tf less one.

### Key filters

Each fold or merge page writes a Bloom filter over every key it mentions,
keyed by the generation and the page's least key, holding its greatest key
and 10 bits per key probed 7 times (a false positive rate near 0.8%). Two
FNV-1a 64 hashes finished by SplitMix64 pick the probes. A page written again
from the same least key rebuilds the filter over every mention from it
through the greater of the two last keys.

### Positions

A positional index's generation holds one positions row per row it mentions
with a term, keyed like the mention: LEB128 term count, then per term, in the
mention's order, its UTF-8 length and bytes, its passage count, and per
passage the ordinal (coded as a mention's), the position count less one,
and the positions (the first absolute, then each gap less one). A position
counts the kept tokens before it in its passage, across every text joined
into the passage, so a dropped word separates no phrase. A merge copies a
row's positions from the newest input that mentions it.

### Generations

The projector folds any tail into a new generation and merges the oldest
generation whose rows are at most once the rows of all newer ones
(`store.Cadence(tail: 1, ratio: 1)`). At rest, each generation then holds
more rows than every newer one together, so `G` live generations hold at
least `2^G - 1` folded rows: `G <= floor(log2(R + 1))` for `R` folded rows,
or one. Store's maintenance enforces it; a step can leave a due merge
pending until the next.

Writes that outpace the projector cannot grow the count past 8
(`generations: 8`): at 8 live generations a due tail stays in the tail,
where readers read it, and the step merges the run closest to due instead
(STORE-SPEC §1.14 "The cap"). At the 3.9 MiB T0 measured per extra
generation, the 7 generations past the first hold at most 27.3 MiB
(28,626,125 bytes), plus an open merge's output, which no reader reads.

The runner's head steps the projector as `store.tend(mut db, limits)` quanta,
and a program without a runner calls `tend` itself until `store.idle(debt)`
(STORE-SPEC §1.14 "Driving", §11.12a). A present row writes
`search.postings` postings toward `limits.postings`, one per distinct term
per passage that holds it, so a page of long multi-passage rows ends after
as few rows as its postings allow, and a merge page counts the same.
Rows written since its last published generation are its tail, which a
query scores from the rows themselves, so a query always sees every row its
transaction sees, its own writes included. `search.rebuild(mut db, s)`
rebuilds the statistics and requests a rebuild of the generations;
`store.index_build_step` finishes the statistics. `statistics(s)` returns
the store's aggregate handle.

### Residency

`search.set_residency(mut db, s, r)` sets every table `declare` derived for
`s` to `store.Residency` `r` (`Memory` or `Tiered`): `name.stats`,
`name.terms`, `name.fences`, `name.blocks`, `name.mentions`,
`name.filters` and `name.positions`, each through `store.set_residency`. The source table and any other index on it keep
their own residency, so a table that a query scans in full, such as a
symbol table under a gram band, stays Memory while its postings go Tiered.
Each change is its own schema commit; if one fails, calling again finishes
the rest. Only a disk store holds Tiered tables, and a store with one needs
a step budget on every `store.run` and `store.look`. Queries return the same
hits, passages and score bits under either residency.

## Tokenizer

The analyzer segments Unicode scalars using a lexical subset of the Unicode
18.0 UAX #29 word boundary rules. It joins letters and decimal numbers,
consecutive Katakana, and runs bridged by ExtendNumLet characters such as
underscore. Word_Break mid-letter and mid-number punctuation joins compatible
neighbors. A single quote can end a Hebrew word, and double quotes can bridge
Hebrew letters. Extend marks stay in the word and do not affect neighboring
boundaries. Format and ZWJ characters are skipped. Unclassified letters
and decimal digits each form a word, with their following Extend marks.
Other punctuation, emoji, and whitespace separate words. A connector-only
run produces no token. The analyzer does not use dictionary segmentation.

After segmenting, the analyzer applies full default, locale-independent case
folding using mappings C and F in Unicode `CaseFolding.txt`. For example,
`Straße` becomes `strasse` and final sigma becomes sigma. It applies no
canonical normalization. Each stop-list
entry is segmented and folded the same way, and each resulting word is removed
from both document and query tokens, before any token filter runs. Pass an empty list to keep every token.
Postings store term frequency. `search.positional(analyzer)` also records each
token's position, which only `Phrase` clauses read, in a table of its own.

The analyzer also drops every folded term longer than
`search.MAX_TERM_BYTES` (255) UTF-8 bytes; `search.max_term_bytes(analyzer,
n)` sets the bound to `n`. The bound counts folded bytes: `ǰ` is two bytes
but folds to `j` and a combining caron, three. A dropped term is dropped whole, like
Lucene's `LengthFilter`, not split into prefixes: a byte split could end
mid-scalar, and its fragments would be terms no word holds that collide with
real ones and inflate their document frequencies. Like a stop word, a dropped
term counts in no passage's length and matches no query.

### Token filters

`search.filtered(analyzer, filter)` passes each kept word through `filter`
after the analyzer's earlier filters; `search.tokenizer` starts with none.
Filters are deterministic functions of one word, so documents and queries
analyzed by the same analyzer agree. The length bound applies to the
filtered term, and a word a filter empties is dropped.

- `AsciiFold` folds each scalar that Apache Lucene 10.3.2's
  `ASCIIFoldingFilter` folds (1,242 of them, `search/folding.hirsel`) to its
  ASCII letters, lowercased, and drops combining diacritical marks (U+0300
  to U+036F). `café`, `cafe` plus a combining acute, and fullwidth `ｃａｆｅ`
  all become `cafe`. Other scalars stay.
- `Porter2` stems each word with the Snowball English (Porter2) stemmer
  from Snowball 3.2.1, exceptions included: `connections` becomes
  `connect`, `generously` becomes `generous`. Like Snowball, it reads a
  scalar other than an ASCII letter as a consonant, so put `AsciiFold`
  first to stem accented words as their plain spellings. `AsciiFold` then `Porter2` makes `cafés` the term
  `cafe`, while `Porter2` alone makes it `café`.

Changing an index's analyzer changes its terms: declare the new analyzer
and rebuild.

## Querying

Call `search.query(tx, s, text, k, params, allows)` with a `store.Tx` from
`store.run` or `store.look`, so entry and query bodies can call it. It needs
no `waits`. A `search.Hit` is a row's `key`, the `passage` ordinal and its
`score`; a row may place several passages. Only allowed rows rank. To filter on the row's value, fetch the row in `allows` through the
same `tx`. `allows` is asked only for rows that would enter the top `k`, so
it may be asked fewer times than there are matches. The query returns at
most `k` hits, best first. `allows` answers for a key, so all its passages
share the answer; `search.query_groups` and `search.query_rarest` ask
`qualify(key, passage)` for each passage. Missing query terms
contribute nothing, and repeated query terms score once.

`search.query_filtered(tx, s, text, k, params, filter, ordinal, allows)` ranks
only the rows a `search.Filter` holds. Use `Every` for all rows, `Only(bits)`
for dense ordinals in a `std.bitset`, or `Sparse(rows)` for a compressed set
of u32 ordinals. With `hirsel.ai/collections` bound as `collections`, pass
`Sparse(collections.roaring.intersect(tenant, category))` to require both
sets. Combine ordinals assigned by the same `ordinal(key)` function. They
need not follow posting order. The index resolves generation-local document
IDs to primary keys before calling it. Ordinals outside the bitset length or
above the maximum u32 for `Sparse` are excluded. Statistics stay those of the
whole corpus. A row outside the filter is never scored or passed to `allows`,
though a posting block's keys and passages are read whole.

`search.query_boolean(tx, s, clauses, k, params, filter, ordinal, allows)`
ranks the passages that match a list of `search.Clause`s, each over the
terms its text analyzes to. A matching passage holds every `Must` term, no
`MustNot` term and every `Phrase`'s terms at consecutive positions, and,
when no clause is `Must` or `Phrase`, some `Should` term. It scores as BM25
over its `Must`, `Phrase` and `Should` terms in first-appearance order, each
once; `MustNot` terms are not scored. A `Must` term no passage holds, or a
term both required and excluded, gives an empty result. `query_filtered` is
`query_boolean` with one `Should` clause. A `Phrase` on an index without
positions answers `Missing("name.positions")`.

Each term contributes

```text
log(1 + (N - df + 0.5) / (df + 0.5)) *
tf * (k1 + 1) / (tf + k1 * (1 - b + b * dl / avgdl))
```

`N` is the passages and `avgdl` their mean token count, `df` the passages
holding the term, and `dl` and `tf` the passage's, all over every row the
transaction sees, passages with no terms included. Eligibility changes which rows can rank. It does not change
their scores. Defaults are `k1 = 1.2` and `b = 0.75`. The `bm25` constructor
accepts finite `k1 >= 0` and `0 <= b <= 1`.

Equal scores rank in increasing primary key order, the order of the table's
key codec bytes, then in increasing passage. One store state therefore gives
one result.

While the statistics build, a query answers `NotReady` with their name.
Before the projector first publishes, a query scores every row.

Use `search.query_rarest` when a predicate requires every analyzed term to
occur. A missing term gives an empty result. The least frequent term supplies
the candidates and the BM25 score, with ties between terms resolved by query
order. The caller's predicate still verifies each candidate that can rank.

`search.rank(texts, text, params)` ranks a list of strings without a store. A hit's
key is the string's position.

## In-memory indexes

A `MemoryIndex` is an immutable index of documents with one or more text
fields, for a corpus that is built once and then only read. It needs no store.

```hirsel
let Some(take builder) = search.memory_builder(analyzer, search.defaults(), [2.0f32, 1.0f32]) else {
    fail("a field boost is negative or not finite")
}
let mut pages = take builder
for page in site {
    search.memory_add(mut pages, [clone(page.title), clone(page.body)])
}
let index = search.memory_index(take pages)
let hits = search.memory_query(index, "block max", 20)
```

The boosts name the fields: one text per boost, in the same order, and each
field's score is multiplied by its boost. The BM25 parameters are fixed when
the index is built. A hit's `document` counts the documents in the order they
were added, so the caller keeps their titles and paths in a list of its own.
A changed corpus is a new index.

`memory_query_clauses` takes `Required`, `Optional` and `Excluded` clauses. A
clause applies to each word of its text, and a document holds a word when any
of its fields does. A required word that no document holds matches nothing,
and neither does a query of excluded words alone. A repeated word scores each
time. The index keeps no positions, so there is no phrase clause.

A document's score is the `f32` sum of BM25 over its words and fields, with
each field's length rounded to one byte and its statistics taken over that
field alone. For the same terms, the hits, their order and the bits of every
score are those of Tantivy 0.27 with one segment: a sum of three or more
`f32`s depends on their order, so a query adds them in the order Tantivy does.

A posting takes eight bytes: its document and its precomputed term-frequency
factor. A query skips blocks of 128 postings whose best score cannot reach the
hits it already has.

## Fuzzy and prefix queries

`search.query_fuzzy(tx, s, text, k, max_edits, prefix_len, max_expansions, params, allows)`
uses Optimal String Alignment distance on the analyzed query and corpus
terms. Insertions, deletions, substitutions and adjacent transpositions
operate on Unicode scalars. Each query token's first `prefix_len` scalars
must match exactly, up to the length of the token. The query accepts up to
two edits and a budget of up to 1,024 distinct expanded terms. Exceeding
the expansion budget returns `TooManyExpansions`. Rows rank first by
their closest matching term, then by BM25 within that distance tier.

`search.query_prefix(tx, s, text, k, max_expansions, params, allows)` reads
the last word of `text` as a prefix, as a search box does while its user
types. Every other word analyzes as in `query`. The last word is case folded
and passes the analyzer's filters except `Porter2`, since a stem of a
partial word need not prefix the stem of the whole one; a stop word there
adds nothing. Every live term starting with that prefix, the prefix itself
included, joins the query, read from the statistics in one range scan. Rows
rank by BM25 over all the terms, each counted once with its own inverse
document frequency, like `query` over the completions spelled out. More than
`max_expansions` (at most 1,024) completions return `TooManyExpansions`,
never a truncated list. Over a `Porter2` index, a prefix matches the stored
stems: `connecti` finds no row whose only term is `connect`.

To fuse BM25 with nearest-neighbor search, use `hybrid.query` in
[`hirsel.ai/hybrid`](../hybrid/), which runs both legs over one table in one
transaction.

## Snippets

`search.snippet(analyzer, terms, document_text, max_chars)` returns a
`search.Snippet` of a hit's document that shows why it matched. `query` and
`Hit` carry no snippet: fetch the row and call `snippet` with the analyzer
the index uses, so the stop words, case folding and filters match.
`terms` are analyzed query terms with positive weights, normally
`search.snippet_terms(tx, s, query_text)`: each distinct term the query
analyzes to, weighted by its inverse document frequency over the index, as
BM25 weighs it. Compute them once per query and reuse them for every hit;
`snippet` itself reads no store, so a hit's snippet costs no round trip.

The analyzer tokenizes the document once. A document word counts when it
analyzes to one of `terms`. Among windows that begin and end on counted
words and span at most `max_chars` Unicode scalars, from the first word's
first scalar to the last word's last, `snippet` picks the one whose
distinct terms weigh the most, so one rare term beats two common ones that
together weigh less. Weights are summed in the order of `terms` for every
window, so windows over the same terms tie exactly, and ties go to the
earliest window. With no counted word, the window starts at the document's
first word.

The excerpt runs from the window's first word through the last document
word, stop words included, that ends within `max_chars` scalars of the
window's start. It begins and ends on word boundaries, never inside a word
or a UTF-8 sequence, and leading or trailing punctuation outside those words
is dropped. `Snippet.text` is the excerpt with `…` before it when a word
precedes it and after it when a word follows it; the ellipses do not count
toward `max_chars`. `start` and `end` are the excerpt's byte range in the
document, and `spans` the byte range of each counted word inside it, in
order, for a caller to highlight. A document with no words gives empty text
and no spans. If the first word alone is longer than `max_chars`, the text
is `…` and the range is empty.

## Cost

A write analyzes the old and the new row and changes the groups of the
terms that differ. The corpus group is one row, so every insert, delete and change of
a token count rewrites it, and the store's one writer serializes those
writes. A projector step folds a page of changed rows into a generation,
recording each row's mention and appending the page's postings to each
term's open block, reading and rewriting each term's TermMeta row once per
page however many of the page's rows hold the term, and its fences row only
when a block closes.
A merge writes the newest mention of each key into one generation, and its
page's postings the same way.

A query reads one group per distinct query term and scores the tail's rows.
Then it reads each live generation's TermMeta row, and the fences row of a
term with closed blocks, for each query term, and takes the generation's
ceiling: per term the greatest contribution over its open block's and its
fences' frontiers, raised by 2^-48 to cover the rounding between a frontier pair and
the pairs it dominates, summed in query order. It visits the generations by
ceiling, highest first, so the `k`-th score rises early; once the heap is
full, a generation whose ceiling is below the `k`-th score, and every one
after it, is passed without reading its blocks. In each
generation it visits, it reads the query terms'
postings in windows, each ending at the least last key and passage of the
fences the terms stand in (block-max, as Lucene's MaxScoreBulkScorer reads it). A
window whose blocks' bounds, summed in query order, cannot reach the `k`-th
score is passed without reading a block. Otherwise the terms split as
MaxScore splits them: those whose bounds together cannot place a row are
read only at rows the others hold, and only when the row can still enter.
Bounds are exact: a block's bound is the greatest contribution over its
frontier of term frequencies and least token counts, and a bound equal to
the `k`-th score prunes only passages that rank after its key and passage, so pruning
never drops a row that form A would rank. A row that would enter the top
`k` is checked against the tail's keys and every newer generation's
mentions before `allows`: the key filters of each newer generation are read
once per query, and the mentions they may hold are fetched in one
`store.fetch_many`, so a candidate no newer generation mentions costs no
fetch past its filters' false positives.

A Boolean query skips a generation without a required term and stops in
one once a required term's postings end. Its rarest required term leads,
and the others are read only at the passages that term holds. `MustNot` terms
bound the windows, and their blocks are read only at a passage that would
enter. A phrase reads a candidate's positions row only when the candidate
would enter, after its terms and exclusions hold. It checks the whole packed
row once and then decodes only the phrase's words. A query without a phrase
reads no positions.

Each query scores every row in the unprojected tail. Projector steps move those rows into generations that the query can prune.

## Laws

- `snapshot_bm25` checks fixed Python reference scores to an absolute
  tolerance of `1e-9`. It covers exact filtering, ties, a row with no terms,
  duplicate query terms, deletes, overwrites, aborted writes and retained
  snapshots.
- `filtered_top_k` checks every eligibility mask for the six-row fixture and
  every limit from zero to seven against the Python ranking.
- `bm25_histories` runs seeded histories of puts, overwrites with the same
  body, deletes of present and absent rows, rebuilds and build steps over
  rows of one or more lines, each line a passage. Each query runs inside the
  writing transaction or through a look after it, and must equal the
  model's brute force: every present row's lines tokenized and scored with
  arithmetic written in the test over passages, sorted by score, key and
  passage, and cut at `k`, with the same keys, passages and score bits. The
  law fails if no query had a tie across the `k` boundary, none met a build,
  or no row had zero terms.
- `memory_index_matches_plain_bm25` builds in-memory indexes of random
  two-field corpora of up to 1,500 documents and asks each for random mixes of
  required, optional, excluded, repeated and absent words, some of which differ
  only past their eighth byte or outside ASCII. The hits must be
  the documents the clauses allow, ranked by BM25 computed in the law from
  word counts, to a relative tolerance of `1e-5`.
- `porter2_matches_snowball_vocabulary` stems 5,376 words of snowball-data's
  English vocabulary, every eighth word and each word an exception or
  special prefix names, and requires Snowball's own output for each, plus
  eight accented words against the Snowball-generated Python stemmer. The
  stemmer matched all 42,649 words when it was written.
- `ascii_fold_matches_lucene_foldings` folds every scalar in Lucene's
  `TestASCIIFoldingFilter.testAllFoldings` and requires its ASCII, lowercased.
- `query_prefix_matches_spelled_out_completions` requires each prefix query
  to rank as `query` does over the completions the fixture spells out: the
  prefix's own term, multibyte and case-folded completions, a term just past
  the range, a deleted term and a stop word as the last word. The expansion
  budget must refuse at one fewer than the completions and at 1,025.
- `bm25f_field_boosts_rank_as_hand_counted_analyses` indexes articles with a
  title boosted 3 over a body and requires `query` to rank as brute-force
  BM25 over the same rows counted by hand, score bits included. `fields`
  must refuse a zero boost, an overflowing length and a positional analyzer.
- `snippet_weighs_terms_by_inverse_frequency` checks `snippet_terms`'
  weights against inverse document frequencies computed by hand over the
  fixture, then that a later rare term beats an earlier common one, that two
  common terms beat one rarer one, and the hand-counted byte range and spans
  across a two-byte scalar.
- `snippet_best_window`, `snippet_multibyte`, `snippet_no_match` and
  `snippet_stop_words` check hand-counted snippets with equal weights: a later window with more
  distinct terms beats an earlier match, scalars rather than bytes bound the
  window across Greek and emoji, an unmatched document gives its head with
  `…`, and stop words never count toward the window.
- `block_max_differential` runs seeded Boolean queries (`+` Must, `-` MustNot,
  phrases and plain Should words) on a positional index, over 2,400 multi-line rows
  with a skewed vocabulary, so a term spans several blocks, with projector
  pages of 1 to 300 rows and a `Limits.postings` drawn from 1 to 4,096,
  so fold and merge pages stop mid-pass and mid-merge on either, replayed pages
  (an open merge's output again from its start, and every mentioned row
  folded again), rebuilds, filters and `k` from 0 to 129. Each query, inside
  the writing transaction or through a look, must equal the same
  brute-force ranking exactly, the model applying the clauses to its own
  token lists. At each idle,
  `check_integrity` recomputes the index (O2): every generation's TermMeta
  and fences rows and blocks decode, within the page caps, fence counts and
  frontiers,
  to exactly its mentions' postings; each key's newest mention is its row's
  fresh analysis; each generation's key filters hold every key it mentions;
  its positions rows are exactly its mentions with terms, with their terms,
  passages and term frequencies; the live postings are a fresh fold's, as many as
  `search.postings` counts for the rows; and the statistics'
  sums are the live passages, tokens and each term's postings. The live
  generations must also meet the cadence's bound. Each history also drives
  a disk twin through the same writes, projector steps, replays and
  rebuilds; after its first publish `search.set_residency` makes the twin's
  derived tables Tiered, and every few rounds the twin cuts, closes and
  reopens, so its pages are read Cold from its packs. Every query on the
  twin must equal the in-memory store's hits, keys, passages and score bits
  (O3). Every look on the twin is also held to a fault budget: the frames
  its transaction loaded from packs (`store.tiered_faults`) are at most two
  per index row the query's own trace says it read (statistics totals,
  TermMeta and fences fetches, the closed blocks of each fence it scored,
  key filter rows, mention fetches, positions rows)
  plus one root per derived table it touched, since the fixture's trees are
  at most three pages tall. The first history ends by giving every row 20
  passages of `red` and querying it Cold for its top 1, which scores one
  fence of a term that spans dozens of blocks. The law fails if no history
  published, merged, rebuilt, tied two passages of a row, reached idle,
  replayed a merge and a generation, stopped a fold page on its postings
  limit, reopened its Tiered twin or loaded a
  Cold frame in a look. It also fails if a query without a phrase read a
  positions row, if no phrase query verified a generation's candidate, or if
  under 1,000 (candidate, newer generation) pairs were masked or over 2% of
  them fetched a mention the generation lacks.
- `packed_phrases_match_decoded_positions` checks every phrase of two or three
  words of a small vocabulary against rows of one to four passages, on the
  packed positions and on the lists decoded from them. Each row is also
  truncated, extended and altered at every byte, and whatever the decoder
  refuses must be refused.
- `index_power_cut` stops a simulated disk before each write or barrier of a
  fold, merge and checkpoint in turn, cuts its power, and reopens the store.
  Term, phrase and Boolean queries must then rank exactly the committed rows
  as brute force does, before and after the build finishes, and
  `check_integrity` must pass. A snapshot held across the merge keeps
  finding the older rows.
- `inline_split_crossings` folds 300 rows under 404-byte keys a page at a
  time, so `red` and `shrink` grow one open block, close blocks, and
  coarsen past the fences a fences page holds, and each `soloI`, a term of
  one row, owns exactly its TermMeta row. Deleting all but two `shrink` rows
  and merging must leave `shrink` one open block again. Each stage must pass `check_integrity`
  and equal brute-force BM25.
- `packed_scores_rank_parity` projects 150 rows that carry their own
  analyses, with term frequencies 1 to 10^6, token counts 1 to 10^9, ties
  and a partial last block for every term, and checks each query against a
  brute-force BM25 over those analyses, scores and key order exactly. The
  outliers must pack as exceptions in at least one block.
- `term_bound_drops_long_terms` checks hand-derived tokens at the 4-byte
  and default 255-byte bounds, including a term that folding pushes over,
  and an unsorted, repeated stop list. Over an index with an 8-byte bound,
  `query` and `query_rarest` must equal brute-force BM25 over the analyses
  without the dropped terms, including queries that name a dropped term.
- `ceiling_skips_generations` fills the eight-generation cap with seven
  low-scoring generations of split terms and one high-scoring generation.
  The top five must equal brute-force BM25, with no block reads in the
  low-scoring generations.
- `sparse_filter_ranks_filtered_rows` filters 2,048 projected rows and four
  tail rows to 0.5% of their keys, requires the hits to equal brute-force
  BM25 over the filter's rows, and reads each block at most once. A `Phrase`
  on this index, which keeps no positions, must be refused even at `k = 0`.
- `posting_block_varint_refuses_tenth_octet_overflow` corrupts a block's
  unit count, posting count and key length with a varint past 64 bits, and
  a column's exceptions with an index past the block, a zero high part and a
  high part past 64 bits, and requires the query to refuse each.
