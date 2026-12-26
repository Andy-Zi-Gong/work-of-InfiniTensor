# InfiniLM #693 · Bind to localhost by default and support optional bearer authentication

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniLM/pull/693) · [PR description](body.md) · [Patch](InfiniLM-693.patch)

**fix(server): bind localhost by default and add optional API key auth**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-26 (UTC+8) · Status on 2026-12-26: open
- Branch: `Andy-Zi-Gong:fix/server-default-host-api-key` → `InfiniTensor/InfiniLM:main`
- [Parent `422b08cb67`](https://github.com/InfiniTensor/InfiniLM/commit/422b08cb67c3918372e9c3d4696e56f59d73a2d5) → [PR commit `bc25f42142`](https://github.com/InfiniTensor/InfiniLM/commit/bc25f42142a07821cd0131839618ee792a9991b4)
- Related issue: [#650](https://github.com/InfiniTensor/InfiniLM/issues/650)

## Verification

FastAPI TestClient with the native engine stubbed: health returned 200, missing and incorrect keys returned 401, and a valid key reached request parsing. Also checked default options and operation without a configured key. No live model was used.

## Files at this revision (+40 / −2)

- [python/infinilm/base_config.py](https://github.com/InfiniTensor/InfiniLM/blob/bc25f42142a07821cd0131839618ee792a9991b4/python/infinilm/base_config.py) · modified
- [python/infinilm/server/inference_server.py](https://github.com/InfiniTensor/InfiniLM/blob/bc25f42142a07821cd0131839618ee792a9991b4/python/infinilm/server/inference_server.py) · modified

## Apply the patch

From a clean checkout of [InfiniTensor/InfiniLM](https://github.com/InfiniTensor/InfiniLM) at `422b08cb67c3918372e9c3d4696e56f59d73a2d5`, run:

```sh
git apply --check /path/to/InfiniLM-693/InfiniLM-693.patch
git apply /path/to/InfiniLM-693/InfiniLM-693.patch
```
