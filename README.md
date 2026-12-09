# Search

- [Search](search/) (`hirsel.ai/search`) ranks Store table rows with BM25 and BM25F, with token filters, fuzzy and prefix matching, and weighted snippets.
- [Hybrid](hybrid/) (`hirsel.ai/hybrid`) runs BM25 and `hirsel.ai/vector@1` nearest-neighbor legs in one transaction and fuses them by exact weighted RRF or calibrated scores, and fuses ranked lists by exact RRF.

Run both packages' laws with Hirsel 0.5.0 or later.

```sh
hirsel test hybrid --locked --backend cranelift,llvm -j 2
hirsel test search --locked --backend cranelift,llvm -j 2
```
