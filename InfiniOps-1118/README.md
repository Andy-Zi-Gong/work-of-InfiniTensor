# InfiniOps #1118 · Preserve automatic-default dispatch when tuning is enabled

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1118) · [PR description](body.md) · [Patch](InfiniOps-1118.patch)

**fix(tuning): preserve automatic-default semantics when tuning is enabled**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-automatic-default` → `InfiniTensor/InfiniOps:master`
- [Parent `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR commit `23befa3c80`](https://github.com/InfiniTensor/InfiniOps/commit/23befa3c80927db1984105c6e4e2bf38b1f0e60d)
- Related issue: [#1083](https://github.com/InfiniTensor/InfiniOps/issues/1083)

## Verification

CPU-only CMake smoke build passed. This was a build check, not a GPU dispatch test.

## Files at this revision (+9 / −1)

- [src/operator.h](https://github.com/InfiniTensor/InfiniOps/blob/23befa3c80927db1984105c6e4e2bf38b1f0e60d/src/operator.h) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1118/InfiniOps-1118.patch
git apply /path/to/InfiniOps-1118/InfiniOps-1118.patch
```
