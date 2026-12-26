# Verification history for InfiniLM #683

## Updated CPU regression

On `422b08cb`, the revised tests alone had 5 failures and 2 passes. With the worker fix, 7 passed. Running the same tests with three service test modules gave 219 passes. These CPU checks use a fake engine and do not exercise real Mooncake P/D. The upstream CI workflow remains unchanged.

The old 2 failures / 5 passes figure was incorrect. The initial suite did not initialize the sender loop in one case and a mixed request could wait for the production timeout. The revised tests use a running loop, a recording engine and bounded waits. See the [current PR description](body.md) for the exact command.

## Historical runs on `00522c4e`

The following original records are retained for the earlier revision. Their baseline subset is not a full run of the revised test file. No new XDU run was performed for this change.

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
