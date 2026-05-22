---
title: Bloom filters
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0007
status: done
parents:
- t-0001
intention: How do bloom filters accelerate queries?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0001-repo-overview]]

## Findings

### Core Implementation
- `src/bloom.rs` (lines 1-212): Standalone bloom filter implementation using double hashing
- 10 bits per element, optimal k hash functions (capped at 10), FPR ~0.8%
- Size range: 64 bytes minimum, 8KB maximum
- Uses ahash with fixed seeds for deterministic hashing across compression and query time

### Compression Phase
- `src/copy.rs:2261-2276`: `compute_segment_blooms()` builds bloom filters during segment compression
- Per-segment, per-column bloom filters stored in `<partition>_blooms` companion table
- Columns: `col_idx`, `segment_id`, `num_hashes`, `bloom_data` (bytea)
- Controlled by GUC `pg_deltax.bloom_filters` (default ON per lib.rs:218)

### Query Acceleration
- `src/scan/exec/segments.rs:1185-1327`: Bloom checks built from equality quals (Eq and InList)
- Lines 2171-2337: Bloom pruning phase loads bloom data via PK index scan on blooms table
- For each segment, if `BloomFilter::might_contain()` returns false for all values, segment is skipped
- Supports numeric/temporal types only (i16/i32/i64/f32/f64/timestamps)

### Metrics
- `segments_bloom_skipped` counter tracks segments pruned by bloom filters
- Buffer stats track `bloom_hit` and `bloom_read` for I/O accounting
- EXPLAIN output shows bloom skip counts alongside minmax/valbitmap stats

### How It Accelerates Queries
1. During scan planning, equality predicates (WHERE col = X or col IN (...)) generate BloomCheck entries
2. Before decompressing segments, bloom filters are loaded from companion table
3. Segments where the bloom filter definitively excludes the query value are skipped entirely
4. This avoids decompressing and scanning segments that cannot contain matching rows

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
