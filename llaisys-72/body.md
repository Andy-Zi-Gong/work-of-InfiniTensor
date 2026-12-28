## Problem

The float32 to bfloat16 converter applies a finite-number rounding bias to NaN payloads. On `6bc784fa`, `0x7f800001` becomes `0x7f80` (positive infinity) and `0x7fffffff` becomes `0x8000` (negative zero). A NaN can disappear before an operator is checked.

## Change

Handle NaNs before rounding. Preserve the sign and upper payload bits and set the bfloat16 quiet bit. Finite values and infinities take the existing path. The standalone regression covers both signs, extreme payloads, infinities, negative zero and two halfway rounding cases.

## Verification

From the repository root, with a C++17 compiler:

```sh
c++ -std=c++17 -Iinclude test/test_bf16_cast.cpp src/utils/types.cpp -o test_bf16_cast
./test_bf16_cast
```

The test failed on the baseline and passed with the fix on Ubuntu 22.04 (GCC 11.4) and Windows (Zig C++ 0.13). I also ran a separate exhaustive CPU check on both systems:

| Check | Baseline | Patched |
| --- | ---: | ---: |
| FP32 NaN encodings losing NaN status or sign, out of 16,777,214 | 131,072 | 0 |
| Non-NaN BF16 values failing BF16 → FP32 → BF16 round-trip, out of 65,282 | 0 | 0 |

No CUDA kernels or end-to-end model runs were involved.
