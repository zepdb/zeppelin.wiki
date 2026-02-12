<p align="center">
  <img src="https://raw.githubusercontent.com/Ghatage/zeppelin/main/assets/icon.svg" alt="Zeppelin" width="128" height="128">
</p>
<h1 align="center">Zeppelin</h1>
<p align="center">
  <strong>S3-native vector search engine.</strong><br>
  Object storage is the source of truth. Nodes are stateless.
</p>

## Key Features

- **S3-Native** — All data lives in object storage (S3, GCS, Azure Blob, local filesystem). No local databases. Nodes are disposable.
- **IVF Indexing** — IVF-Flat, IVF-SQ8 (4x compression), IVF-PQ (16-32x compression), and Hierarchical ANN indexes.
- **BM25 Full-Text Search** — Inverted indexes with configurable tokenization, stemming, and multi-field `rank_by` expressions. Combine vector and keyword search.
- **Bitmap Pre-Filters** — RoaringBitmap indexes for sub-millisecond attribute filtering before vector search.
- **Strong Consistency** — WAL-based writes with CAS (compare-and-swap) on manifest. Strong or eventual consistency per query.
- **Formally Verified** — 15 TLA+ specifications verify correctness of compaction, multi-writer leases, BM25 consistency, and more.

## At a Glance

- **198 unit tests** across all modules
- **15 TLA+ specifications** with 26,000+ explored states
- **6 stress tests** and **6 end-to-end performance tests**
- Written in Rust (1.84+), async with Tokio, HTTP via Axum 0.7
- Apache 2.0 license

## Quick Links

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Docker quickstart, first API calls |
| [API Reference](API-Reference) | Complete HTTP API with JSON schemas |
| [Configuration](Configuration) | All config options, env vars, TOML format |
| [Filters](Filters) | Filter query language with examples |
| [Full-Text Search](Full-Text-Search) | BM25 ranking, tokenization, `rank_by` expressions |
| [Python SDK](Python-SDK) | Python client guide |
| [TypeScript SDK](TypeScript-SDK) | TypeScript client guide |
| [Architecture](Architecture) | System design, data flow, S3 key structure |
| [Indexing](Indexing) | Vector indexing internals (IVF, SQ8, PQ, H-ANN) |
| [WAL & Compaction](WAL-and-Compaction) | Write-ahead log, manifest, compaction pipeline |
| [Deployment](Deployment) | Docker, EC2, production tuning |
| [Contributing](Contributing) | Build, test, CI pipeline, code style |
| [Formal Verification](Formal-Verification) | TLA+ specs and findings |
| [Metrics Reference](Metrics-Reference) | All Prometheus metrics |
