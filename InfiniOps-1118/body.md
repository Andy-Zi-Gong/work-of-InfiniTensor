## Summary

- Keep `Config::Automatic()` for operators with `kAutomaticDefault = true` when tuning is enabled, instead of returning an empty `Config{}`.
- `ImplicitConfig()` now mirrors the tuning-disabled `DefaultConfig()` behavior for the automatic-default path.

## Motivation

Closes #1083.

With tuning enabled, `ImplicitConfig()` returned an empty `Config{}` unconditionally. That discarded the documented `kAutomaticDefault` contract (16 operator headers declare it) and routed those operators through online implementation resolution / tuning, pinning a recorded implementation index instead of letting providers perform their metadata-driven automatic selection.

The fix restores the same automatic sentinel in the tuning-enabled branch:

```cpp
static Config ImplicitConfig(Device::Type dev_type) {
  if (TuningManager::Instance().IsEnabled()) {
    if constexpr (detail::AutomaticDefault<Key>::value) {
      return Config::Automatic();
    }
    return Config{};
  }
  return DefaultConfig(dev_type);
}
```

This is the `ImplicitConfig` variant proposed in the issue. Selection of other (non automatic-default) operators under tuning is unchanged.

## Type of Change

- [x] `fix` — bug fix

## Platforms Affected

- [x] CPU (`WITH_CPU`)
- [x] NVIDIA (`WITH_NVIDIA`)
- [x] Iluvatar (`WITH_ILUVATAR`)
- [x] MetaX (`WITH_METAX`)
- [x] Cambricon (`WITH_CAMBRICON`)
- [x] Moore (`WITH_MOORE`)
- [x] Ascend (`WITH_ASCEND`)
- [x] PyTorch C++ bindings (`WITH_TORCH`)
- [x] Build system / CMake / CI
- [x] Python bindings / user-facing API

The change is in the shared `src/operator.h` dispatch/config path, so it affects every backend's implementation selection semantics when `TUNING` is enabled. It is logic-level and device independent.

## Smoke Test Result

Not run: this VM has no pytest test harness for InfiniOps installed; a CPU-only CMake smoke build was used instead.

```text
InfiniRT (CPU): RT_OK
InfiniOps CPU-only smoke configure: OPS_CONFIG_OK
InfiniOps CPU-only smoke build + install: OPS_BUILD_OK
compiler: gcc/g++ 11.x, cmake, ninja; Ubuntu VM (8 cores)
```

## Test Results on Supported Platforms

| Platform   | Affected | Build / Smoke Result | Full Result / Notes |
| ---------- | :------: | ------------------- | ------------------- |
| CPU        |    yes   | smoke build passed  | runtime smoke tests not run in this environment; change is in shared config path |
| NVIDIA     |    yes   | not built here      | shares the changed header; no CUDA device on this VM |
| Iluvatar   |    yes   | N/A                 | shares the changed header; hardware unavailable |
| MetaX      |    yes   | N/A                 | shares the changed header; hardware unavailable |
| Cambricon  |    yes   | N/A                 | shares the changed header; hardware unavailable |
| Moore      |    yes   | N/A                 | shares the changed header; hardware unavailable |
| Ascend     |    yes   | N/A                 | shares the changed header; hardware unavailable |

## Benchmark / Performance Impact

N/A (logic fix). It avoids unnecessary online tuning for automatic-default operators when tuning is enabled.

## Notes for Reviewers

- The alternative direction from the issue (`ResolveImplementationIndexOnline` returning the automatic sentinel) would touch the deeper resolution path; this patch keeps the change local to `ImplicitConfig`, matching `DefaultConfig`.
- I only built with `INFINI_OPS_SMOKE_BUILD=ON` / `WITH_CPU=ON` here. A full test run on an affected platform is still needed.
