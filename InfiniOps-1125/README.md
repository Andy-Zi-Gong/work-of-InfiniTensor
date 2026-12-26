# InfiniOps #1125 · Keep separate tuning results for different tensor strides

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1125) · [PR description](body.md) · [Combined patch](InfiniOps-1125.patch)

**fix(tuning): distinguish tensor strides in cached implementation choices**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-tensor-strides` → `InfiniTensor/InfiniOps:master`
- [Upstream base `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR head `dc2a353b28`](https://github.com/InfiniTensor/InfiniOps/commit/dc2a353b282c4f510f1f3c1dc1d4c64fd71ae0de)

## Verification

CPU build and three tuning tests passed. The new reader handles v1/v2; the old reader rejects v2. Rebuild C++ consumers with the library and use separate paths for mixed versions. Broader C++ checks: 11 passed, 1 failed, 2 deselected. The configless-call compile failure also occurred on the unmodified baseline.

## Files at this revision (+75 / −15)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/dc2a353b282c4f510f1f3c1dc1d4c64fd71ae0de/src/tuning.cc) · modified
- [src/tuning.h](https://github.com/InfiniTensor/InfiniOps/blob/dc2a353b282c4f510f1f3c1dc1d4c64fd71ae0de/src/tuning.h) · modified
- [tests/test_cpp_api.py](https://github.com/InfiniTensor/InfiniOps/blob/dc2a353b282c4f510f1f3c1dc1d4c64fd71ae0de/tests/test_cpp_api.py) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1125/InfiniOps-1125.patch
git apply /path/to/InfiniOps-1125/InfiniOps-1125.patch
```
