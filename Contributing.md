# Contributing

## Prerequisites

- **Rust 1.84+** — `rustup update stable`
- **Docker** — For running MinIO in integration tests
- **S3 access** — For running integration tests against real S3 (or use MinIO)

## Building

```bash
cargo build            # Debug build
cargo build --release  # Release build
```

## Running Tests

### Unit tests (no S3 required)

```bash
cargo test --lib
```

### Integration tests (requires MinIO)

```bash
# Start MinIO
docker run -d \
  -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  minio/minio server /data --console-address ":9001"

# Create test bucket
docker run --rm --network=host minio/mc \
  alias set local http://localhost:9000 minioadmin minioadmin && \
  mc mb local/zeppelin-test

# Run integration tests
TEST_BACKEND=minio \
TEST_S3_BUCKET=zeppelin-test \
MINIO_ENDPOINT=http://localhost:9000 \
MINIO_ACCESS_KEY=minioadmin \
MINIO_SECRET_KEY=minioadmin \
cargo test --test storage_tests
```

Or use Docker Compose:

```bash
docker compose -f docker-compose.test.yml up
```

### Test categories

| Category | Command | S3 Required | Description |
|----------|---------|-------------|-------------|
| Unit | `cargo test --lib` | No | Module-level tests |
| Integration | `cargo test --test storage_tests` | Yes | S3 storage operations |
| Stress | `cargo test --test stress_tests` | Yes | Concurrent writes, large batches |
| E2E | `cargo test --test e2e_perf_tests` | Yes | Full lifecycle, compaction |
| FTS | `cargo test --test fts_*` | Yes | Full-text search integration |
| Property | (in unit tests) | No | Proptest-based property tests |
| Benchmarks | `cargo bench` | No | Criterion benchmarks |

### Test harness

All integration tests use `TestHarness` from `tests/common/harness.rs`:

- Creates a random UUID prefix for S3 key isolation
- Each test gets its own "namespace" within that prefix
- Cleanup happens on `Drop` — the harness deletes all test data
- Connects to real S3 or MinIO (no mocks)

```rust
#[tokio::test]
async fn test_example() {
    let harness = TestHarness::new().await;
    let ns = harness.create_namespace("test-ns", 4, DistanceMetric::Cosine).await;
    // ... test logic
}
```

## Code Style

### Error handling

- Use `thiserror` for error types
- Every module's errors are variants in `ZeppelinError`
- Never swallow errors — propagate or crash

### Logging

- Use `tracing` with structured fields
- Prefer `tracing::info!(namespace = name, count = n, "message")` over format strings
- Use `#[instrument]` on async functions

### Async

- All I/O is async via `tokio`
- No blocking calls on async threads
- Use `tokio::spawn` for background work

### Storage

- Nothing above `src/storage/` touches `object_store` directly
- All S3 operations go through `ZeppelinStore`
- Tests use real S3/MinIO — no mocks for storage

### Types

- Prefer strong types and newtypes over raw strings/numbers
- Use `#[must_use]` on functions that return values that shouldn't be ignored
- Use `bytes::Bytes` for data passing between layers

## CI Pipeline

The CI runs on every push to `main` and on PRs:

| Job | What it does |
|-----|-------------|
| **check** | `cargo check --all-targets` |
| **clippy** | `cargo clippy --all-targets -- -D warnings` |
| **unit-tests** | `cargo test --lib -- --nocapture` |
| **integration-tests** | MinIO + `cargo test --test storage_tests` |
| **coverage** | LLVM code coverage → Codecov |
| **docker-build** | `docker build -t zeppelin:ci .` |
| **fmt** | `cargo fmt --all -- --check` |

## PR Checklist

Before submitting a PR:

- [ ] `cargo check --all-targets` passes
- [ ] `cargo clippy --all-targets -- -D warnings` passes
- [ ] `cargo fmt --all -- --check` passes
- [ ] `cargo test --lib` passes (unit tests)
- [ ] New code has unit tests
- [ ] Integration tests pass if storage logic changed
- [ ] No new dependencies without justification
- [ ] Error types use `thiserror` and map to appropriate HTTP status codes
- [ ] Logging uses `tracing` with structured fields

## Project Structure

```
src/
├── main.rs              # Entry point
├── config.rs            # Configuration
├── types.rs             # Core types
├── error.rs             # Error types
├── metrics.rs           # Prometheus metrics
├── query.rs             # Query execution engine
├── storage/             # S3 / object store wrapper
├── wal/                 # Write-ahead log
│   ├── writer.rs        # Fragment writing
│   ├── manifest.rs      # Manifest management
│   ├── fragment.rs      # Fragment format
│   └── lease.rs         # Writer lease protocol
├── namespace/           # Namespace CRUD
├── index/               # Vector indexing
│   ├── ivf_flat/        # IVF-Flat index
│   ├── hierarchical/    # Hierarchical ANN
│   ├── quantization/    # SQ8 and PQ
│   ├── bitmap/          # Bitmap pre-filters
│   └── f16_storage.rs   # Half-precision storage
├── compaction/          # WAL → segment compaction
├── cache/               # Local disk cache
├── fts/                 # Full-text search
│   ├── tokenizer.rs     # Tokenization pipeline
│   ├── bm25.rs          # BM25 scoring
│   ├── inverted_index.rs# Inverted index
│   ├── rank_by.rs       # RankBy expressions
│   └── wal_scan.rs      # WAL BM25 scanning
└── server/              # HTTP server
    ├── routes.rs        # Route definitions
    └── handlers/        # Request handlers
tests/
├── common/              # Shared test utilities
│   ├── harness.rs       # TestHarness
│   ├── vectors.rs       # Test data generation
│   └── server.rs        # Test server setup
├── storage_tests.rs     # Integration tests
├── stress_tests.rs      # Stress tests
├── e2e_perf_tests.rs    # E2E performance tests
└── fts_*.rs             # FTS tests
```
