---
title: Repo overview
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- overview
scope: .
id: t-0001
status: done
intention: What does this project do and how is it organized?
created: "2026-05-22"
updated: "2026-05-22"
---

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### What is pg_deltax?

pg_deltax (DeltaX) is a PostgreSQL extension written in Rust (pgrx 0.17) providing columnar compression and time-series management. It offers an open-source alternative to TimescaleDB or ClickHouse for analytics workloads while keeping data in standard PostgreSQL tables. Supports PG 17-18.

### Key Capabilities

- **Automatic partitioning**: Converts tables to PARTITION BY RANGE on a timestamp column
- **Columnar compression**: Compresses older partitions with type-specific codecs (Gorilla for floats, DeltaVarint for integers, Dictionary for strings, etc.)
- **Transparent decompression**: Custom scan nodes decompress on-the-fly during queries
- **Background worker**: Runs every 60s for partition maintenance, auto-compression, and retention

### Directory Structure

- `src/` - Core Rust extension code
  - `lib.rs` - Entry point, GUC registration, hooks
  - `partition.rs` - Partition lifecycle management
  - `catalog.rs` - Metadata tables CRUD
  - `compress.rs` - Compression orchestration (160KB)
  - `compression/` - Codec implementations (gorilla, integer, dictionary, bitpacked, boolean, lz4)
  - `scan/` - Custom scan nodes for transparent decompression
    - `hook.rs` (207KB), `path.rs` (122KB) - Planner/executor integration
  - `worker.rs` - Background worker
  - `copy.rs`, `copyparquet.rs` - Data loading including Parquet support
- `tests/` - Python integration tests (pytest + psycopg)
- `docker/` - Dev and production Dockerfiles
- `clickbench/`, `rtabench/`, `jsonbench/` - Benchmark harnesses
- `dev/docs/` - Architecture docs (ARCHITECTURE.md, COLUMNAR_STORAGE.md, PERF_IMPROVEMENTS.md)

### Data Model

Two catalog tables:
- `deltax_deltatable` - Per-managed-table metadata (time column, intervals, compression config, retention)
- `deltax_partition` - Per-partition metadata (range bounds, compression state, sizes)

Compressed data stored in `_deltax_compressed.<partition_name>` companion tables.

### Build System

All builds via Docker through Makefile. Key targets: `make build`, `make test`, `make integration-test`, `make clippy`.

## Relations

- [[t-0002-data-flow-write-path]] — Data flow: write path (partitioning, parquet import)
- [[t-0003-data-flow-read-path]] — Data flow: read path (custom scan nodes)
- [[t-0004-compression-deep-dive]] — Compression deep-dive (codecs)
- [[t-0005-background-worker]] — Background worker
- [[t-0006-build-test-workflow]] — Build & test workflow (benchmarks)
- [[t-0007-bloom-filters]] — Bloom filters
- [[t-0008-statistics-collection]] — Statistics collection
- [[t-0009-blob-cache]] — Blob cache
- [[t-0010-sql-functions-api]] — SQL functions API
