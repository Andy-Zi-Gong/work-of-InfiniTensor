# InfiniOps #1122 · Store the default tuning cache in a per-user directory

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniOps/pull/1122) · [PR description](body.md) · [Combined patch](InfiniOps-1122.patch)

**fix(tuning): store the default tuning cache under the user cache directory**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/tuning-default-cache-path` → `InfiniTensor/InfiniOps:master`
- [Upstream base `b4ad71b955`](https://github.com/InfiniTensor/InfiniOps/commit/b4ad71b955eeb586d03163fa25994ea635f62cb9) → [PR head `08f2d9e6ba`](https://github.com/InfiniTensor/InfiniOps/commit/08f2d9e6ba09dab4cfcfc481989240c2b4879eb1)
- Related issue: [#1076](https://github.com/InfiniTensor/InfiniOps/issues/1076)

## Verification

CPU build and four focused tests passed. The new test covers absolute XDG paths, relative XDG fallback to HOME, explicit relative overrides, and the no-directory fallback. No Windows or accelerator run.

## Files at this revision (+56 / −1)

- [src/tuning.cc](https://github.com/InfiniTensor/InfiniOps/blob/08f2d9e6ba09dab4cfcfc481989240c2b4879eb1/src/tuning.cc) · modified
- [tests/test_cpp_api.py](https://github.com/InfiniTensor/InfiniOps/blob/08f2d9e6ba09dab4cfcfc481989240c2b4879eb1/tests/test_cpp_api.py) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniOps](https://github.com/InfiniTensor/InfiniOps) at `b4ad71b955eeb586d03163fa25994ea635f62cb9`, run:

```sh
git apply --check /path/to/InfiniOps-1122/InfiniOps-1122.patch
git apply /path/to/InfiniOps-1122/InfiniOps-1122.patch
```
