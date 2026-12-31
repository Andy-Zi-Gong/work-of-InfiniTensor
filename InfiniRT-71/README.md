# InfiniRT #71 · Retain sub-microsecond CPU event intervals

[All contributions](../README.md) · [Upstream PR](https://github.com/InfiniTensor/InfiniRT/pull/71) · [PR description](body.md) · [Patch](InfiniRT-71.patch)

**fix(cpu): preserve sub-microsecond event elapsed times**

- Author: [Andy-Gong](https://github.com/Andy-Zi-Gong)
- Opened: 2026-12-31 (UTC+8) · Status at submission: open
- Branch: `Andy-Zi-Gong:fix/cpu-event-time-precision` → `InfiniTensor/InfiniRT:master`
- [Upstream base `375712e468`](https://github.com/InfiniTensor/InfiniRT/commit/375712e4681744e1df91ebd1e663835a778f5bc7) → [PR head `9720e1575e`](https://github.com/InfiniTensor/InfiniRT/commit/9720e1575ead6a914b97400c3b357100ba701815)

## Verification

The new `test_cpu_runtime` check failed before the fix. With synthetic CPU event timestamps, the fixed build returned 0.0005 ms for 500 ns and 0.0015 ms for 1,500 ns. Additional checks covered 0, 1, 999, 1,000 and 1,000,000 ns.

Ubuntu 22.04, GCC 11.4, CPU Release: 12/12 CTest cases passed in an independent build, including installation and an external consumer. No accelerator testing. See [commands and platform notes](body.md).

## Changes (+22 / −3)

- [src/native/cpu/runtime_.h](https://github.com/InfiniTensor/InfiniRT/blob/9720e1575ead6a914b97400c3b357100ba701815/src/native/cpu/runtime_.h)
- [tests/test_native_runtime.cc](https://github.com/InfiniTensor/InfiniRT/blob/9720e1575ead6a914b97400c3b357100ba701815/tests/test_native_runtime.cc)

## Apply independently

In a clean [InfiniRT](https://github.com/InfiniTensor/InfiniRT) checkout at `375712e4681744e1df91ebd1e663835a778f5bc7`:

```sh
git apply --check /path/to/InfiniRT-71/InfiniRT-71.patch
git apply /path/to/InfiniRT-71/InfiniRT-71.patch
```
