## Summary
`repr(llaisys.Tensor((2, 3)))` raises `RecursionError`: formatting a bound method asks for the representation of its owner, which calls `Tensor.__repr__` again. Call the metadata accessors instead, and use the enum names so that the output remains readable across Python versions.

Example: `<Tensor shape=(2, 3), dtype=I64, device=CPU:0>`.

## Verification
Reproduced on `main` with the native CPU library built with GCC 11 (C++17). With the patch, `python3 -m pytest -q test/test_tensor_repr.py` passed (1 test covering a matrix and a vector with different dtypes). No GPU or PyTorch needed.
