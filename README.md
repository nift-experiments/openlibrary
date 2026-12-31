# Open Library — faithful Nift v4.24.0 migration experiment

Unofficial Nift Labs migration of public Open Library bibliographic metadata
into a static catalogue built with **official Nift v4.24.0**. Not affiliated
with or endorsed by Open Library or the Internet Archive.

## Corpus

- Pinned Open Library monthly bulk snapshot **2026-11-30**: works, editions,
  authors, redirects and deletes dumps (17,847,234,489 compressed bytes,
  SHA-256 checksums in `docs/DATA-AND-RIGHTS.md`).
- Verified census (`evidence/census.json`): **42,129,289 works**,
  **57,378,709 editions**, **15,635,340 authors** = **115,143,338 canonical
  records**; 0 duplicates/invalid JSON; 3,825,385 deleted keys excluded;
  1,844,015 resolved redirects (26 unresolved) handled by the serving layer.
- 41,991,489 works have linked editions; 15,225,484 authors have linked works;
  42 missing work→author refs, 1,215 missing edition→work refs and 374 missing
  edition→author refs are handled as unlinked references.

## Two independent Nift projects

| Project | Routes | Families |
|---|---|---|
| `works-and-authors/` | `/`, `/works`, `/works/<id>`, `/authors`, `/authors/<id>`, `/about`, `/rights`, `/developers`, `/search` | works + authors |
| `editions/` | `/books`, `/books/<id>` | editions |

Each project has its own `.nift/config.json`, tracked registry, contexts,
search/route shards, build commands and `public/` output. A unified serving
layer (`tools/serve.py`) routes canonical URLs to the correct project without
copying output trees, serves redirects and proxies the local SQLite FTS5
search API.

## Reproduce

```sh
python3 tools/fetch_data.py --dest /data/raw/ol_dump_2026-11-30
python3 tools/prepare.py --binary-only
python3 tools/prepare.py --raw /data/raw/ol_dump_2026-11-30 --mode faithful --workers 8 --bucket-workers 4
NIFT_BIN=/root/bin/nift-4.24.0 python3 tools/build.py --cold --clean-output --skip-prepare --skip-search --skip-sitemaps
python3 tools/build_search.py --shards 8
python3 tools/build_sitemaps.py
python3 tools/verify.py --sample 240
python3 tools/serve.py --port 8080
```

See `docs/ARCHITECTURE.md`, `HANDOVER.md`, `MIGRATION.md`, `benchmarks/` and
`verification/` for measured results and evidence. Raw snapshots, generated
contexts, output trees, search databases and `.nift` build caches are not
committed.

## Licence

Experiment code: AGPL-3.0-or-later. Upstream Open Library attribution is
preserved; metadata rights and exclusions are described in
`docs/DATA-AND-RIGHTS.md` and `ATTRIBUTION.md`.

## Campaign results summary

- **Round 5 (P0 monthly):** genuine partition-0 Oct→Nov reconciliation matched an independent clean November build exactly for all contexts, 23,025,941 search rows, logical routes, 1,844,015 redirects, 769 sitemaps and 1,029,772 target/base rendered outputs (+9,035 unchanged samples); 7/7 negative controls. Apply 3,504 s + post-apply 2,318 s; single Linode/1024 GB volume ~US$9.84, cumulative ≈US$76.86. See `evidence/r5/README.md` and `HANDOVER.md`.

Evidence is retained in `evidence/` and the published report is at
https://lab.nift.dev/sites/openlibrary/.

- Verified full-snapshot census: **115,143,338** canonical records
  (42,129,289 works, 57,378,709 editions, 15,635,340 authors), 0 duplicate or
  invalid records; 1,844,041 redirects (26 unresolved) and 3,825,385 deletes
  excluded from record pages.
- Both migrations were fully built and verified at 10k, 100k and 1M subset
  scales. At 1M scale (1,317,411 pages per migration): faithful complete pipeline
  301.6 s (prepare 72.3 s, Nift 159.3 s, search 62.1 s, sitemaps 7.9 s); agent
  pipeline 522.5 s (prepare 87.2 s, Nift 361.5 s, search 65.3 s, sitemaps 8.5 s).
  All verification checks passed.
- Native targeted builds on the 100k fixture: single work/author/edition/home
  pages 7–12 ms warm; 1,000 targets 0.77 s faithful / 1.13 s agent.
- Known-change incremental publication (100k): 1,000 work edits propagated to
  linked editions and authors in 16.2 s faithful / 17.8 s agent across
  preparation apply, targeted Nift builds, sharded FTS5 search updates and
  incremental sitemaps; 1,000 edition additions in 8.9 s / 9.3 s. All reverts
  restored baseline output hashes.
- Interrupted builds (SIGINT/SIGTERM/SIGKILL) recovered to byte-identical
  output; hybrid portability was verified across a relocated checkout and a
  second Linode (88,040-page no-op with 0 rebuilt after timestamp refresh).
- Full 115M-page output builds were not completed within the campaign's time and
  storage envelope; this limitation and the measured scaling evidence are
  documented in the report and `HANDOVER.md`.
