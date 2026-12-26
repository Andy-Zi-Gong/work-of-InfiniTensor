# Earlier verification notes for InfiniLM #683

### The fix

- `fetch_finished_sending_reqs()` removes an expired entry from
  `reqs_need_send` **before** reporting `p_req_id` as `finished_sending`, so
  the scheduler cannot free blocks that a late pull can still address.
- A bounded tombstone (`REVOKED_SEND_TOMBSTONE_SECONDS = 900`) answers late
  pulls with `MooncakeXferReqStatus.XFER_FAIL`; the receiver already routes
  that into a local-prefill fallback.
- Late `reqs_to_send` / `reqs_not_processed` metadata for a revoked transfer is
  ignored instead of resurrecting the entry.
- Adds `test/runtime/test_mooncake_send_expiry.py` and wires it into the
  `host-checks` CI job.

### Verification (Ubuntu VM, Python 3.10, no GPU)

| Check | Result |
|---|---|
| `python3 -m pytest test/runtime/test_mooncake_send_expiry.py -q` — baseline | 2 failed, 5 passed |
| same, with patch | 7 passed |
| `ruff check` + `ruff format --check` on changed Python files | pass |
| Existing `test/runtime` suite | not runnable here: compiled `_infinilm` extension absent |

The failing baseline cases show the old code keeping the expired entry in
`reqs_need_send` (with `local_block_ids=[3]`) and a late pull reaching
`_build_transfer_params` with released block IDs. Hardware/model inference
tests were not run on this VM (no GPU, Mooncake engine or model weights).

### Independent re-run on XDU HPC

- Xidian University HPC (`login01`), queue `cpu_x86`,
  job **150120** on compute node `cu03`, Python 3.12.2.
- Patched PR branch: **7 passed**; baseline `main` subset: **2 failed, 1 passed**.
- Logs and hashes: [`InfiniLM-683/xdu-evidence`](./xdu-evidence/README.md).

### XDU GPU validation (RTX 4090)

The patched branch was built from source on XDU (InfiniRT + pinned InfiniOps +
InfiniCCL + InfiniLM, job **150214**) and run on NVIDIA RTX 4090 nodes:

- Job **150229** (`gpu06`): `torch.cuda.is_available() == True`, `import infinilm` OK,
  `pytest test/runtime/test_mooncake_send_expiry.py` → **7 passed**,
  `pytest test/runtime` → **97 passed, 36 subtests passed**.
- Job **150236** (`gpu09`): `examples/test_infer.py --device nvidia` on a tiny
  2-layer Llama → **exit 0**, weights loaded, `LLMEngine ... on device cuda`,
  8 tokens generated in 232 ms.

Full notes: [`InfiniLM-683/xdu-gpu-evidence`](./xdu-gpu-evidence/README.md).
