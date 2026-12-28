# llaisys #70 · Forward optional linear bias through Python and C bindings

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/llaisys/pull/70) · [PR description](body.md) · [Patch](llaisys-70.patch)

**fix(linear): pass an absent bias through the Python and C bindings**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-28 (UTC+8) · Status on 2026-12-28: open
- Branch: `Andy-Zi-Gong:fix/linear-optional-bias` → `InfiniTensor/llaisys:main`
- [Upstream base `6bc784fa15`](https://github.com/InfiniTensor/llaisys/commit/6bc784fa15512c5273e3828b3be928a27fa1ea2d) → [PR head `77549b4e7e`](https://github.com/InfiniTensor/llaisys/commit/77549b4e7e17d8b11395d22d5090745980cfbca7)

## Verification

Windows and Ubuntu CPU builds. An isolated FP32 test kernel checked omitted, null and non-null bias through the bindings on both systems. The small biased and bias-free cases matched PyTorch 2.5.1 on Windows. The student kernel is intentionally not supplied. See [test details and scope](body.md). No full assignment suite or accelerator validation.

## Files (+9 / −3)

- [include/llaisys/ops.h](https://github.com/InfiniTensor/llaisys/blob/77549b4e7e17d8b11395d22d5090745980cfbca7/include/llaisys/ops.h) · modified
- [python/llaisys/ops.py](https://github.com/InfiniTensor/llaisys/blob/77549b4e7e17d8b11395d22d5090745980cfbca7/python/llaisys/ops.py) · modified
- [src/llaisys/ops.cc](https://github.com/InfiniTensor/llaisys/blob/77549b4e7e17d8b11395d22d5090745980cfbca7/src/llaisys/ops.cc) · modified
- [test/ops/linear.py](https://github.com/InfiniTensor/llaisys/blob/77549b4e7e17d8b11395d22d5090745980cfbca7/test/ops/linear.py) · modified

## Apply the patch

From a clean checkout of [llaisys](https://github.com/InfiniTensor/llaisys) at `6bc784fa15512c5273e3828b3be928a27fa1ea2d`:

```sh
git apply --check /path/to/llaisys-70/llaisys-70.patch
git apply /path/to/llaisys-70/llaisys-70.patch
```
