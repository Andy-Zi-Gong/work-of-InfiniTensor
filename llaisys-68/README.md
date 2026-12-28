# llaisys #68 · Create the causal attention mask on the query device

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/llaisys/pull/68) · [PR description](body.md) · [Patch](llaisys-68.patch)

**test(self_attention): place the causal mask on the query device**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · [Merged 2026-12-28](https://github.com/InfiniTensor/llaisys/commit/6bc784fa15512c5273e3828b3be928a27fa1ea2d)
- Branch: `Andy-Zi-Gong:fix/self-attention-mask-device` → `InfiniTensor/llaisys:main`
- [Parent `b280c2e135`](https://github.com/InfiniTensor/llaisys/commit/b280c2e13572c4a48a4b148e1e38359efcbdce5b) → [PR commit `decc56f867`](https://github.com/InfiniTensor/llaisys/commit/decc56f86753740d34772a7163969bb53ab842b2)
- Related issue: [#56](https://github.com/InfiniTensor/llaisys/issues/56)

## Verification

`py_compile` passed. CUDA execution was not tested because the VM did not have PyTorch or a GPU.

## Files at this revision (+3 / −2)

- [test/ops/self_attention.py](https://github.com/InfiniTensor/llaisys/blob/decc56f86753740d34772a7163969bb53ab842b2/test/ops/self_attention.py) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/llaisys](https://github.com/InfiniTensor/llaisys) at `b280c2e13572c4a48a4b148e1e38359efcbdce5b`, run:

```sh
git apply --check /path/to/llaisys-68/llaisys-68.patch
git apply /path/to/llaisys-68/llaisys-68.patch
```
