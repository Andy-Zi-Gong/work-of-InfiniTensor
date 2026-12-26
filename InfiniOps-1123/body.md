## Summary

Add an optional, caller-supplied `INFINI_OPS_HARDWARE_ID` to the tuning cache header. For example, a deployment can set `INFINI_OPS_HARDWARE_ID="RTX4090|driver-560.94"` before starting the process.

- Ignore the entire cache on load only when the stored and current IDs are both non-empty and differ. Matching IDs reuse the cache.
- A missing or empty ID on either side means unknown, not a mismatch. Legacy caches remain readable. An unset or empty environment variable writes no `hardware` field.

## Motivation

Closes #1075. The device type alone does not distinguish GPU models or driver versions. This implements an opt-in file-header check, not automatic hardware detection.

## Type of Change

- [x] `fix` — bug fix

## Platforms Affected

All backends use the shared host-side tuning manager. No kernel or binding changes.

## Smoke Test Result

Ubuntu CPU-only build and install (`WITH_CPU=ON`, `INFINI_OPS_SMOKE_BUILD=ON`, `GENERATE_PYTHON_BINDINGS=OFF`).

```text
python3 -m pytest --noconftest -q tests/test_cpp_api.py -k 'tuning or cpp_operator_call_instantiation_smoke'
4 passed, 10 deselected
```

## Test Results on Supported Platforms

`test_tuning_cache_hardware_id` uses separate C++ processes to check matching and mismatched labels, missing and empty IDs on either side, and the serialized header. It failed against `b4ad71b9` on header serialization and against `23aef4fd` when the reader had no label. Both cases now pass.

clang-format 21.1.8 and Ruff 0.15.22 passed on the changed files. Tests use synthetic IDs, not hardware probes. No accelerator builds or full Python smoke suite were run on this CPU-only Linux VM.

## Benchmark / Performance Impact

N/A. A known mismatch requires tuning again; no speedup is claimed.

## Notes for Reviewers

The label applies to the whole file. Set it consistently on every writer and reader; a writer without a label will omit the field on its next flush. To keep multiple hardware configurations side by side, use separate `INFINI_OPS_TUNING_PATH` values.
