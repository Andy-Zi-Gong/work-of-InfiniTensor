## Summary

Fixes #14. Decode metadata value types as `u32` and validate them with `TryFrom` before constructing a `GGufMetaDataValueType`. The metadata reader, array header reader and integer helpers use the checked path. Valid GGUF type tags keep their existing meaning.

## Compatibility

`GGufReadError` is a public, exhaustive enum. Adding `InvalidMetaDataValueType(u32)` is a **source-breaking change** for callers matching all three previous variants. Add a match arm for `GGufReadError::InvalidMetaDataValueType(tag)`; `tag` is the unrecognized type number. The crate changelog and a compiled Rustdoc example show the migration. Please account for this in the next breaking release rather than treating it as a compatible patch release. This PR does not change the package version.

## Verification

Linux x86-64, clean checkout with this PR applied:

- `cargo fmt --check` passed.
- `cargo test --offline -p ggus` passed: 63 unit tests and 2 doctests, including the downstream exhaustive match example.
- `cargo test --offline -p ggus --no-default-features --doc` passed: 2 doctests.

Scope: the `ggus` crate, not a full workspace test.
