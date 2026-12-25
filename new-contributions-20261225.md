# New InfiniTensor contributions (2026-12-25)

Three additional issue-driven PRs opened from fixes implemented on the Ubuntu VM.

| Area | Issue | PR | Summary | Local verification |
| --- | --- | --- | --- | --- |
| InfiniOps tuning / dispatch | [#1083](https://github.com/InfiniTensor/InfiniOps/issues/1083) | [#1118](https://github.com/InfiniTensor/InfiniOps/pull/1118) | `ImplicitConfig()` keeps `Config::Automatic()` for `kAutomaticDefault` operators when tuning is enabled | CPU-only smoke build (`WITH_CPU=ON`, `INFINI_OPS_SMOKE_BUILD=ON`): RT_OK / OPS_BUILD_OK |
| InfiniLM benchmark script | [#680](https://github.com/InfiniTensor/InfiniLM/issues/680) | [#691](https://github.com/InfiniTensor/InfiniLM/pull/691) | `test_perf.py` uses server `usage.completion_tokens` and drains the stream past `finish_reason` | `py_compile` + mock async stream test (6 tokens / 3 chunks → 6; fallback 2) |
| ggus (Rust GGUF reader) | [#14](https://github.com/InfiniTensor/gguf/issues/14) | [#15](https://github.com/InfiniTensor/gguf/pull/15) | validate metadata value-type tag instead of constructing invalid enum via `read::<T>()` (UB) | `cargo test -p ggus`: 63 passed (2 new regression tests) |

## Details

### InfiniOps #1118 — tuning + kAutomaticDefault

`src/operator.h` `ImplicitConfig()` returned an empty `Config{}` whenever tuning was enabled, discarding the `kAutomaticDefault` contract. It now returns `Config::Automatic()` for `AutomaticDefault<Key>` operators and keeps the empty config for other operators. This mirrors `DefaultConfig()`.

### InfiniLM #691 — streaming token count

`benchmark_user()` used the number of non-empty `delta.content` chunks as `total_tokens`.
Now requests `stream_options={"include_usage": True}`, drains the stream (does not break at
`finish_reason`), and uses `usage.completion_tokens`; falls back to content-chunk count
when a server reports no usage.

### gguf #15 — invalid metadata type tag

`GGufReader::read::<GGufMetaDataValueType>()` read raw bytes into an enum with 13 valid
discriminants (immediate UB for other tags in release). `GGufMetaDataValueType` now derives
`TryFromPrimitive`; `read_value_type()` validates a `u32` tag and returns
`GGufReadError::InvalidMetaDataValueType(tag)`. Used by `read_meta_kv()`, `read_arr_header()`,
`read_integer()` and `read_unsigned()`. New tests cover tag 32.
