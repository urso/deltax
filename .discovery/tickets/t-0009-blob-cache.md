---
title: Blob cache
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0009
status: done
parents:
- t-0001
intention: How does the decompression cache work?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0001-repo-overview]]

## Findings

The blob cache is a process-shared decompression cache that stores detoasted compressed segment blobs in PostgreSQL shared memory.

### Location
- `src/blob_cache/mod.rs` - public API and GUC handling
- `src/blob_cache/storage.rs` - shared memory storage backend

### Key Design

**Cache Key** (12 bytes): `(companion_oid, segment_id, col_idx)` - uniquely identifies a compressed column blob within a partition's companion table.

**Architecture**:
- Uses PostgreSQL DSA (Dynamic Shared Area) for allocations within named shmem
- Sharded with LWLocks (configurable via `pg_deltax.blob_cache_shards`, default power-of-two up to 1024)
- Per-shard hash buckets (256 per shard) with chained entries
- Per-shard LRU list for eviction

**API** (`mod.rs:109-127`):
- `get_pinned(key)` - lookup returning `BlobCachePin` on hit; pin prevents eviction
- `insert(key, bytes)` - best-effort insert after cache miss
- `stats()` - global counters for monitoring

**Configuration** (`mod.rs:136-203`):
- `pg_deltax.blob_cache_mb`: `0` = disabled, `-1` = auto (25% RAM, clamped 256-4096 MiB), `N` = explicit MiB
- Size resolved once per process via `OnceLock`

**Eviction** (`storage.rs:960-1013`):
- LRU eviction from shard tail when capacity exceeded
- Skips pinned entries (in-use by active queries)
- Triggered during `insert()` when soft cap or DSA allocation fails

**Invalidation**: None explicit. Stale entries (after recompress) become unreachable because `companion_oid` changes when companion table is recreated; they age out via LRU.

**Monitoring**:
- `pg_deltax_blob_cache_stats()` - global counters (entries, bytes, hits, misses, evictions, insert failures)
- `pg_deltax_blob_cache_shard_stats()` - per-shard diagnostics including pinned/unpinned counts

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
