# InfiniLM #683 · Revoke expired Mooncake sends before releasing KV blocks

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/683) · [PR description](body.md) · [Combined patch](InfiniLM-683.patch)

**fix(kv_connector): revoke expired Mooncake producer sends before freeing KV blocks**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-25 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/mooncake-revoke-expired-send` → `InfiniTensor/InfiniLM:main`
- [Upstream base `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR head `c35822bf40`](https://github.com/InfiniTensor/InfiniLM/commit/c35822bf40a46bc35e9fa0c2ae6e3e4695070a67)
- Related issue: [#599](https://github.com/InfiniTensor/InfiniLM/issues/599)

## Verification

On `422b08cb`, the revised tests alone had 5 failures and 2 passes. With the worker fix, 7 passed. Running the same tests with three service test modules gave 219 passes. These CPU checks use a fake engine and do not exercise real Mooncake P/D. The upstream CI workflow remains unchanged.

[Historical CPU logs](xdu-evidence/README.md) · [Historical GPU logs](xdu-gpu-evidence/README.md) · [Verification history](verification.md)

## Files at this revision (+419 / −14)

- [python/infinilm/kv_connector/mooncake/mooncake_connector_worker.py](https://github.com/InfiniTensor/InfiniLM/blob/c35822bf40a46bc35e9fa0c2ae6e3e4695070a67/python/infinilm/kv_connector/mooncake/mooncake_connector_worker.py) · modified
- [test/runtime/test_mooncake_send_expiry.py](https://github.com/InfiniTensor/InfiniLM/blob/c35822bf40a46bc35e9fa0c2ae6e3e4695070a67/test/runtime/test_mooncake_send_expiry.py) · added

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-683/InfiniLM-683.patch
git apply /path/to/InfiniLM-683/InfiniLM-683.patch
```
