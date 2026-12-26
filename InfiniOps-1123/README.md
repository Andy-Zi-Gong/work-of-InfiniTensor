# InfiniOps #1123 · Check a caller-supplied hardware identity before reusing a tuning cache

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1123) · [PR description](body.md) · [Patch](InfiniOps-1123.patch)

**fix(tuning): record a hardware identity in the tuning cache header**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-hardware-identity` → `InfiniTensor/InfiniOps:master`
- [Parent `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR commit `23aef4fda8`](https://github.com/InfiniTensor/InfiniOps/commit/23aef4fda83862ffa70b30c59fa8376c59138ede)
- Related issue: [#1075](https://github.com/InfiniTensor/InfiniOps/issues/1075)

## Verification

The CPU-only CMake smoke build recompiled the tuning code and linked `infiniops`. No runtime test was run. The identity is supplied via `INFINI_OPS_HARDWARE_ID`, not detected automatically. In this revision, a stored string is compared even when the current value is empty; a missing field is accepted.

## Files at this revision (+22 / −1)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/23aef4fda83862ffa70b30c59fa8376c59138ede/src/tuning.cc) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1123/InfiniOps-1123.patch
git apply /path/to/InfiniOps-1123/InfiniOps-1123.patch
```
