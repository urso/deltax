---
title: ProcessUtility hook integration
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0013
status: done
parents:
- t-0002
intention: How COPY FROM with FORMAT deltax_compress is intercepted, hook registration, command routing
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0002-data-flow-write-path]]

## Findings

### Hook Registration

- **File**: `/src/copy.rs:29-41`
- Registration function: `register_process_utility_hook()`
- Called from `_PG_init()` in `/src/lib.rs:288`
- Uses `AtomicPtr` (`PREV_PROCESS_UTILITY_HOOK`) to store previous hook for chaining
- Sets `pg_sys::ProcessUtility_hook = Some(deltax_process_utility)`

### Command Routing in `deltax_process_utility`

- **File**: `/src/copy.rs:233-337`
- Hook signature matches PostgreSQL's `ProcessUtility_hook_type`
- Routing logic:
  1. **VacuumStmt handling** (lines 257-268): Filters compressed partitions from ANALYZE to prevent PG from clobbering maintained stats
  2. **CopyStmt interception** (lines 270-328): Only intercepts `COPY FROM` (not `COPY TO`)
  3. Non-matching commands chain to previous hook via `chain_to_prev()`

### FORMAT deltax_compress Detection

- **File**: `/src/copy.rs:344-382`
- `find_deltax_format_option()` walks the COPY options list
- Matches case-insensitive: `deltax_compress` (TEXT mode) or `deltax_compress_csv` (CSV mode)
- Returns `(list_idx, is_csv)` tuple; -1 means no match

### Hook Chaining

- **File**: `/src/copy.rs:176-229`
- `chain_to_prev()` either:
  - Calls previous hook if one was registered (transmutes stored pointer)
  - Falls back to `pg_sys::standard_ProcessUtility()` otherwise
- Uses `pg_guard_ffi_boundary` for safe FFI boundary crossing

### Additional Intercepts

1. **ANALYZE filtering**: `filter_compressed_rels_from_vacuum_stmt()` removes compressed partitions from explicit ANALYZE (lines 55-118)
2. **Stats restoration**: `restore_compressed_partition_stats()` re-populates stats after whole-DB VACUUM ANALYZE (lines 127-174)

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
