# InfiniLM #691 · Count streamed completion tokens using server usage

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/691) · [PR description](body.md) · [Patch](InfiniLM-691.patch)

**fix(perf): count completion tokens from server usage in test_perf**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/perf-usage-token-count` → `InfiniTensor/InfiniLM:main`
- [Parent `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR commit `58610f9994`](https://github.com/InfiniTensor/InfiniLM/commit/58610f9994cd545db02a8d1fde3b22ada26d2fc1)
- Related issue: [#680](https://github.com/InfiniTensor/InfiniLM/issues/680)

## Verification

Python compilation and a mock asynchronous stream check passed. Three content chunks with six reported tokens counted as six; the no-usage fallback counted two chunks.

## Files at this revision (+15 / −4)

- [scripts/test_perf.py](https://github.com/InfiniTensor/InfiniLM/blob/58610f9994cd545db02a8d1fde3b22ada26d2fc1/scripts/test_perf.py) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-691/InfiniLM-691.patch
git apply /path/to/InfiniLM-691/InfiniLM-691.patch
```
