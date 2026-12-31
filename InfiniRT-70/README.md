# InfiniRT #70 · Keep NaNs in host FP32 to BF16 conversion

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniRT/pull/70) · [PR description](body.md) · [Patch](InfiniRT-70.patch)

**fix(dtype): preserve NaNs in BFloat16::FromFloat**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-31 (UTC+8) · Status at submission: open
- Branch: `Andy-Zi-Gong:fix/bfloat16-preserve-nans` → `InfiniTensor/InfiniRT:master`
- [Upstream base `375712e468`](https://github.com/InfiniTensor/InfiniRT/commit/375712e4681744e1df91ebd1e663835a778f5bc7) → [PR head `38c8909c09`](https://github.com/InfiniTensor/InfiniRT/commit/38c8909c09c272fa8ea20837d66208ad6209f611)

## Verification

Both NaN cases failed in `test_core` before the fix. An additional local sweep of all 16,777,214 FP32 NaN bit patterns found 131,072 results that lost NaN classification or sign before the fix and none after it. All 65,282 non-NaN BF16 patterns round-tripped through FP32 in both builds.

Ubuntu 22.04, GCC 11.4, CPU Release: 12/12 CTest cases passed in an independent build, including installation and an external consumer. No accelerator testing. See [commands and platform notes](body.md).

## Changes (+24 / −0)

- [src/data_type.h](https://github.com/InfiniTensor/InfiniRT/blob/38c8909c09c272fa8ea20837d66208ad6209f611/src/data_type.h)
- [tests/test_core.cc](https://github.com/InfiniTensor/InfiniRT/blob/38c8909c09c272fa8ea20837d66208ad6209f611/tests/test_core.cc)

## Apply independently

In a clean [InfiniRT](https://github.com/InfiniTensor/InfiniRT) checkout at `375712e4681744e1df91ebd1e663835a778f5bc7`:

```sh
git apply --check /path/to/InfiniRT-70/InfiniRT-70.patch
git apply /path/to/InfiniRT-70/InfiniRT-70.patch
```
