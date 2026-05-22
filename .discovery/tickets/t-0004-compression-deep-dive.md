---
title: Compression deep-dive
type: discovery-ticket
tags:
- discovery
- ticket
- onboarding
- compression
scope: src/compression/
id: t-0004
status: done
parents:
- t-0001
intention: What codecs exist and how are they selected?
created: "2026-05-22"
updated: "2026-05-22"
---

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
- 2026-05-22: Investigation complete

## Findings

### Compression Codecs (9 total)

Defined in `src/compression/mod.rs:11-21` as `CompressionType` enum:

1. **Gorilla** (1) - XOR-based encoding for timestamps and floats
2. **DeltaVarint** (2) - Delta + varint encoding for integers
3. **Dictionary** (3) - Dictionary encoding for low-cardinality text
4. **Lz4** (4) - Basic LZ4 compression
5. **BooleanBitmap** (5) - Bitmap for booleans
6. **Lz4Blocked** (6) - Blocked LZ4 for variable-length data
7. **Constant** (7) - Single value when all values identical
8. **ForBitpacked** (8) - Frame-of-Reference + bit-packing for integers
9. **DictionaryLz4** (9) - Dictionary with LZ4 on dictionary entries

### Codec Selection Logic

Selection happens in `src/compress.rs:2620-2891` via `compress_typed_column()`:

**By data type:**
- **Timestamps/dates** -> Gorilla (`src/compress.rs:2623-2632`)
- **Integers (i16/i32/i64)** -> `best_encoding_i64()` picks smallest of: Constant, ForBitpacked, or DeltaVarint (`src/compression/bitpacked.rs:348-369`)
- **Floats (f32/f64)** -> Gorilla (`src/compress.rs:2645-2665`)
- **Booleans** -> BooleanBitmap (`src/compress.rs:2667-2677`)
- **Text** -> Dictionary if cardinality < 50% of rows AND < 65536 distinct values (`src/compression/dictionary.rs:69-83`), else Lz4Blocked. If Dictionary chosen, compares Dictionary vs DictionaryLz4 and picks smaller (`src/compress.rs:2844-2868`)
- **Bytes (jsonb)** -> Same pipeline as text (`src/compress.rs:2871-2891`)

### Wire Format

All compressed columns use unified envelope (`src/compression/mod.rs:40-53`):
```
[1B type_tag][4B row_count LE][1B has_nulls][null_bitmap if has_nulls][codec data]
```

### Key Files

- `src/compression/mod.rs` - CompressionType enum, CompressedColumn envelope
- `src/compression/bitpacked.rs` - FOR + bit-packing, Constant, best_encoding selection
- `src/compression/gorilla.rs` - XOR encoding for timestamps/floats
- `src/compression/dictionary.rs` - Dictionary encoding with cardinality heuristic
- `src/compression/lz4.rs` - LZ4 and blocked LZ4
- `src/compression/integer.rs` - DeltaVarint encoding
- `src/compression/boolean.rs` - Boolean bitmap
