## Summary

Convert the CPU clock difference directly to floating-point milliseconds in `src/native/cpu/runtime_.h`. Exercise a fixed interval in `tests/test_native_runtime.cc` without sleeping or depending on scheduler timing.

## Motivation

An intermediate integer microsecond count truncates the duration before conversion to milliseconds. A 500 ns interval reads as zero and a 1,500 ns interval reads as 0.001 ms rather than 0.0015 ms.

## Type of Change

- [x] `fix` - bug fix

## Platforms Affected

- [x] CPU (`WITH_CPU`)
- [x] Public headers / installed consumer API (implementation only)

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

The new `test_cpu_runtime` check failed before the fix. With synthetic CPU event timestamps, the fixed build returned 0.0005 ms for 500 ns and 0.0015 ms for 1,500 ns. Additional checks covered 0, 1, 999, 1,000 and 1,000,000 ns.

## Test Results on Supported Platforms

| Platform | Affected | Build / Smoke Result | Full Result / Notes |
| --- | :---: | --- | --- |
| CPU | Yes | Smoke passed | Full passed (12/12), including installation and external consumer |
| NVIDIA | No | N/A - not affected | No backend changes |
| Iluvatar | No | N/A - not affected | No backend changes |
| Hygon | No | N/A - not affected | No backend changes |
| MetaX | No | N/A - not affected | No backend changes |
| Moore | No | N/A - not affected | No backend changes |
| Cambricon | No | N/A - not affected | No backend changes |
| Ascend | No | N/A - not affected | No backend changes |
| T-Head | No | N/A - not affected | No backend changes |
| Mars | No | N/A - not affected | No backend changes |
| Kunlun | No | N/A - not affected | No backend changes |

## Benchmark / Performance Impact

N/A — correctness fix, no throughput claim.

## Notes for Reviewers

The regression uses the CPU event type only in a CPU-specific template branch. It skips the fractional interval if the clock cannot represent it. The public unit remains milliseconds and no accelerator timing implementation changes.

`clang-format` 21.1.8 passed on both changed files; `ruff check .` and `ruff format --check .` passed.
