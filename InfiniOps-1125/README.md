# InfiniOps #1125 · Keep separate tuning results for different tensor strides

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1125) · [PR description](body.md) · [Patch](InfiniOps-1125.patch)

**fix(tuning): distinguish tensor strides in cached implementation choices**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-tensor-strides` → `InfiniTensor/InfiniOps:master`
- [Parent `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR commit `23857c3496`](https://github.com/InfiniTensor/InfiniOps/commit/23857c3496c6cf842c6de88e2282e83d5862745e)

## Verification

CPU smoke build passed. The new layout regression failed on the baseline; all 3 tuning tests passed after the fix. Broader C++ checks: 11 passed, 1 failed, 2 deselected. The same configless-call compile failure (`Abs` and `OperatorFactory`) was reproduced on unmodified upstream. No accelerator tests were run.

## Files at this revision (+50 / −8)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/23857c3496c6cf842c6de88e2282e83d5862745e/src/tuning.cc) · modified
- [src/tuning.h](https://github.com/InfiniTensor/InfiniOps/blob/23857c3496c6cf842c6de88e2282e83d5862745e/src/tuning.h) · modified
- [tests/test_cpp_api.py](https://github.com/InfiniTensor/InfiniOps/blob/23857c3496c6cf842c6de88e2282e83d5862745e/tests/test_cpp_api.py) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1125/InfiniOps-1125.patch
git apply /path/to/InfiniOps-1125/InfiniOps-1125.patch
```
