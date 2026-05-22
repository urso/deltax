---
title: ForBitpacked codec implementation
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0019
status: done
parents:
- t-0004
intention: How does frame-of-reference + bit-packing work? How does best_encoding_i64 select between Constant, FOR, and DeltaVarint?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0004-compression-deep-dive]]

## Findings

### FOR (Frame-of-Reference) + Bit-Packing Algorithm

Location: `src/compression/bitpacked.rs`

**Encoding process** (`encode_for_i64`, lines 284-303):
1. Find minimum value in array
2. Subtract min from all values (in i128 space to avoid overflow), producing unsigned offsets
3. Determine bit width needed for max offset via `bit_width_for_range()`
4. Pack all offsets using calculated bit width via `pack_bits_u64()`
5. Output format: `[min_val: 8 bytes][bits: 1 byte][packed_data...]`

**Decoding** (`decode_for_i64`, lines 305-318): Reverse process - unpack bits, add min_val back.

### best_encoding_i64 Selection Logic (lines 348-370)

Three-way selection:
1. **Empty array**: Return ForBitpacked with empty data
2. **Constant**: If all values equal, use `CompressionType::Constant` (just stores the single value)
3. **FOR vs DeltaVarint**: Encode with both, return whichever produces smaller output

Selection is purely size-based - no heuristics for decode speed or access patterns.

### Bit-Packing Implementation

- `bit_width_for_range()`: Returns `64 - leading_zeros` (minimum bits to represent range)
- `pack_bits_u64()`: Packs values tightly, handles cross-byte boundaries via bit shifts
- `unpack_bits_u64()`: Reverse operation, handles zero-bit case (all offsets = 0)

### Wire Format Summary

| Codec | Format |
|-------|--------|
| Constant | `[value: 4/8 bytes]` |
| ForBitpacked | `[min: 4/8 bytes][bits: 1 byte][packed...]` |
| DeltaVarint | Delta-encoded varints (see integer.rs) |

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
