## Problem

`llaisys.Tensor((), dtype=llaisys.DataType.I32)` has one element but no shape or stride entries. The native debug printer subtracts one from an unsigned rank of zero, then tries to access the missing first dimension. I reproduced a segmentation fault on Ubuntu and an access violation on Windows at `6bc784fa`.

## Change

Print the scalar as one value at offset zero, reusing the existing dtype formatting. Compare `dim + 1` against the rank instead of subtracting from it. The regression initializes CPU storage directly, so it works before the `Tensor.load` assignment is implemented. It runs the native call in a child process and checks for the value `-37` in stdout.

## Verification

After building the CPU library and making the Python package available:

```sh
python test/test_tensor_debug.py
```

- Ubuntu 22.04, GCC 11.4, Python 3.10: the scalar regression and existing tensor representation test passed.
- Windows, Zig C++ 0.13, Python 3.9: the regression and CPU runtime smoke test passed. Additional checks printed I64, F32, F16 and BF16 scalars correctly. A `2 × 3` FP32 matrix printed identically before and after the change.

CPU only. No changes to the assignment implementations or GPU copy logic.
