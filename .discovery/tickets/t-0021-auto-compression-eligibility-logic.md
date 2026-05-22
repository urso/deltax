---
title: Auto-compression eligibility logic
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0021
status: done
parents:
- t-0005
intention: How does auto_compress_partitions decide which partitions to compress? What criteria (age, activity, size)?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0005-background-worker]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete

## Findings

Location: `/Users/urso/workspace/src/github.com/xataio/pg_deltax/main/src/compress.rs:3685-3725`

### Eligibility Criteria

`auto_compress_partitions` uses three criteria to determine compression eligibility:

1. **compress_after must be set** (line 3686-3688): If the deltatable has no `compress_after` interval configured, no partitions are compressed.

2. **order_by or segment_by must be defined** (line 3691-3693): Compression requires at least one of these to be non-empty.

3. **Age-based eligibility** (line 3696-3705): A partition is eligible when:
   - `is_compressed = false`
   - `range_end < now() - compress_after`

### What is NOT considered

- **Size**: No size threshold
- **Activity**: No check for recent writes/reads
- **Row count**: No minimum row requirement

### Summary

The logic is purely time-based: once a partition's time range has fully passed beyond the `compress_after` interval, it becomes eligible. This is a simple, predictable policy that compresses all "old enough" partitions regardless of their size or activity.
