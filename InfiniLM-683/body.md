## Summary

- Revoke an expired producer send in `MooncakeConnectorWorker.fetch_finished_sending_reqs()` **before** reporting the request to the scheduler, so the KV blocks handed back to the allocator can never be addressed by a later pull.
- Remember revoked transfer IDs with a bounded tombstone (`REVOKED_SEND_TOMBSTONE_SECONDS = 900`) and answer late pulls with `XFER_FAIL` (receiver already treats this as a failed receive and falls back to a local prefill).
- Stop reporting the same `p_req_id` again on every subsequent fetch, and ignore late `reqs_to_send` / `reqs_not_processed` metadata for a revoked transfer instead of resurrecting it or raising `KeyError`.
- Add CPU-only regression coverage and wire it into the `host-checks` CI job.

## Motivation

Fixes #599.

`fetch_finished_sending_reqs()` used to reset `expire_time` (leaving a `ready` `SendBlockMeta` in `reqs_need_send`) and then report `p_req_id` as `finished_sending`. The scheduler frees those KV blocks, but the producer still held a ready entry pointing at the released block IDs: a late pull would build source addresses from them (`_build_transfer_params`). In addition, the reset `expire_time` made the same request report `finished_sending` again every 480 s.

With this patch the transfer is removed from `reqs_need_send` before the scheduler frees its blocks, and the tombstone keeps late pulls from ever reaching the transfer engine for those IDs.

## Type of Change

- [x] `fix` - bug fix
- [x] `test` - adding or fixing tests only
- [x] `build` / `ci` - build system or CI configuration

## Test Results

CPU-only tests, no GPU or Mooncake engine required (the worker module is loaded with stubbed heavy imports):

| Check | Result |
|---|---|
| `python3 -m pytest test/runtime/test_mooncake_send_expiry.py -q` - baseline (unpatched) | 2 failed, 5 passed |
| `python3 -m pytest test/runtime/test_mooncake_send_expiry.py -q` - with patch | **7 passed** |
| `ruff check` + `ruff format --check` on the two Python files | pass |
| Existing `test/runtime` suite on this VM | not runnable: the compiled `_infinilm` extension is absent (`ModuleNotFoundError`); unaffected files |

The failing baseline cases are `test_expired_send_is_revoked_when_reported_to_scheduler` and `test_late_pull_after_expiry_fails_without_touching_released_blocks`: with the old code the expired entry stays in `reqs_need_send` with `local_block_ids=[3]`, and a late pull reaches `_build_transfer_params` with released block IDs instead of being refused.

Hardware/model inference tests (`examples/test_infer.py`, `examples/bench.py`, `test/bench/test_benchmark.py`, service tests) were not run - this VM has no GPU/Mooncake engine/model weights. The change is confined to the Mooncake producer send-expiry state machine and its reply status handling.

## Notes for Reviewers

- Status choice: a revoked pull is answered with `MooncakeXferReqStatus.XFER_FAIL` (not `TIMEOUT`), because `TIMEOUT` sends the receiver into `timeout_reqs_to_recv` and retries forever; `XFER_FAIL` already routes into `xfer_failed_recving_reqs_ids` and the scheduler re-queues the request for a local prefill.
- Multi-request pulls: when a pull mixes revoked and live transfers, the revoked ones are answered first with `CONTINUE` + `XFER_FAIL`, then the existing loop replies for the live ones as before (`CONTINUE`/`FINISH` per pending tasks).
- The same `XFER_FAIL` path is now also taken when an entry is revoked while a pull was already waiting (previously a `RuntimeError`), so a revocation mid-pull cannot take down `send_kv_to_decode()`.
- The tombstone is pruned on the next `fetch_finished_sending_reqs()`, so no unbounded growth.
- CI change: `host-checks` installs `msgspec` and `pyzmq` and runs the new test file.

## Checklist

- [x] PR title follows Conventional Commits (`fix(kv_connector): .`)
- [x] Branch is rebased on current `main`, single squashed commit
- [x] Changes are minimal and scoped to the issue
- [x] No debug prints or leftovers; files end with a single trailing newline
- [x] Comments and error messages are complete English sentences where added
- [x] Changed Python files are formatted (`ruff check` / `ruff format --check`)
- [x] CPU-only regression tests pass with the patch and fail on baseline
- N/A - GPU/model/platform tests: not available on this VM (see Test Results)
- N/A - documentation: no user-visible API or workflow change beyond the fix and CI test entry
