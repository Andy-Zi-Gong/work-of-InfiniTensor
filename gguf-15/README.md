# gguf #15 · Validate metadata type tags before constructing the Rust enum

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/gguf/pull/15) · [PR description](body.md) · [Patch](gguf-15.patch)

**fix: reject invalid GGUF metadata value types instead of reading UB**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/validate-metadata-value-type` → `InfiniTensor/gguf:main`
- [Parent `98f180387d`](https://github.com/InfiniTensor/gguf/commit/98f180387df864b9492eb4d262ed8d88c19d57de) → [PR commit `fecd12dfaf`](https://github.com/InfiniTensor/gguf/commit/fecd12dfaf704ea9b2ac342562ef5bd80ed11983)
- Related issue: [#14](https://github.com/InfiniTensor/gguf/issues/14)

## Verification

`cargo test -p ggus`: 63 tests passed, including two regression cases for invalid metadata tags.

## Files at this revision (+42 / −5)

- [ggus/src/metadata/meta_kv.rs](https://github.com/InfiniTensor/gguf/blob/fecd12dfaf704ea9b2ac342562ef5bd80ed11983/ggus/src/metadata/meta_kv.rs) · modified
- [ggus/src/metadata/mod.rs](https://github.com/InfiniTensor/gguf/blob/fecd12dfaf704ea9b2ac342562ef5bd80ed11983/ggus/src/metadata/mod.rs) · modified
- [ggus/src/read.rs](https://github.com/InfiniTensor/gguf/blob/fecd12dfaf704ea9b2ac342562ef5bd80ed11983/ggus/src/read.rs) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/gguf](https://github.com/InfiniTensor/gguf) at `98f180387df864b9492eb4d262ed8d88c19d57de`, run:

```sh
git apply --check /path/to/gguf-15/gguf-15.patch
git apply /path/to/gguf-15/gguf-15.patch
```
