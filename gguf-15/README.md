# gguf #15 · Validate metadata type tags before constructing the Rust enum

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/gguf/pull/15) · [PR description](body.md) · [Combined patch](gguf-15.patch)

**fix: reject invalid GGUF metadata value types instead of reading UB**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/validate-metadata-value-type` → `InfiniTensor/gguf:main`
- [Upstream base `98f180387d`](https://github.com/InfiniTensor/gguf/commit/98f180387df864b9492eb4d262ed8d88c19d57de) → [PR head `34b8a80a73`](https://github.com/InfiniTensor/gguf/commit/34b8a80a73f14df03bdde37b0239546a6026b27c)
- Related issue: [#14](https://github.com/InfiniTensor/gguf/issues/14)

## Verification

`cargo fmt --check` passed. `cargo test --offline -p ggus` passed 63 unit tests and 2 doctests. Both doctests also passed without default features. The new `GGufReadError` variant requires a new arm in exhaustive matches; the changelog and compiled Rustdoc example document migration.

## Files at this revision (+69 / −5)

- [ggus/CHANGELOG.md](https://github.com/InfiniTensor/gguf/blob/34b8a80a73f14df03bdde37b0239546a6026b27c/ggus/CHANGELOG.md) · modified
- [ggus/src/metadata/meta_kv.rs](https://github.com/InfiniTensor/gguf/blob/34b8a80a73f14df03bdde37b0239546a6026b27c/ggus/src/metadata/meta_kv.rs) · modified
- [ggus/src/metadata/mod.rs](https://github.com/InfiniTensor/gguf/blob/34b8a80a73f14df03bdde37b0239546a6026b27c/ggus/src/metadata/mod.rs) · modified
- [ggus/src/read.rs](https://github.com/InfiniTensor/gguf/blob/34b8a80a73f14df03bdde37b0239546a6026b27c/ggus/src/read.rs) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/gguf](https://github.com/InfiniTensor/gguf) at `98f180387df864b9492eb4d262ed8d88c19d57de`, run:

```sh
git apply --check /path/to/gguf-15/gguf-15.patch
git apply /path/to/gguf-15/gguf-15.patch
```
