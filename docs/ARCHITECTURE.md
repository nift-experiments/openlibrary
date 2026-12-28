# Architecture — faithful migration

This repository contains **two independent Nift v4.24.0 projects** that jointly
publish one cohesive Open Library catalogue website:

| Project | Routes | Record families |
|---|---|---|
| `works-and-authors/` | `/`, `/works`, `/works/<work-id>`, `/authors`, `/authors/<author-id>`, `/about`, `/rights`, `/developers`, `/search` | Works + authors |
| `editions/` | `/books`, `/books/<edition-id>` | Editions |

Each project has its own `.nift/config.json`, `.nift/tracked.json`, generated
page contexts, search source shards, route shards and `public/` output tree.
There is no cross-project Nift dependency: both projects can be prepared,
built, targeted and verified independently.

## Publication model

```
pinned Open Library dumps
        │  tools/fetch_data.py (outside git /data/raw)
        ▼
Go preparation engine (tools/prepare_go)
  streaming gzip parsing, 8-worker ingest, 256 hash buckets,
  author/work/edition relationship join, cross-project summaries,
  per-record JSON contexts, tracked registry, search/route shards,
  gzipped relationship indexes, redirects map
        ├─ works-and-authors/generated/data/records/{works,authors}/<shard>/<id>.json
        │  works-and-authors/.nift/tracked.json
        │  works-and-authors/generated/{search,routes}/...
        └─ editions/generated/data/records/books/<shard>/<id>.json
           editions/.nift/tracked.json
           editions/generated/{search,routes}/...
        ▼
Nift v4.24.0 (two independent projects)
  readable faithful templates + shared partials + one CSS asset
  public/ HTML per project
        ▼
Unified serving layer tools/serve.py
  /works,/authors → works-and-authors/public
  /books → editions/public
  /assets,/sitemap-index.xml,/sitemaps/* → unified paths
  /api/search → sharded SQLite FTS5
  redirects → snapshot redirects map + incremental overlay
```

## Faithful design choices

- Explicit work, author and edition templates preserve familiar Open Library
  fields, identifiers, provenance and cross-links with semantic HTML.
- Contexts keep readable field names and complete metadata; templates display
  every preserved category and preserve missing-data handling.
- Record routes use canonical `names` without leading slash in Nift
  (`works/OL…W` → `/works/OL…W`) so targeted builds address actual tracked
  routes: `nift build works/OL…W`.
- `incremental-mode: modified` is the default persistent local configuration;
  `template-engine: vm` is selected after benchmark comparison (vm/legacy
  comparison evidence retained in `benchmarks/`).
- Cover images and book files are never fetched; cover identifiers are text.

## Agent-optimised sibling

`nift-experiments/openlibrary-agent` contains the same verified corpus and
functionality, but uses compact context keys, a single shared record template
for all three record families, compact section/row representation, sharded
search/index sources, explicit relationship indexes and `hybrid` portable
incremental mode. The faithful templates remain deliberately more explicit for
human readability.
