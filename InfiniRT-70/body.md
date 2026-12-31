## Summary

Handle NaNs before adding the rounding bias in `src/data_type.h`. Retain the sign and high payload bits and set the BF16 quiet bit. Add bit-pattern tests for both NaN signs, infinity and a finite tie.

## Motivation

The finite rounding path can erase a low NaN payload (`0x7f800001` becomes infinity) or carry past the sign bit (`0xffffffff` becomes zero). Both cases hide the NaN from the caller.

## Type of Change

- [x] `fix` - bug fix

## Platforms Affected

- [x] CPU (`WITH_CPU`)
- [x] Public headers / installed consumer API (implementation only)
- [x] Shared host-side logic in builds with accelerator backends

## Smoke Build and Test Result

Ubuntu 22.04 x86-64, GCC 11.4, CMake 3.22.1, Ninja. Tested independently against `375712e46817`.

```sh
cmake -S . -B build -G Ninja -DWITH_CPU=ON -DINFINI_RT_BUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j4
ctest --test-dir build --output-on-failure
```

```text
12/12 Test #12: test_install_consumer ............   Passed
100% tests passed, 0 tests failed out of 12
```

Both NaN cases failed in `test_core` before the fix. An additional local sweep of all 16,777,214 FP32 NaN bit patterns found 131,072 results that lost NaN classification or sign before the fix and none after it. All 65,282 non-NaN BF16 patterns round-tripped through FP32 in both builds.

## Test Results on Supported Platforms

| Platform | Affected | Build / Smoke Result | Full Result / Notes |
| --- | :---: | --- | --- |
| CPU | Yes | Smoke passed | Full passed (12/12), including installation and external consumer |
| NVIDIA | Shared host code | Not run | No SDK/device available |
| Iluvatar | Shared host code | Not run | No SDK/device available |
| Hygon | Shared host code | Not run | No SDK/device available |
| MetaX | Shared host code | Not run | No SDK/device available |
| Moore | Shared host code | Not run | No SDK/device available |
| Cambricon | Shared host code | Not run | No SDK/device available |
| Ascend | Shared host code | Not run | No SDK/device available |
| T-Head | Shared host code | Not run | No SDK/device available |
| Mars | Shared host code | Not run | No SDK/device available |
| Kunlun | Shared host code | Not run | No SDK/device available |

## Benchmark / Performance Impact

N/A — correctness fix, no throughput claim.

## Notes for Reviewers

The magnitude check is strictly greater than infinity. The existing round-to-nearest-even path remains unchanged for all non-NaNs. This affects the host conversion helper, not native accelerator conversion intrinsics. Accelerator maintainers: please confirm the shared code in an SDK-enabled build if available.

`clang-format` 21.1.8 passed on both changed files; `ruff check .` and `ruff format --check .` passed.
