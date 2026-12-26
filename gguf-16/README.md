# gguf #16 · Preserve hyphenated filenames when no model size label matches

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/gguf/pull/16) · [PR description](body.md) · [Patch](gguf-16.patch)

**fix(ggus): preserve hyphenated filenames without a size label**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/preserve-hyphenated-gguf-names` → `InfiniTensor/gguf:main`
- [Parent `98f180387d`](https://github.com/InfiniTensor/gguf/commit/98f180387df864b9492eb4d262ed8d88c19d57de) → [PR commit `d97e0d054f`](https://github.com/InfiniTensor/gguf/commit/d97e0d054f55c59cbdf90227a95be67ed488d496)

## Verification

Two regression cases failed before the fix. `cargo test --offline -p ggus`: 63 unit tests and 1 doctest passed. The full workspace was not run because an `xtask` dependency was unavailable offline.

## Files at this revision (+30 / −7)

- [ggus/src/name/mod.rs](https://github.com/InfiniTensor/gguf/blob/d97e0d054f55c59cbdf90227a95be67ed488d496/ggus/src/name/mod.rs) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/gguf](https://github.com/InfiniTensor/gguf) at `98f180387df864b9492eb4d262ed8d88c19d57de`, run:

```sh
git apply --check /path/to/gguf-16/gguf-16.patch
git apply /path/to/gguf-16/gguf-16.patch
```
