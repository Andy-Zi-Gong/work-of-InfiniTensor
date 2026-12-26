# InfiniLM #693 · Bind to localhost by default and support optional bearer authentication

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/693) · [PR description](body.md) · [Combined patch](InfiniLM-693.patch)

**fix(server): bind localhost by default and add optional API key auth**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/server-default-host-api-key` → `InfiniTensor/InfiniLM:main`
- [Upstream base `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR head `03c7b8537b`](https://github.com/InfiniTensor/InfiniLM/commit/03c7b8537b88d366a11aba982326b75b4aea983f)
- Related issue: [#650](https://github.com/InfiniTensor/InfiniLM/issues/650)

## Verification

207 tests and 28 subtests passed using CPU stubs, including the positional constructor regression and FastAPI route checks. `api_key` is keyword-only. The default host changed to localhost. No live inference was run.

## Files at this revision (+80 / −4)

- [README.md](https://github.com/InfiniTensor/InfiniLM/blob/03c7b8537b88d366a11aba982326b75b4aea983f/README.md) · modified
- [python/infinilm/base_config.py](https://github.com/InfiniTensor/InfiniLM/blob/03c7b8537b88d366a11aba982326b75b4aea983f/python/infinilm/base_config.py) · modified
- [python/infinilm/server/inference_server.py](https://github.com/InfiniTensor/InfiniLM/blob/03c7b8537b88d366a11aba982326b75b4aea983f/python/infinilm/server/inference_server.py) · modified
- [test/service/test_agent_protocol.py](https://github.com/InfiniTensor/InfiniLM/blob/03c7b8537b88d366a11aba982326b75b4aea983f/test/service/test_agent_protocol.py) · modified

## Apply the patch

This is the complete PR diff, not just its last commit. From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-693/InfiniLM-693.patch
git apply /path/to/InfiniLM-693/InfiniLM-693.patch
```
