---
title: Build & test workflow
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- build
scope: Makefile,tests/,docker/
id: t-0006
status: done
parents:
- t-0001
intention: How to build, test, and run benchmarks?
created: "2026-05-22"
updated: "2026-05-22"
---

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete

## Findings

All builds run inside Docker containers via the Makefile.

### Docker Images (docker/)
- `Dockerfile.dev` - Development image with Rust toolchain and pgrx CLI
- `Dockerfile` - Multi-stage production image (compile then runtime with just PostgreSQL + extension)
- `Dockerfile.coverage` - Instrumented build for coverage reports

### Core Build Commands
- `make dev-image` - Build dev Docker image (required first)
- `make build` - Compile the extension
- `make image` / `make image-fresh` - Build production runtime image

### Testing Commands
- `make test` - Run pgrx unit tests (PG 17 default, use `PG_MAJOR=18` for PG 18)
- `make clippy` - Rust linter including test code
- `make integration-test` - Python integration tests (pytest) against PG 17 & 18
- `make coverage` - Unit test coverage report to coverage/html/
- `make coverage-all` - Unit + integration test coverage

### Integration Test Infrastructure (tests/)
- Uses pytest + psycopg, fixtures in conftest.py manage Docker container lifecycle
- `pg_container` fixture: starts container, waits for PG readiness, yields, tears down
- `db` fixture: creates fresh test database with extension per test
- Container listens on port 15432, uses `shared_preload_libraries=pg_deltax`
- Env vars: `PG_DELTAX_IMAGE`, `KEEP_CONTAINER`, `BENCH_PERSIST`

### Running PostgreSQL for Manual Testing
- `make run` - Start PostgreSQL with extension on port 5432
- `make psql` - Connect to running instance
- `make run-sql SQL="SELECT 1"` - Build, run SQL, show output + logs, teardown
- `make logs` / `make logs-all` / `make logs-follow` - View container logs

### Benchmark Commands
Local Docker benchmarks:
- `make bench-clickbench` / `make bench-clickbench-keep` - ClickBench benchmark
- `make bench-rtabench` / `make bench-rtabench-keep` - RTABench (plain PG vs pg_deltax)
- `make bench-timescaledb` - Compare with TimescaleDB
- `make bench-all` - Run all benchmarks and compare

EC2 benchmarks (see clickbench/, rtabench/, jsonbench/ folders):
- Full ClickBench: `make -C clickbench setup EC2=<ip>`, `make -C clickbench bench EC2=<ip>`
- Full RTABench: `make -C rtabench setup EC2=<ip>`, `make -C rtabench bench EC2=<ip>`
- JSONBench: `make -C jsonbench setup EC2=<ip>`, `make -C jsonbench bench EC2=<ip>`

### Key Test Files
- test_partitioning.py, test_functions.py, test_worker.py - Core functionality
- test_compression.py - Columnar storage compression tests
- test_logical_replication.py - Replication tests
- bench_clickbench.py, bench_rtabench.py - Benchmark harnesses
