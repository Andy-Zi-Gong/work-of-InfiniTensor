## Summary
- Include each tensor's element strides in `TuningSignature` equality and hashing.
- Round-trip strides in the JSON cache. Reject stride lists with the wrong rank or non-integer elements.
- Exercise a cache miss across layouts and verify that both choices survive reloading the file.

## Motivation
A contiguous FP32 `[2, 3]` tensor (strides `[3, 1]`) and a transposed view of the same shape (strides `[1, 2]`) currently share one tuning entry. A hit can bypass benchmarking for the second layout. The new test reproduced that unexpected hit before the change. This concerns tensor metadata, not vector-valued operator attributes.

## Type of Change
- [x] `fix` — bug fix

## Platforms Affected
Shared host-side tuning code for CPU and accelerator backends. No kernel or Python API changes.

## Smoke Test Result
```text
cmake -S ops -B build -DWITH_CPU=ON -DGENERATE_PYTHON_BINDINGS=OFF -DINFINI_OPS_SMOKE_BUILD=ON -DINFINI_RT_ROOT=$INFINI_RT_ROOT -DCMAKE_INSTALL_PREFIX=$INFINI_OPS_INSTALL_PREFIX -DFETCHCONTENT_SOURCE_DIR_NLOHMANN_JSON=$PWD/../json
cmake --build build --target infiniops -j 6
[100%] Built target infiniops
cmake --install build
python3 -m pytest --noconftest -q ops/tests/test_cpp_api.py -k 'not iluvatar and not ascend'
1 failed, 11 passed, 2 deselected
python3 -m pytest --noconftest -q ops/tests/test_cpp_api.py -k tuning
3 passed, 11 deselected
```

The only failure in the broader run, `test_cpp_configless_calls_use_first_active_implementation`, also fails on an independently built, unmodified `b4ad71b9` with the same configuration (`Abs` unavailable and `OperatorFactory<ConfiglessSelection>` incomplete). In contrast, the new stride regression failed against that baseline and passes with this patch.

## Test Results on Supported Platforms
CPU: Ubuntu, GCC 11.4, C++17. These are standalone C++ API checks; the full Python smoke suite was not run (no PyTorch on this VM). NVIDIA, Iluvatar, MetaX, Cambricon, Moore, Ascend and other accelerators were not available. Accelerator CI coverage would be appreciated.

## Benchmark / Performance Impact
No performance claim. Different layouts can now create separate cache entries.

## Notes for Reviewers
The cache version stays at 1. Existing entries without stride information still load, but do not match a newly built non-scalar tensor signature; these layouts are tuned again rather than guessing the original layout. The C++ `TensorSig` layout changes, so consumers should rebuild with the updated headers.
