# InfiniLM #683 · Revoke expired Mooncake sends before releasing KV blocks

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/683) · [PR description](body.md) · [Patch](InfiniLM-683.patch)

**fix(kv_connector): revoke expired Mooncake producer sends before freeing KV blocks**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/mooncake-revoke-expired-send` → `InfiniTensor/InfiniLM:main`
- [Parent `0089e459aa`](https://github.com/InfiniTensor/InfiniLM/commit/0089e459aaddcacf4a25eab64be40946cb9d94fd) → [PR commit `00522c4e5c`](https://github.com/InfiniTensor/InfiniLM/commit/00522c4e5c52c34d3f8fb59263abbcd4cec0b23c)
- Related issue: [#599](https://github.com/InfiniTensor/InfiniLM/issues/599)

## Verification

CPU regression: 2 failed / 5 passed before the fix, 7 passed after it. Historical GPU runtime checks and a small-model inference run are linked below. These are not a full Mooncake P/D transfer test.

[CPU evidence](xdu-evidence/README.md) · [GPU evidence](xdu-gpu-evidence/README.md) · [Earlier verification notes](verification.md)

## Files at this revision (+424 / −16)

- [.github/workflows/ci_test.yml](https://github.com/InfiniTensor/InfiniLM/blob/00522c4e5c52c34d3f8fb59263abbcd4cec0b23c/.github/workflows/ci_test.yml) · modified
- [python/infinilm/kv_connector/mooncake/mooncake_connector_worker.py](https://github.com/InfiniTensor/InfiniLM/blob/00522c4e5c52c34d3f8fb59263abbcd4cec0b23c/python/infinilm/kv_connector/mooncake/mooncake_connector_worker.py) · modified
- [test/runtime/test_mooncake_send_expiry.py](https://github.com/InfiniTensor/InfiniLM/blob/00522c4e5c52c34d3f8fb59263abbcd4cec0b23c/test/runtime/test_mooncake_send_expiry.py) · added

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `0089e459aaddcacf4a25eab64be40946cb9d94fd`, run:

```sh
git apply --check /path/to/InfiniLM-683/InfiniLM-683.patch
git apply /path/to/InfiniLM-683/InfiniLM-683.patch
```
