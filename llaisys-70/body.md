## Problem

Assignment 2.3 makes the bias optional. On `6bc784fa`, calling `llaisys.Ops.linear(out, x, w, None)` fails with `AttributeError: 'NoneType' object has no attribute 'lib_tensor'` before the operator runs. Passing a null handle through the C API would still dereference `bias`.

## Change

- Accept an omitted bias or explicit `None` in Python. Forward a null handle as an empty `tensor_t` and keep the existing path for a supplied tensor. The C signature is unchanged.
- Exercise the small `(2, 4) × (3, 4)` input/weight case without a bias as well as with one. Leave the operator implementation to the assignment.

## Verification

Built the CPU library on Ubuntu 22.04 (GCC 11.4) and Windows (Zig C++ 0.13, C++17). Reproduced the Python exception on both baselines. The CPU runtime smoke test passed on Windows; the tensor representation test passed on Linux.

For an isolated binding check I linked a temporary FP32 test implementation in place of the unfinished linear kernel. The Python → C → C++ path passed with omitted, `None` and non-null bias on both systems. On Windows, the small cases with and without bias matched PyTorch 2.5.1 CPU. The test implementation is not part of this PR.

With a completed linear kernel, run `python test/ops/linear.py --device cpu` to exercise the added case. The starter kernel still calls `TO_BE_IMPLEMENTED()`; I did not run the full assignment suite or GPU kernels.
