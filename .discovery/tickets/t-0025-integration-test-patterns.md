---
title: Integration test patterns
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0025
status: done
parents:
- t-0006
intention: How do pytest fixtures manage container lifecycle? What patterns are used in conftest.py? How is test isolation achieved?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Findings

### Container Lifecycle (`tests/conftest.py`)

**Session-scoped `pg_container` fixture** (lines 16-83):
- Starts Docker container with `pg_deltax` image on port 15432 (configurable via `PG_DELTAX_PORT`)
- Waits for PG readiness via `pg_isready` polling (30s timeout)
- Configures `shared_preload_libraries=pg_deltax` and `wal_level=logical`
- Sets `--shm-size=1g` for parallel hash joins
- Teardown removes container unless `KEEP_CONTAINER` env var set

**Coverage mode support**: If `PG_DELTAX_COV_CONTAINER` is set, reuses an existing container managed by Makefile.

**Benchmark persistence**: `BENCH_PERSIST` env var mounts a named volume for data reuse across runs.

### Test Isolation

**`db` fixture** (lines 116-142):
- Creates fresh database per test with UUID-based name (`test_<uuid12>`)
- Installs `pg_deltax` extension
- Yields connection
- Drops database on teardown

**`postgres_db` fixture** (lines 144-168):
- Connects to shared `postgres` database (where background worker operates)
- Tests must manage their own table cleanup
- Resets `pg_deltax.mock_now` GUC on teardown for deterministic time testing

### Key Patterns

1. **Two-tier isolation**: Session container + per-test database
2. **UUID naming**: Prevents collisions for parallel test execution
3. **Mock time support**: `pg_deltax.mock_now` GUC enables deterministic time-based tests
4. **Admin connection helper**: `_admin_conn()` for DDL operations with autocommit

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete
