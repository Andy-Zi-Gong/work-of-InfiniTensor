## Summary

- `scripts/test_perf.py`: request `stream_options={"include_usage": True}` and drain the stream past the `finish_reason` chunk so the trailing usage chunk is received.
- Count `total_tokens` from the server-reported `usage.completion_tokens` instead of the number of non-empty `delta.content` chunks; fall back to the content-chunk count when a server reports no usage.

## Motivation

Closes #680.

`benchmark_user()` incremented `total_tokens` once per non-empty `delta.content`. That is the number of text chunks, not the number of generated tokens (e.g. 6 tokens returned as 3 chunks reported 3 tok/s instead of 6 tok/s), and multi-byte token text can be held back by the tokenizer so several tokens produce one chunk.

The server already sends an OpenAI-compatible usage chunk after the finish_reason chunk when `stream_options.include_usage` is true (`inference_server.py`, `"choices": [], "usage": {"completion_tokens": ...}`). This PR consumes the full stream and uses that count for `total_tokens`, throughput and ms/token.

## Type of Change

- [x] `fix` — bug fix

## Type of Change (detail)

- [x] `fix` — bug fix
- [x] `test` — (mock verification only, not committed)

## Test Results

CPU-only mock (no model/GPU): `benchmark_user()` driven by a fake async OpenAI stream.

| Case | Expected | Result |
|---|---|---|
| 6 completion tokens returned as 3 content chunks + usage(6) | total_tokens = 6 | 6 ✓ |
| 3 tokens in 1 content chunk + usage(3) | 3 | 3 ✓ |
| no usage chunk (server without support) | fallback = non-empty content chunk count | 2 ✓ |

Also checked `stream_options == {"include_usage": True}` is passed to `chat.completions.create`, and `python3 -m py_compile scripts/test_perf.py` passes.

GPU/model inference and live server perf tests were not run in this CPU-only VM.

## Notes for Reviewers

- The loop no longer `break`s on `finish_reason`; this is required because the usage chunk is sent after it. If a server never sends usage, the stream still ends and the fallback chunk count is used.
- `end_time` is recorded after the stream is drained (including the usage chunk), which is the honest end of generation.
