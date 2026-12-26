## Summary

Fixes #599.

The producer previously reported an expired send to the scheduler but kept a ready entry with the old block IDs. A later pull could still use that entry after the scheduler released the blocks.

- Remove an expired send before reporting completion, and leave in-flight sends alone.
- Remember revoked transfer IDs for 900 seconds. While the record is present, reject late pulls with `XFER_FAIL` so the receiver can fall back to local prefill. Continue serving live requests in the same batch and ignore late metadata for revoked transfers. Expired records are pruned on the next completion poll.
- Add seven CPU regressions. The tests exercise the worker's expiry path, record calls to a fake transfer engine and bound the wait for replies. The upstream CI workflow is unchanged.

## Verification

Correction: the earlier baseline count of 2 failed / 5 passed was inaccurate. The revised tests use a working sender loop and exercise mixed pulls without waiting for the production timeout. I ran the same revised test file on both versions (Linux, Python 3.10.12):

| `python3 -m pytest -q test/runtime/test_mooncake_send_expiry.py` | Result |
| --- | --- |
| `main` at `422b08cb` with only the test added | 5 failed, 2 passed |
| With the worker fix | 7 passed |

The baseline late pull reached the fake engine; the fixed worker neither built transfer parameters nor called the engine for that pull. The regression file plus `test_agent_protocol.py`, `test_processor_contracts.py` and `test_clover_server.py` passed together (219 tests). Ruff 0.15.20 lint and format checks passed on both changed files.

These checks use CPU stubs for native dependencies and transport. They do not exercise a real Mooncake prefill/decode deployment.
