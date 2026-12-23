# Hybrid retrieval, exact

The `hybrid` module in `hirsel.ai/hybrid` retrieves the rows of a `store`
table by BM25 (`hirsel.ai/search@1`) and by nearest neighbor
(`hirsel.ai/vector@1`) together. `hybrid.query` runs both legs in one
transaction and fuses them; `hybrid.fuse` fuses ranked key lists by exact
reciprocal rank fusion and reads no store.

## Visibility and citations

Prefer one Store database and index set per tenant. `Filter` and
`allows` are relevance filters. Whole-corpus scores and IVF probes can
depend on rows outside those filters.

For finer access rules call
`hybrid.query_visible(tx, s, table, keys, space, text, q, k, params, fusion, read)`.
The text index must belong to `table`. Supply the keys authorized in this
snapshot, a `vector.Space`, a `vector.Embedding` query and a reader
returning the source revision and optional `vector.Stored` for each row.
Both legs see the same key set. Only current embeddings of the right
space can rank. A row without a current embedding can still match text.

Each `VisibleHit` gives the key, source revision, best matching passage
ordinal (`None` for a vector-only hit), both ranks and the fused score.
Resolve citations in this transaction or recheck authorization and
revision before displaying source text later. Retrieve a page ending
at rank k by asking for k and dropping the earlier hits. Both legs are
complete before fusion, so earlier pages keep their order and scores
on the same snapshot. A change to permissions requires a new query.
Each leg reads the visible keys directly. Timing can vary with other
data in the Store.

## Dual-leg queries

Call `hybrid.query(tx, key, s, ann, text, q, k, params, fusion, filter,
ordinal)` with a `store.Tx` from `store.run` or `store.look`, a search
index `s` and a vector index `ann` on the same table: `Flat(v)` for an exact
form A index, `Ivf(v, probes)` for a form B index read with `probes` probes.
`key` is the table's key codec, `filter` a `vector.Filter`, and `ordinal`
the vector index's ordinal function. It returns at most `k` rows, best
first, each a `hybrid.Fused` with the row's key, its best BM25 passage (0
when only the vector leg found it), its one-based rank in each leg or 0, and
its fused score.

Both legs read in `tx`, so they see the same state, the transaction's own
writes included. Each leg reads `hybrid.depth(k)` = max(4k, 100) rows
before fusion, never just `k`: a row ranked below `k` in both legs can
still fuse to the top, and a leg cut at `k` would lose it. The BM25 leg
ranks each row by its best passage (`search.query_groups`) and the vector
leg is `vector.query` or `vector.query_ivf`; both keep only the rows
`filter` admits under `ordinal`. A row either leg returns is a candidate,
including one only the vector leg found.

`fusion` is one of:

- `Rrf(c, lexical, vector)`: a row scores `lexical / (c + lexical rank) +
  vector / (c + vector rank)`, a leg that did not return it adding nothing.
  Weights and `c` are `u64`, and scores compare as exact fractions, as
  `fuse` compares them.
- `Calibrated(lexical, vector)`: each leg's scores are min-max normalized
  over the rows it returned, its best to 1 and its worst to 0 (all 1 when
  its scores are equal), and a row scores `lexical · l + vector · v`, a leg
  that did not return it giving 0. The weights must be finite and
  nonnegative, or the query returns `Weights`.

Equal fused scores rank in increasing order of the key's encoded bytes.
The query fails with `Store` for a search error and `Vector` for a vector
error, such as a code of the wrong length.

The legs cost what `search.query_groups` and the vector query cost at
`depth(k)` rows; fusion encodes each candidate's key once and sorts at most
`2 · depth(k)` candidates.

## Fusing

Call `hybrid.fuse(key, c, lists, k)`. `lists` holds the keys of each input
list, best first. `key` is the key codec of the rows, usually the table's:
`store.key_codec(t)` for the table, or `store.primary_key(ix)` for an
index on it. It returns
at most `k` hits, best first. Each hit holds the row's key and its rank in
each list, from 1, or 0 where the list does not hold the row.

A row's score is the sum of `1 / (c + rank)` over the lists that hold it.
`c` is the usual RRF constant; 60 is common. Any `u64` is allowed, and
`c + rank` never overflows.

A row's rank in a list is its first position there. A repeat of a key later
in the same list adds nothing.

## Exactness

Scores are compared as exact fractions, never as floats, so a fused order
does not depend on rounding. Equal scores rank in increasing order of the
key's encoded bytes under `key`, so one set of lists gives one order.

For example, with `c = 1`, a row ranked 2nd in one list and 5th in another
scores `1/3 + 1/6 = 1/2` and ties a row ranked 1st in one list only. At
`c = 2^64 - 1`, ranks `(1, 4)` score `(2c + 5) / (c² + 5c + 4)` and beat
ranks `(2, 3)`, `(2c + 5) / (c² + 5c + 6)`, by a margin no `f64` can hold.

## Cost

With `n` distinct rows across `m` lists, fusion encodes each input key
once, computes each row's fraction once, and sorts the `n` rows. Each
comparison multiplies two fractions of at most `2m` limbs each.

## Laws

- `dual_leg_query_fuses_oversampled_legs` indexes 155 rows whose BM25 and
  exact vector ranks are fixed by construction, five of them holding no
  query term, and checks every hit's key, ranks and score for weighted RRF
  at `c = 60` and `c = 0`, calibrated fusion, `k` of 1, 25, 26 and 200, and
  with and without a prefilter, against legs sorted and fused by hand. A
  leg cut at `k`, at 4k without the floor of 100 or at 100 without 4k fails
  it.

- `hand_fusions` checks fused orders and ranks worked out by hand: a
  three-way tie at `c = 1`, one of them a sum over two lists; ranks
  `(1, 4)` above `(2, 3)` at `c = 60` and `c = 2^64 - 1`, with ties at
  `1 / (c + 1)` broken by key, not by list order; cuts at `k` inside a
  tied group; and a repeated key counted once.
