# InfiniRT #69 · Detect broadcasts following singleton dimensions

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniRT/pull/69) · [PR description](body.md) · [Patch](InfiniRT-69.patch)

**fix(tensor): detect broadcast axes after singleton dimensions**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-31 (UTC+8) · Status at submission: open
- Branch: `Andy-Zi-Gong:fix/tensor-broadcast-singletons` → `InfiniTensor/InfiniRT:master`
- [Upstream base `375712e468`](https://github.com/InfiniTensor/InfiniRT/commit/375712e4681744e1df91ebd1e663835a778f5bc7) → [PR head `f6dfbda06e`](https://github.com/InfiniTensor/InfiniRT/commit/f6dfbda06e0e262758aae2eb05bba1d96597a7f5)

## Verification

`test_core` failed on the first layout with only the test added. An additional local check enumerated ranks 0–6, extents in {1, 2} and strides in {0, 1}. Against the per-axis definition, mismatches went from 2,550/5,461 to 0/5,461.

Ubuntu 22.04, GCC 11.4, CPU Release: 12/12 CTest cases passed in an independent build, including installation and an external consumer. No accelerator testing. See [commands and platform notes](body.md).

## Changes (+13 / −5)

- [src/tensor_view.cc](https://github.com/InfiniTensor/InfiniRT/blob/f6dfbda06e0e262758aae2eb05bba1d96597a7f5/src/tensor_view.cc)
- [tests/test_core.cc](https://github.com/InfiniTensor/InfiniRT/blob/f6dfbda06e0e262758aae2eb05bba1d96597a7f5/tests/test_core.cc)

## Apply independently

In a clean [InfiniRT](https://github.com/InfiniTensor/InfiniRT) checkout at `375712e4681744e1df91ebd1e663835a778f5bc7`:

```sh
git apply --check /path/to/InfiniRT-69/InfiniRT-69.patch
git apply /path/to/InfiniRT-69/InfiniRT-69.patch
```
