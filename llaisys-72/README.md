# llaisys #72 · Preserve NaNs in FP32 to BF16 conversion

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/llaisys/pull/72) · [PR description](body.md) · [Patch](llaisys-72.patch)

**fix(utils): preserve NaNs when converting float32 to bfloat16**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-28 (UTC+8) · Status on 2026-12-28: open
- Branch: `Andy-Zi-Gong:fix/bf16-preserve-nan` → `InfiniTensor/llaisys:main`
- [Upstream base `6bc784fa15`](https://github.com/InfiniTensor/llaisys/commit/6bc784fa15512c5273e3828b3be928a27fa1ea2d) → [PR head `802032bcaf`](https://github.com/InfiniTensor/llaisys/commit/802032bcafc8146b96911f0443d50b2538586797)

## Verification

The standalone C++17 test passed on Windows and Ubuntu. A separate check of all 16,777,214 FP32 NaN encodings found 131,072 lost NaNs or sign changes before the fix and none after it. All 65,282 non-NaN BF16 encodings round-tripped. See [test details and scope](body.md). No full assignment suite or accelerator validation.

## Files (+32 / −0)

- [src/utils/types.cpp](https://github.com/InfiniTensor/llaisys/blob/802032bcafc8146b96911f0443d50b2538586797/src/utils/types.cpp) · modified
- [test/test_bf16_cast.cpp](https://github.com/InfiniTensor/llaisys/blob/802032bcafc8146b96911f0443d50b2538586797/test/test_bf16_cast.cpp) · added

## Apply the patch

From a clean checkout of [llaisys](https://github.com/InfiniTensor/llaisys) at `6bc784fa15512c5273e3828b3be928a27fa1ea2d`:

```sh
git apply --check /path/to/llaisys-72/llaisys-72.patch
git apply /path/to/llaisys-72/llaisys-72.patch
```
