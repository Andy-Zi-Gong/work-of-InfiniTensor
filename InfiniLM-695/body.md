## Summary

`scripts/test_ppl_service.py` keeps `usage.prompt_tokens` authoritative. If absent, it subtracts the reported `usage.completion_tokens` from the echoed logprob count, including when the completion count is zero.

## Motivation

`max_tokens` is a limit, not the generated length. With echoed logprobs `[null, -0.25, -0.5]`, no generated tokens and a limit of one, subtracting the limit silently drops the last prompt score. With `completion_tokens=0`, the result is now `(NLL, count) = (0.75, 2)` instead of `(0.25, 1)`.

**Compatibility:** if neither count is present and generation is allowed, the evaluator now reports an error instead of guessing the prompt boundary. For services that support prompt-only scoring, use `--max-tokens 0` to allow scoring without usage counts.

## Type of Change

- [x] `fix` — prompt scoring and validation of ambiguous responses

## Test Results of Involved Models on Supported Platforms (Please attach screenshots)

Ubuntu CPU, Python 3.10.12:

- `python3 test/scripts/test_ppl_service.py -v`: 5 passed, including early stopping, zero completions, missing/null/empty usage and prompt-only requests.
- In-process FastAPI completions route with a simulated engine and controlled response variants: explicit prompt counts scored as before; one generated token under a limit of three scored `(0.75, 2)`. Without either count, a limit of one raised the expected error and a limit of zero scored `(0.75, 2)`.

No live model, GPU, inference example, offline benchmark or model sanity suite was run. This change only affects interpretation of the returned scores.

## Benchmark / Performance Impact

N/A. No performance claim or extra service request.

## Notes for Reviewers

The request format is unchanged. A total token count alone cannot distinguish the prompt from generated content. The evaluator relies on the service returning accurate counts for the echoed logprobs.

## CI

Local `scripts/format.py --check --path` on both changed files, Ruff 0.15.20 lint and format checks, `py_compile` and `git diff --check` passed. Hosted CI is separate.

## Checklist

- [x] **Title and branch:** `fix(ppl)` and `fix/ppl-completion-count` follow the repository conventions.
- [x] **Scope and design:** changes are limited to the evaluator and its regression tests.
- [x] **Code hygiene and Python:** reviewed the diff, formatting, comments and file endings.
- N/A **C++ and native build:** Python script only; no extension or kernel changes.
- [x] **Testing:** focused tests and skipped model runs are described above.
- [ ] **Hosted CI:** confirm format and Ruff on the published head.
- [x] **Documentation:** CLI help and the compatibility note explain prompt-only scoring.
- [x] **Security and safety:** no new dependencies, credentials or external test services.
