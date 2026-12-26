## Summary

Reject invalid GGUF metadata value-type tags instead of constructing an invalid `GGufMetaDataValueType` enum value with `GGufReader::read::<T>()` (Rust UB).

- Derive `num_enum::TryFromPrimitive` for `GGufMetaDataValueType`.
- Add `GGufReader::read_value_type()` that reads the `u32` tag and validates it with `TryFrom`, returning `GGufReadError::InvalidMetaDataValueType(tag)`.
- Use it in `read_meta_kv()`, `read_arr_header()` and the `read_integer()` / `read_unsigned()` helpers (they previously called `read::<Ty>()` too).
- Add regression tests for an unknown tag (32) via both `read_value_type()` and `read_meta_kv()`.

## Motivation

Fixes #14.

`GGufReader::read::<T>()` performs `unsafe { ptr.read_unaligned() }` for any `T: Copy`. `read_meta_kv()` used it to read a `GGufMetaDataValueType` from the file. That enum only has discriminants `0..=12`; a file-supplied value outside that range is immediate UB (invalid enum value), and in release builds the following `match` compiles to an unchecked jump table and can crash / jump arbitrarily.

With this change, an unknown tag is a normal error (`GGufReadError::InvalidMetaDataValueType(32)`), not UB. Valid tags and the API otherwise remain unchanged.

## Type of Change

- [x] `fix` — bug fix
- [x] `test` — regression tests

## Verification

`cargo test -p ggus` on the Ubuntu VM (`rustc 1.101.0`, Linux x86_64) with the patched tree:

```text
test read::tests::test_read ... ok
test read::tests::test_read_bool ... ok
test read::tests::test_read_meta_kv_rejects_invalid_value_type ... ok
test read::tests::test_read_value_type ... ok
test result: ok. 63 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
```

The two new tests fail to compile/pass against the old code (old `read_meta_kv()` would hit UB on the tag-32 buffer instead of returning an error).

## Notes

- Other raw `read::<T>()` uses (u8/u32/u64/f32...) remain as-is; only enum-typed reads are affected by the checked helper.
- `GGufFileType` was already read through `try_into()` in `general_filetype()`; no change needed there.
