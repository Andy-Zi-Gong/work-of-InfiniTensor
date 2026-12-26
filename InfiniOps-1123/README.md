# InfiniOps #1123 · Check a caller-supplied hardware identity before reusing a tuning cache

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1123) · [PR description](body.md) · [Combined patch](InfiniOps-1123.patch)

**fix(tuning): record a hardware identity in the tuning cache header**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-hardware-identity` → `InfiniTensor/InfiniOps:master`
- [Upstream base `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR head `8a68a1f2df`](https://github.com/InfiniTensor/InfiniOps/commit/8a68a1f2dfeaf8f13a30b9dc5954fcf2063d00ed)
- Related issue: [#1075](https://github.com/InfiniTensor/InfiniOps/issues/1075)

## Verification

CPU build and four focused tests passed. Hardware IDs are supplied by callers, not detected automatically. A mismatch rejects a cache only when both IDs are non-empty. Unset or empty IDs do not write a header field.

## Files at this revision (+57 / −0)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/8a68a1f2dfeaf8f13a30b9dc5954fcf2063d00ed/src/tuning.cc) · modified
- [tests/test_cpp_api.py](https://github.com/InfiniTensor/InfiniOps/blob/8a68a1f2dfeaf8f13a30b9dc5954fcf2063d00ed/tests/test_cpp_api.py) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1123/InfiniOps-1123.patch
git apply /path/to/InfiniOps-1123/InfiniOps-1123.patch
```
