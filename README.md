# Work of InfiniTensor

Contributions by [Andy-Gong](https://github.com/Andy-Zi-Gong) to [InfiniTensor](https://github.com/InfiniTensor).

**18 pull requests across 5 repositories** · Snapshot: 2026-12-31 (UTC+8) · [Live PR list](https://github.com/pulls?q=is%3Apr+org%3AInfiniTensor+author%3AAndy-Zi-Gong)

Each folder contains the PR description, an applicable patch, verification notes and links to the exact source revision. The PR links show current review and merge status.

| Folder | PR | Issue | Change | Opened |
| --- | --- | --- | --- | --- |
| [InfiniLM-683](./InfiniLM-683/) | [#683](https://github.com/InfiniTensor/InfiniLM/pull/683) | [#599](https://github.com/InfiniTensor/InfiniLM/issues/599) | Revoke expired Mooncake sends before releasing KV blocks | 2026-12-25 |
| [InfiniLM-691](./InfiniLM-691/) | [#691](https://github.com/InfiniTensor/InfiniLM/pull/691) | [#680](https://github.com/InfiniTensor/InfiniLM/issues/680) | Count streamed completion tokens using server usage | 2026-12-25 |
| [InfiniLM-693](./InfiniLM-693/) | [#693](https://github.com/InfiniTensor/InfiniLM/pull/693) | [#650](https://github.com/InfiniTensor/InfiniLM/issues/650) | Bind to localhost by default and support optional bearer authentication | 2026-12-26 |
| [InfiniLM-695](./InfiniLM-695/) | [#695](https://github.com/InfiniTensor/InfiniLM/pull/695) | — | Use actual completion length when evaluating prompt perplexity | 2026-12-26 |
| [InfiniOps-1118](./InfiniOps-1118/) | [#1118](https://github.com/InfiniTensor/InfiniOps/pull/1118) | [#1083](https://github.com/InfiniTensor/InfiniOps/issues/1083) | Preserve automatic-default dispatch when tuning is enabled | 2026-12-25 |
| [InfiniOps-1122](./InfiniOps-1122/) | [#1122](https://github.com/InfiniTensor/InfiniOps/pull/1122) | [#1076](https://github.com/InfiniTensor/InfiniOps/issues/1076) | Store the default tuning cache in a per-user directory | 2026-12-26 |
| [InfiniOps-1123](./InfiniOps-1123/) | [#1123](https://github.com/InfiniTensor/InfiniOps/pull/1123) | [#1075](https://github.com/InfiniTensor/InfiniOps/issues/1075) | Check a caller-supplied hardware identity before reusing a tuning cache | 2026-12-26 |
| [InfiniOps-1125](./InfiniOps-1125/) | [#1125](https://github.com/InfiniTensor/InfiniOps/pull/1125) | — | Keep separate tuning results for different tensor strides | 2026-12-26 |
| [gguf-15](./gguf-15/) | [#15](https://github.com/InfiniTensor/gguf/pull/15) | [#14](https://github.com/InfiniTensor/gguf/issues/14) | Validate metadata type tags before constructing the Rust enum | 2026-12-25 |
| [gguf-16](./gguf-16/) | [#16](https://github.com/InfiniTensor/gguf/pull/16) | — | Preserve hyphenated filenames when no model size label matches | 2026-12-26 |
| [llaisys-68](./llaisys-68/) | [#68](https://github.com/InfiniTensor/llaisys/pull/68) · Merged | [#56](https://github.com/InfiniTensor/llaisys/issues/56) | Create the causal attention mask on the query device | 2026-12-26 |
| [llaisys-69](./llaisys-69/) | [#69](https://github.com/InfiniTensor/llaisys/pull/69) · Merged | — | Prevent recursive formatting of Python tensors | 2026-12-26 |
| [llaisys-70](./llaisys-70/) | [#70](https://github.com/InfiniTensor/llaisys/pull/70) | — | Forward optional linear bias through Python and C bindings | 2026-12-28 |
| [llaisys-71](./llaisys-71/) | [#71](https://github.com/InfiniTensor/llaisys/pull/71) | — | Print a rank-zero tensor without accessing empty shape metadata | 2026-12-28 |
| [llaisys-72](./llaisys-72/) | [#72](https://github.com/InfiniTensor/llaisys/pull/72) | — | Preserve NaNs in FP32 to BF16 conversion | 2026-12-28 |
| [InfiniRT-69](./InfiniRT-69/) | [#69](https://github.com/InfiniTensor/InfiniRT/pull/69) | — | Detect broadcasts following singleton dimensions | 2026-12-31 |
| [InfiniRT-70](./InfiniRT-70/) | [#70](https://github.com/InfiniTensor/InfiniRT/pull/70) | — | Keep NaNs in host FP32 to BF16 conversion | 2026-12-31 |
| [InfiniRT-71](./InfiniRT-71/) | [#71](https://github.com/InfiniTensor/InfiniRT/pull/71) | — | Retain sub-microsecond CPU event intervals | 2026-12-31 |

## Archive conventions

- Use one `<repository>-<PR number>` folder per pull request. Update that folder when the branch changes.
- `README.md` records the commit, changed files, checks and limitations. `body.md` captures the upstream description. The patch uses the author’s GitHub no-reply address.
- Apply patches independently against the indicated upstream bases. A combined patch contains the entire PR diff, including follow-up commits. Upstream projects retain their own licenses.

Earlier snapshots: [December 25](new-contributions-20261225.md) · [December 26](new-contributions-20261226.md).
