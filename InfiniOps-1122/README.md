# InfiniOps #1122 · Store the default tuning cache in a per-user directory

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1122) · [PR description](body.md) · [Patch](InfiniOps-1122.patch)

**fix(tuning): store the default tuning cache under the user cache directory**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-default-cache-path` → `InfiniTensor/InfiniOps:master`
- [Parent `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR commit `8270866023`](https://github.com/InfiniTensor/InfiniOps/commit/8270866023ea85cd800310e3aa413e6b82b6cb2d)
- Related issue: [#1076](https://github.com/InfiniTensor/InfiniOps/issues/1076)

## Verification

The CPU-only CMake smoke build recompiled the tuning code and linked `infiniops`. No accelerator or Windows runtime check was performed.

## Files at this revision (+20 / −2)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/8270866023ea85cd800310e3aa413e6b82b6cb2d/src/tuning.cc) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1122/InfiniOps-1122.patch
git apply /path/to/InfiniOps-1122/InfiniOps-1122.patch
```
