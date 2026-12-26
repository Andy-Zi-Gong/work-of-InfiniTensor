## Summary

`scripts/test_perf.py` now requests streaming usage, drains the stream beyond `finish_reason`, and uses `usage.completion_tokens` for token counts and rates. A reported zero is valid. If the server sends no usage, the previous nonempty-content-chunk count remains an estimate.

## Motivation

Closes #680. Six generated tokens may arrive in three text chunks. Counting the chunks as tokens understates throughput and overstates time per token.

## Type of Change

- [x] `fix` — benchmark accounting and error reporting

## Test Results of Involved Models on Supported Platforms (Please attach screenshots)

Ubuntu CPU, Python 3.10.12:

- `python3 test/scripts/test_perf_stream.py -v`: 2 passed.
- `python3 -m pytest -q test/service/test_agent_protocol.py -k benchmark_clocks_ignore_metadata`: 4 passed.
- OpenAI SDK 2.15.0 with an in-process FastAPI route, simulated engine and mock HTTP transport: three content chunks with six reported tokens counted as six; one chunk with three counted as three. Two chunks without usage counted as two. A server rejecting `stream_options` returned HTTP 400 by default; opting out sent a single compatible request and succeeded.

No live model, GPU, inference example, offline benchmark or model sanity suite was run. The tests isolate stream accounting and the CLI, not model performance.

## Benchmark / Performance Impact

No speedup claimed. Timing includes receipt of the final usage chunk.

## Notes for Reviewers

For servers that reject `stream_options`, pass `--no-stream-options`. The benchmark does not automatically resubmit requests without the option. If every request fails, it raises a clear error rather than printing zero throughput. Successful runs with no generated tokens show `N/A` for time per token.

## CI

Local `scripts/format.py --check --path` on both changed files, Ruff 0.15.20 lint and format checks, `py_compile` and `git diff --check` passed. Hosted CI is separate.

## Checklist

- [x] **Title and branch:** `fix(perf)` and `fix/perf-usage-token-count` follow the repository conventions.
- [x] **Scope and design:** changes are limited to the benchmark and its regression tests.
- [x] **Code hygiene and Python:** reviewed the diff, formatting, comments and file endings.
- N/A **C++ and native build:** Python script only; no extension or kernel changes.
- [x] **Testing:** focused tests and skipped model runs are described above.
- [ ] **Hosted CI:** confirm format and Ruff on the published head.
- [x] **Documentation:** CLI help covers the compatibility switch and estimate.
- [x] **Security and safety:** no new dependencies, credentials or external test services.
