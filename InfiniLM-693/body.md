## Summary

- Default `--host` (and `InferenceServer.host`) from `0.0.0.0` to `127.0.0.1`, so the server is only reachable from the local host unless the user explicitly opts in with `--host 0.0.0.0`.
- Add an optional `--api-key` option. When set, every endpoint except `/health` requires `Authorization: Bearer <key>` (constant-time comparison); without it behaviour is unchanged apart from the safer default bind address.

## Motivation

Closes #650.

The inference server listened on `0.0.0.0` by default and had no authentication at all, so any host on the network could consume GPU capacity and read model outputs.

## Type of Change

- [x] `fix` — bug fix

## Tests

Verification on the Ubuntu VM (Python 3.10, FastAPI `TestClient`, `infinilm` extension modules stubbed since the CPU-only VM has no compiled `_infinilm`):

```text
default host: 127.0.0.1 api_key: None
/health no key -> 200
chat no key -> 401
chat wrong key -> 401
chat right key (invalid JSON body) -> 400
no api_key configured -> 400
AUTH_TEST_OK
```

- `BaseConfig()` with `--model dummy` yields `host == "127.0.0.1"` and `api_key is None`; with `--api-key secret` yields `api_key == "secret"`.
- With an API key configured: `/health` remains public, a request without or with a wrong Bearer token gets 401, the right token reaches the handler (400 for an intentionally invalid JSON body).
- With no API key configured: no auth is enforced.

## Notes for Reviewers

- Breaking change in defaults: deployments that relied on the implicit `0.0.0.0` bind must now pass `--host 0.0.0.0` explicitly. That is the intent of the issue.
- Only `/health` is exempt from auth (kept public for orchestrator probes); `/v1/models` and the generation endpoints require the key.
- The key is passed on the command line as `--api-key`; reading it from an environment variable could be added separately if desired.
- No real model/GPU inference was run in this CPU-only environment.
