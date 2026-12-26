# InfiniLM #691 · Count streamed completion tokens using server usage

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/691) · [PR description](body.md) · [Combined patch](InfiniLM-691.patch)

**fix(perf): count completion tokens from server usage in test_perf**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/perf-usage-token-count` → `InfiniTensor/InfiniLM:main`
- [Upstream base `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR head `c92b00dbf2`](https://github.com/InfiniTensor/InfiniLM/commit/c92b00dbf28c989e963b12e88b0ea31b99cbe430)
- Related issue: [#680](https://github.com/InfiniTensor/InfiniLM/issues/680)

## Verification

Two streaming regression tests and four existing timing tests passed. An in-process OpenAI SDK / FastAPI check with a simulated engine counted six tokens across three content chunks. `--no-stream-options` permits older servers to run without resubmitting a failed request; absent usage, chunk counts remain estimates.

## Files at this revision (+126 / −9)

- [scripts/test_perf.py](https://github.com/InfiniTensor/InfiniLM/blob/c92b00dbf28c989e963b12e88b0ea31b99cbe430/scripts/test_perf.py) · modified
- [test/scripts/test_perf_stream.py](https://github.com/InfiniTensor/InfiniLM/blob/c92b00dbf28c989e963b12e88b0ea31b99cbe430/test/scripts/test_perf_stream.py) · added

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-691/InfiniLM-691.patch
git apply /path/to/InfiniLM-691/InfiniLM-691.patch
```
