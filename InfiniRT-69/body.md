## Summary

Check the shape and stride of each axis with the same index in `TensorView::HasBroadcastDim()`. Add positive and negative cases for shape `{2, 1, 3}` in `tests/test_core.cc`.

## Motivation

On `master`, the predicate advances its captured index only on the right side of `&&`. Once it encounters an extent of one, it keeps checking that axis and misses later broadcasts. For example, strides `{1, 0, 0}` broadcast the last dimension, while `{3, 0, 1}` do not.

## Type of Change

- [x] `fix` - bug fix

## Platforms Affected

- [x] CPU (`WITH_CPU`)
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

`test_core` failed on the first layout with only the test added. An additional local check enumerated ranks 0–6, extents in {1, 2} and strides in {0, 1}. Against the per-axis definition, mismatches went from 2,550/5,461 to 0/5,461.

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

This is a focused fix for `master`. The [infinirt-next implementation](https://github.com/InfiniTensor/InfiniRT/blob/55d1dff91b/src/tensor_view.cc#L100-L110) already iterates by axis. This patch does not import its rank validation or exception behavior. Accelerator maintainers: please confirm the shared code in an SDK-enabled build if available.

`clang-format` 21.1.8 passed on both changed files; `ruff check .` and `ruff format --check .` passed.
