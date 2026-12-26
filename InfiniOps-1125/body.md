## Summary

A contiguous `[2, 3]` FP32 tensor (strides `[3, 1]`) and a transposed view of the same shape (strides `[1, 2]`) used to share a tuning cache entry. A hit for one layout could skip tuning for the other.

- Include element strides in `TuningSignature` construction, equality, hashing and JSON round trips. Reject stride lists with the wrong rank or non-integer elements.
- Write cache version 2 so older readers reject the file instead of collapsing distinct layouts. Read both versions 1 and 2. An entry without strides still matches a layout-free signature, but not a ranked tensor with known strides.
- Test layout separation before and after reload, version handling and malformed stride lists.

## Compatibility

`TuningSignature::TensorSig` changes its C++ layout. Rebuild the library and its C++ consumers together; do not mix headers and binaries from different revisions. Cache versioning protects persisted data, not the ABI. When running both releases, use separate `INFINI_OPS_TUNING_PATH` values: an older process can still replace the file when it records a new result.

## Verification

Built and installed the patch and unmodified `b4ad71b9` separately on Ubuntu with C++17, `WITH_CPU=ON`, `INFINI_OPS_SMOKE_BUILD=ON` and Python bindings disabled. Each test used the matching headers and shared library.

- `python3 -m pytest --noconftest -q tests/test_cpp_api.py -k tuning`: **3 passed** on this branch, 2 on the baseline.
- Separate old/new C++ processes: recording indices 7 and 12 returned 12/12 after reload on the baseline and 7/12 on this branch. The old reader rejected v2. The new reader loaded v1 scalar and layout-free entries, missed both ranked layouts, and wrote v2 on the next record.
- `python3 -m pytest --noconftest -q tests/test_cpp_api.py -k 'not iluvatar and not ascend'`: 11 passed, 1 failed, 2 deselected (baseline: 10 passed, 1 failed, 2 deselected). Both failed to compile `test_cpp_configless_calls_use_first_active_implementation` because `Abs` was unavailable and `OperatorFactory<ConfiglessSelection>` was incomplete in this configuration.
- Changed files passed clang-format 21.1.8 and Ruff 0.15.22 checks. No accelerator, full Python smoke suite or performance benchmark was run.
