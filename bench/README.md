# Benchmark

Ingest and query times of `search`, `hybrid` and `hirsel.ai/vector@1` over one Store of generated rows.
Each row has 64 words and a 384-dimension embedding.

```sh
hirsel build bench --release -o build/search-bench
mkdir -p build/run && cd build/run
../search-bench load 10000
../search-bench search-visible 10000 100
```

`load ROWS` writes the rows in durable transactions of 128, builds the indexes, then times 100 queries
of each kind in the same process. Kinds that end in `-visible` rank only a list of permitted keys, drawn
at random with a fixed seed. They run at 10, 100, 1,000 and 10,000 keys, up to ROWS, with 10 queries at the
largest size.

`KIND ROWS KEYS` opens the Store that `load` left and times the first query, when no page has been read
yet. KEYS is 0 for `search`, `vector` and `hybrid`.

Stdout has the best 10 keys of every query, which depend only on ROWS. The line on stderr has the times.
There, `write_ns` leaves out making the rows, and `recall_percent` compares `vector`, which reads 8 of 64
clusters, with the exact ranking. The keys printed for `vector` are the exact ones.

Use `filters ROWS KEYS STRIDE` in a new directory to compare dense and
compressed ordinal filters. For example, `search-bench filters 10000 120 1024`
uses an ordinal of 1024 times the row key. Each of 100 queries draws 120 keys
and forms two masks of 80, with 40 in common. The timer includes intersecting
the two prebuilt masks and running the filtered BM25 query. The dense path
probes the right bitset for each sorted left ordinal and sets matching bits
in a new result. The compressed path intersects two Roaring sets. Both forms
alternate first position and must return the same ordered keys, passages
and scores. Use stride 1 for a compact domain.

Use `phrases ROWS WORDS` to time phrase queries over rows of WORDS words with
positions, in a table of their own. The first run in a directory writes the
rows, and later runs only query them. Each kind makes 100 queries of two or
three words of one row, once to read the pages and once timed: `phrase` takes
neighbours, `phrase-apart` takes words a quarter of the row apart, and `must`
requires the words of `phrase` anywhere. Stdout has every hit's key and score.
Run it at 64 words and at 1000, because the cost of checking a phrase grows
with the row.
