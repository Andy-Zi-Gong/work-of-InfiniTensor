## Problem
When an OpenAI-compatible service omits `usage.prompt_tokens`, the PPL evaluator currently subtracts `max_tokens` from the number of echoed logprobs. This is a limit rather than the number generated. Early stopping can silently drop prompt scores or cause short windows to be rejected.

For example, given `[null, -0.25, -0.5]`, `completion_tokens=0` and `max_tokens=1`, the old `(NLL, count)` was `(0.25, 1)` instead of `(0.75, 2)`.

## Change
Keep explicit prompt usage authoritative. Otherwise subtract the reported completion count, including zero. Fall back to the previous estimate only when neither count is available, including a null `usage` object. The request format is unchanged.

## Verification
`python3 test/scripts/test_ppl_service.py -v` (4 tests passed) and `python3 -m py_compile scripts/test_ppl_service.py test/scripts/test_ppl_service.py` on Linux / Python 3.10. HTTP responses were mocked; no live model or GPU was used.
