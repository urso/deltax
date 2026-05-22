---
title: Dictionary codec implementation
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0020
status: done
parents:
- t-0004
intention: How does cardinality-based selection work? When is DictionaryLz4 chosen over plain Dictionary?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0004-compression-deep-dive]]

## Findings

### Cardinality-based Selection

The dictionary codec is chosen in `compress_column_values()` at `src/compress.rs:2844`.

**`should_use_dictionary()` criteria** (`src/compression/dictionary.rs:69-83`):
1. Cardinality must be < 65536 distinct values (u16 index limit)
2. Cardinality must be <= 50% of row count (or 1 for tiny segments)

If cardinality is too high, falls back to `Lz4Blocked` encoding.

### Dictionary vs DictionaryLz4 Selection

Selection happens at `src/compress.rs:2844-2851`:

```rust
if compression::dictionary::should_use_dictionary(&refs) {
    let dict_encoded = compression::dictionary::encode(&refs);
    let lz4_encoded = compression::dictionary::encode_lz4(&refs);
    let (tag, encoded) = if lz4_encoded.len() < dict_encoded.len() {
        (CompressionType::DictionaryLz4, lz4_encoded)
    } else {
        (CompressionType::Dictionary, dict_encoded)
    };
    ...
}
```

**Both encodings are always computed, then the smaller one wins.** Pure size-based selection.

### DictionaryLz4 Format

The LZ4 variant (`encode_lz4()` at `src/compression/dictionary.rs:241-315`):
- Sorts dictionary entries alphabetically before encoding (improves LZ4 ratio for common prefixes like URLs)
- LZ4-compresses the dictionary blob (not the indices)
- Wire format: `[4B dict_size][1B index_width][2B empty_string_idx][4B lz4_blob_len][LZ4 blob][indices]`

### When DictionaryLz4 Wins

DictionaryLz4 compresses better when:
- Dictionary entries share common prefixes (URLs, paths, namespaced strings)
- Dictionary is large relative to index array

Plain Dictionary wins when:
- Dictionary entries are short/diverse
- LZ4 header overhead exceeds compression savings

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
