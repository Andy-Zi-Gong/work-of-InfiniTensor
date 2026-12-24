# XDU GPU verification — InfiniLM PR #683

Run date: 2026-12-25 (Asia/Shanghai)

## Environment

- Xidian University HPC (Unischeduler), account `xdu26041213036`, login `login01`
- GPU queue `gpu_4090`; compute nodes `gpu06` / `gpu09`, NVIDIA GeForce RTX 4090 (24 GiB)
- Python 3.12.2 (conda env `pytorch-2.5.1`), PyTorch 2.5.1 + CUDA 12.4
- CUDA toolkit 12.4.0, CMake 3.31.11, GCC 11.3.1, NCCL 2.23.4 (CUDA 12.4)
- Job directory: `/public/home/xdu26041213036/jobs/infinilm_pr683`

## Stack built from source with the PR applied

The GPU validation runs the **patched** PR branch (`00522c4e`), not a pip wheel:

| Component | Source | Result |
|---|---|---|
| InfiniRT | `d648fe26` | built + installed |
| InfiniOps (pinned, `infiniops_ops_nvidia_infinilm.json`) | `6d7d2801` | built + installed |
| InfiniCCL | `41d3cd01` (NCCL 2.23.4) | built + installed |
| InfiniLM | PR branch `00522c4e` (`xmake` + editable install) | built + installed |

Job `150214` (`cpu_x86`): `BUILD4_ALL_DONE`; InfiniLM import fails on the login
node only because `libcuda.so.1` is absent there (no GPU on login nodes).

## GPU results

| Job | Node | Check | Result |
|---|---|---|---|
| `150229` | `gpu06` | `torch.cuda.is_available()`, 512×512 matmul | **True**, OK |
| `150229` | `gpu06` | `import infinilm` + `infinilm._core` | **INFINILM_IMPORT_OK** |
| `150229` | `gpu06` | `pytest test/runtime/test_mooncake_send_expiry.py` (new #683 test) | **7 passed** |
| `150229` | `gpu06` | `pytest test/runtime` (whole suite) | **97 passed, 36 subtests passed** |
| `150236` | `gpu09` | `examples/test_infer.py --device nvidia` on a 2-layer tiny Llama | **exit 0**, weights loaded (105 ms), `LLMEngine ... on device cuda`, 8 tokens generated in 232 ms |

The inference run is a real GPU forward/backward-free generation path: CUDA
device selection, KV cache allocation (`Static KV Cache, max_cache_len=4096`),
prefill and decode all executed on the RTX 4090 with the patched tree.

## Notes / limits

- The tiny model (`model_tiny/`) is a randomly initialised 2-layer Llama
  (hidden 64, 4 heads, vocab 154856) reusing the GLM tokenizer shipped on the
  cluster; its output text is meaningless by construction. It is used only to
  prove that the patched build loads and generates on GPU.
- A full Mooncake P/D run (two engines + RDMA transfer) was **not** executed;
  that needs a multi-process P/D deployment. The new test exercises the
  producer-side expiry/revocation state machine, which is CPU logic, and it is
  now also verified inside the GPU-built environment.
- Cluster restrictions: login nodes have no outbound internet except a PyPI
  mirror, so all sources (InfiniCore components, CUTLASS, nlohmann/json,
  spdlog, xmake) were fetched on the workstation and uploaded by SFTP.

## Evidence files

- `build4.150214.log` — source build of the patched stack (`cpu_x86`)
- `gpujob.150229.log` — GPU checks: CUDA, import, 7/7 PR test, 97 runtime tests
- `gpuinfer.150236.log` — GPU inference run of the patched build
