# llaisys #69 · Prevent recursive formatting of Python tensors

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/llaisys/pull/69) · [PR description](body.md) · [Patch](llaisys-69.patch)

**fix(python): avoid recursion when formatting a Tensor**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · [Merged 2026-12-28](https://github.com/InfiniTensor/llaisys/commit/e04dbd789ad9bd217e09fbd1005ad0e422b4a4f1)
- Branch: `Andy-Zi-Gong:fix/tensor-repr` → `InfiniTensor/llaisys:main`
- [Parent `b280c2e135`](https://github.com/InfiniTensor/llaisys/commit/b280c2e13572c4a48a4b148e1e38359efcbdce5b) → [PR commit `0e140eb356`](https://github.com/InfiniTensor/llaisys/commit/0e140eb3564fec4330209b276a33c5d388ab9a9b)

## Verification

Reproduced `RecursionError` before the fix with a native CPU build. The new representation test passed for a matrix and a vector of different dtypes.

## Files at this revision (+13 / −1)

- [python/llaisys/tensor.py](https://github.com/InfiniTensor/llaisys/blob/0e140eb3564fec4330209b276a33c5d388ab9a9b/python/llaisys/tensor.py) · modified
- [test/test_tensor_repr.py](https://github.com/InfiniTensor/llaisys/blob/0e140eb3564fec4330209b276a33c5d388ab9a9b/test/test_tensor_repr.py) · added

## Apply the patch

From a clean checkout of [InfiniTensor/llaisys](https://github.com/InfiniTensor/llaisys) at `b280c2e13572c4a48a4b148e1e38359efcbdce5b`, run:

```sh
git apply --check /path/to/llaisys-69/llaisys-69.patch
git apply /path/to/llaisys-69/llaisys-69.patch
```
