# llaisys #71 · Print a rank-zero tensor without accessing empty shape metadata

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/llaisys/pull/71) · [PR description](body.md) · [Patch](llaisys-71.patch)

**fix(tensor): print rank-zero tensors without indexing empty metadata**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-28 (UTC+8) · Status on 2026-12-28: open
- Branch: `Andy-Zi-Gong:fix/tensor-debug-scalar` → `InfiniTensor/llaisys:main`
- [Upstream base `6bc784fa15`](https://github.com/InfiniTensor/llaisys/commit/6bc784fa15512c5273e3828b3be928a27fa1ea2d) → [PR head `3412a6244f`](https://github.com/InfiniTensor/llaisys/commit/3412a6244f9336e90ff80b46570fd44cbec18892)

## Verification

The baseline failed with a segmentation fault on Linux and an access violation on Windows. The CPU regression passed on both. Matrix output was unchanged on Windows. See [test details and scope](body.md). No full assignment suite or accelerator validation.

## Files (+34 / −5)

- [src/tensor/tensor.cpp](https://github.com/InfiniTensor/llaisys/blob/3412a6244f9336e90ff80b46570fd44cbec18892/src/tensor/tensor.cpp) · modified
- [test/test_tensor_debug.py](https://github.com/InfiniTensor/llaisys/blob/3412a6244f9336e90ff80b46570fd44cbec18892/test/test_tensor_debug.py) · added

## Apply the patch

From a clean checkout of [llaisys](https://github.com/InfiniTensor/llaisys) at `6bc784fa15512c5273e3828b3be928a27fa1ea2d`:

```sh
git apply --check /path/to/llaisys-71/llaisys-71.patch
git apply /path/to/llaisys-71/llaisys-71.patch
```
