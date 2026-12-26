## Summary

- Default tuning cache path is no longer the relative `tuning.json` in the process CWD.
- New `DefaultTuningPath()` picks `$XDG_CACHE_HOME/infini_ops/tuning.json`, `$HOME/.cache/infini_ops/tuning.json` (POSIX), or `%LOCALAPPDATA%\infini_ops\tuning.json` (Windows), falling back to `tuning.json` when no variable is set.
- `FlushToDiskLocked()` creates the parent directory before writing the cache.
- `INFINI_OPS_TUNING_PATH` and explicit `LoadTuningCache(path)` still override the default.

## Motivation

Closes #1076.

The default tuning path was the relative path `"tuning.json"`, i.e. the process working directory. In containers, CI or shared working directories multiple jobs overwrite each other's tuning cache, and the file is hard for users to locate.

## Type of Change

- [x] `fix` — bug fix

## Platforms Affected

All backends (shared `src/tuning.cc` code path).

## Verification

- Ubuntu VM, CPU-only CMake build (`WITH_CPU=ON`, `INFINI_OPS_SMOKE_BUILD=ON`): `cmake --build build/ops --target infiniops -j 8` → `[100%] Built target infiniops` (tuning.cc recompiled and linked).
- Runtime behaviour (environment → file location) was not exercised by a dedicated C++ test in this environment; the logic is the straightforward `getenv` → path selection in `DefaultTuningPath()`.

## Notes for Reviewers

- `$XDG_CACHE_HOME` is honoured only when non-empty; falls back to `$HOME/.cache`. If neither is set, the previous relative `tuning.json` is used.
- The Windows path uses `LOCALAPPDATA`.
- An explicit `INFINI_OPS_TUNING_PATH` (or `LoadTuningCache(path)`) is unchanged.
