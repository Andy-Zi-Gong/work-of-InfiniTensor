## Summary

Store the default tuning cache under the user's cache directory instead of the working directory. Create missing parent directories when writing the cache.

- On POSIX, use `$XDG_CACHE_HOME/infini_ops/tuning.json` when `XDG_CACHE_HOME` is absolute. Otherwise use `$HOME/.cache/infini_ops/tuning.json`.
- On Windows, use `%LOCALAPPDATA%\infini_ops\tuning.json`.
- Fall back to `tuning.json` when the environment provides no cache location. An explicit `INFINI_OPS_TUNING_PATH` still takes precedence, including a relative path. `LoadTuningCache(path)` continues to use the supplied path.

## Motivation

Closes #1076. Processes launched in a shared working directory should not share a cache just because they start in the same directory.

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

`test_tuning_cache_paths` uses separate C++ processes to write and read the cache. It checks absolute XDG precedence, relative XDG fallback to HOME, an explicit nested relative override, and the no-directory fallback. It failed against `b4ad71b9` on the first case and against `82708660` on the second; both now pass.

clang-format 21.1.8 and Ruff 0.15.22 passed on the changed files. Windows, accelerator builds and the full Python smoke suite were not run on this CPU-only Linux VM.

## Benchmark / Performance Impact

N/A. This changes file placement, not implementation selection.

## Notes for Reviewers

This does not migrate existing files or coordinate concurrent writes to the same cache. Set `INFINI_OPS_TUNING_PATH` to keep using a specific file or to isolate jobs under the same account.
