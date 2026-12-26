## Summary

- Add an optional hardware identity to the tuning cache file header (`"hardware"`), read from `INFINI_OPS_HARDWARE_ID`.
- On load, a cache whose recorded hardware identity differs from the current `INFINI_OPS_HARDWARE_ID` is ignored (re-tuning starts from an empty cache).
- Backward compatible: cache files without the field, and runs where the variable is unset, behave as before.

## Motivation

Closes #1075.

`CacheKey` is `operator_name + Device::Type + TuningSignature` and contains no hardware information, so a `tuning.json` written on one GPU model/driver is silently reused on another card of the same `Device::Type` and may pin a suboptimal implementation. Writing the hardware identity into the cache header and invalidating on mismatch is the header-based option suggested in the issue.

## Usage

```sh
export INFINI_OPS_HARDWARE_ID="RTX4090|driver-560.94"
```

The value is free-form; it is stored in the file header and compared verbatim.

## Verification

- Ubuntu VM, CPU-only CMake build (`WITH_CPU=ON`, `INFINI_OPS_SMOKE_BUILD=ON`): `cmake --build build/ops --target infiniops -j 8` → `[100%] Built target infiniops` (tuning.cc recompiled and linked).
- No runtime C++ unit test was added in this environment.

## Notes for Reviewers

- This is the header-based part of the suggestion. Automatic detection of device model/driver (e.g. `cudaGetDeviceProperties`) would need a new InfiniRT device-query API; the env var lets callers and CI identify hardware now.
- The header check only applies when both the stored value and the current `INFINI_OPS_HARDWARE_ID` are present and differ.
