## Summary

Closes #650.

- Bind the inference server to `127.0.0.1` by default. Deployments that previously relied on listening on all IPv4 interfaces must now set `--host 0.0.0.0` explicitly.
- Add optional `--api-key` authentication. With a key configured, every HTTP route except `/health` requires `Authorization: Bearer <key>`. No key is required by default.
- Keep all existing `InferenceServer` positional arguments in their original order. The new `api_key` is keyword-only. Document the CLI and Python usage and add regression coverage for the constructor and HTTP behavior.

## Verification

Ubuntu, Python 3.10, CPU only:

- `python3 -m pytest -q test/scripts/test_base_config_device_detection.py test/service/test_agent_protocol.py` — 207 passed, 28 subtests passed, 2 dependency deprecation warnings.
- The new positional-argument regression failed on the earlier PR revision (`bc25f421`) and passes now. An independent signature comparison with `422b08cb` confirmed all 33 existing parameters retain their order, kinds and defaults except for the intended host default.
- `ruff check` and `ruff format --check` on all three changed Python files passed with Ruff 0.15.20. `git diff --check` passed.

The HTTP checks use FastAPI `TestClient` with inference dependencies stubbed. No real model or GPU inference was run.
