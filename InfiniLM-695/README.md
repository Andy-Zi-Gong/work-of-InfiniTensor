# InfiniLM #695 · Use actual completion length when evaluating prompt perplexity

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/695) · [PR description](body.md) · [Combined patch](InfiniLM-695.patch)

**fix(ppl): respect actual completion length when prompt usage is missing**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/ppl-completion-count` → `InfiniTensor/InfiniLM:main`
- [Upstream base `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR head `6798c932b3`](https://github.com/InfiniTensor/InfiniLM/commit/6798c932b3983a9cdb1b490b5229ad85c941590d)

## Verification

Five tests passed on Python 3.10. The evaluator accepts a zero completion count. It rejects responses without either token count when generation is allowed; `--max-tokens 0` permits prompt-only scoring on supporting services. No real model was used.

## Files at this revision (+56 / −3)

- [scripts/test_ppl_service.py](https://github.com/InfiniTensor/InfiniLM/blob/6798c932b3983a9cdb1b490b5229ad85c941590d/scripts/test_ppl_service.py) · modified
- [test/scripts/test_ppl_service.py](https://github.com/InfiniTensor/InfiniLM/blob/6798c932b3983a9cdb1b490b5229ad85c941590d/test/scripts/test_ppl_service.py) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-695/InfiniLM-695.patch
git apply /path/to/InfiniLM-695/InfiniLM-695.patch
```
