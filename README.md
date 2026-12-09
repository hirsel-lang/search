# Search

- [Search](search/) (`hirsel.ai/search`) ranks Store table rows with BM25 and supports fuzzy matching and exact vector reranking.
- [Hybrid](hybrid/) (`hirsel.ai/hybrid`) fuses ranked result lists with reciprocal rank fusion.

Run both packages' laws with Hirsel 0.5.0 or later.

```sh
hirsel test hybrid --locked --backend cranelift,llvm -j 2
hirsel test search --locked --backend cranelift,llvm -j 2
```
