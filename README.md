# Search

- [Search](search/) (`hirsel.ai/search`) ranks Store table rows with BM25 and BM25F, with token filters, fuzzy and prefix matching, and weighted snippets.
- [Hybrid](hybrid/) (`hirsel.ai/hybrid`) runs BM25 and `hirsel.ai/vector@1` nearest-neighbor legs in one transaction and fuses them by exact weighted RRF or calibrated scores, and fuses ranked lists by exact RRF.

[`bench`](bench/) times ingest and queries. It is not published.

Run both packages' laws.

```sh
hirsel test search --all --frozen --grant Clock --grant Random --grant Tasks -j 2
hirsel test hybrid --all --frozen --grant Clock --grant Random -j 2
```
