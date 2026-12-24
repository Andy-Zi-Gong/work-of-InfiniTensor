# XDU HPC verification — InfiniLM PR #683

Run date: 2026-12-25 (Asia/Shanghai)

## Environment

- Cluster: Xidian University HPC (景行调度器 / Unischeduler), login `login01` (`10.150.2.4`)
- Account: `xdu26041213036`
- Job directory: `/public/home/xdu26041213036/jobs/infinilm_pr683`
- Queue: `cpu_x86`, job `150120`, executed on compute node `cu03`
- Python: 3.12.2 (`~/venvs/anysleep/bin/python`), plus `pytest`, `msgspec`, `pyzmq`, `httpx`
- Code: `git archive` of the PR branch (`00522c4e`, patched) and of its parent `main`
  snapshot (`0089e459`, baseline); the two tarballs and both worker files were
  SHA-256 checked on the compute node.

## Result — job 150120 (DONE, exit 0)

| Run | Command | Result |
|---|---|---|
| Patched (PR #683) | `pytest test/runtime/test_mooncake_send_expiry.py -q` | **7 passed** |
| Baseline (`main` before PR), bounded subset | same file, `-k "expired_send_is_revoked or late_pull_after_expiry or live_pull_still"` | **2 failed, 1 passed** |

The two baseline failures are the issue #599 reproductions:

- `test_expired_send_is_revoked_when_reported_to_scheduler` — the expired entry
  stays in `reqs_need_send`.
- `test_late_pull_after_expiry_fails_without_touching_released_blocks` — a late
  pull reaches `_build_transfer_params` with released block IDs instead of
  being refused.

The full baseline suite was also attempted in job `150118`; it reached the
mixed revoked+live pull case and entered the old 480-second wait (the same
defect), so that job was terminated and the bounded baseline subset above was
run instead in job 150120.

## Evidence files

- `out.150120.log` — scheduler stdout for the successful comparison job
- `patched.out` — `7 passed in 0.19s`
- `baseline-subset.out` — `2 failed, 1 passed, 4 deselected in 0.29s`
- `out.150118.log` — first job (patched 7 passed; baseline hung on mixed pull)
