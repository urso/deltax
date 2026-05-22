---
title: Parallel scan coordination
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0017
status: done
parents:
- t-0003
intention: How does DeltaXAppend coordinate parallel workers via DSM? How are segments distributed?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0003-data-flow-read-path]]

## Findings

### DSM Structure for Parallel DeltaXAppend

The coordination uses `DeltaXAppendPState` (src/scan/exec/decompress.rs:238):

```rust
#[repr(C)]
pub(crate) struct DeltaXAppendPState {
    pub(crate) next_segment: AtomicU64,      // shared cursor
    pub(crate) total_segments: u64,          // set by leader
    pub(crate) n_worker_slots: u32,          // leader + workers
    _pad: u32,
    pub(crate) worker_timings: [ScanTimingShmem; MAX_WORKER_SLOTS], // up to 33 slots
}
```

### Segment Distribution: Atomic Cursor Pattern

Workers claim segments via `fetch_add(1)` on `next_segment`:
- Each worker atomically increments the cursor to claim the next segment index
- When `next_segment >= total_segments`, scan is complete
- No explicit chunk assignment - pure work-stealing at segment granularity

### DSM Lifecycle (src/scan/exec/decompress.rs:3901-4097)

1. **EstimateDSMCustomScan** (`estimate_dsm_deltax_append`): Computes size for `DeltaXAppendPState` plus serialized metadata (col_names, col_types, segments)

2. **InitializeDSMCustomScan** (`initialize_dsm_deltax_append`):
   - Zeroes the shared state
   - Sets `total_segments` from leader's pre-loaded `segments_data`
   - Serializes table metadata + segment entries into wire format after the PState
   - Workers don't re-run SPI/heap scans - they deserialize from DSM

3. **ReInitializeDSMCustomScan** (`reinit_dsm_deltax_append`): Resets cursor to 0 and clears worker timings on rescan

4. **InitializeWorkerCustomScan** (`init_worker_deltax_append`):
   - Attaches to DSM, reads wire format
   - Rebuilds `col_names`, `col_types`, `segment_by`, `segments_data`
   - Re-extracts batch quals since these depend on column metadata
   - Blobs fetched lazily per-segment via `fetch_segment_blobs`

### Path Construction (src/scan/path.rs:2550-2566)

`add_partial_deltax_append_path` creates the parallel-aware path:
- Sets `parallel_workers`, `parallel_aware = true`, `parallel_safe = true`
- Added to `partial_pathlist` (not `pathlist`)
- Cost model divides by parallel_divisor

### Custom Scan Registration (src/scan/path.rs:182-198)

`RegisterCustomScanMethods` called from `_PG_init()` - required because workers deserialize plan tree from DSM and look up methods by name (leader's pointer would be invalid in worker address space).

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
