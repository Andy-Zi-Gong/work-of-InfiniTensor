# InfiniLM #695 · Use actual completion length when evaluating prompt perplexity

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/695) · [PR description](body.md) · [Patch](InfiniLM-695.patch)

**fix(ppl): respect actual completion length when prompt usage is missing**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/ppl-completion-count` → `InfiniTensor/InfiniLM:main`
- [Parent `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR commit `439addf959`](https://github.com/InfiniTensor/InfiniLM/commit/439addf959cddd861cd3f4f3e795675d18c3d9ad)

## Verification

Python 3.10: 4 tests passed with mocked HTTP responses, including early stopping, zero completions and missing usage. The script and tests passed `py_compile`. No live model was used.

## Files at this revision (+27 / −2)

- [scripts/test_ppl_service.py](https://github.com/InfiniTensor/InfiniLM/blob/439addf959cddd861cd3f4f3e795675d18c3d9ad/scripts/test_ppl_service.py) · modified
- [test/scripts/test_ppl_service.py](https://github.com/InfiniTensor/InfiniLM/blob/439addf959cddd861cd3f4f3e795675d18c3d9ad/test/scripts/test_ppl_service.py) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-695/InfiniLM-695.patch
git apply /path/to/InfiniLM-695/InfiniLM-695.patch
```
