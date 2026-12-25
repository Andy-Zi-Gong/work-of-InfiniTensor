# Four more InfiniTensor PRs (2026-12-26)

| Repo | Issue | PR | Fix | Verification |
| --- | --- | --- | --- | --- |
| InfiniLM | [#650](https://github.com/InfiniTensor/InfiniLM/issues/650) | [#693](https://github.com/InfiniTensor/InfiniLM/pull/693) | default host `0.0.0.0` → `127.0.0.1`; optional `--api-key` Bearer auth on all endpoints except `/health` | VM TestClient checks (200 / 401 / 401 / 400), py_compile |
| llaisys | [#56](https://github.com/InfiniTensor/llaisys/issues/56) | [#68](https://github.com/InfiniTensor/llaisys/pull/68) | create causal mask on `query.device`; drop no-op `attn_bias.to(query.dtype)` | py_compile (no torch/GPU on VM) |
| InfiniOps | [#1076](https://github.com/InfiniTensor/InfiniOps/issues/1076) | [#1122](https://github.com/InfiniTensor/InfiniOps/pull/1122) | default tuning cache under `$XDG_CACHE_HOME` / `$HOME/.cache` / `%LOCALAPPDATA%` instead of CWD; create parent dir | CPU-only CMake build: `infiniops` target built |
| InfiniOps | [#1075](https://github.com/InfiniTensor/InfiniOps/issues/1075) | [#1123](https://github.com/InfiniTensor/InfiniOps/pull/1123) | optional hardware identity (`INFINI_OPS_HARDWARE_ID`) in tuning cache header; mismatch invalidates cache | CPU-only CMake build: `infiniops` target built |
