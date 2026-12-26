## Summary

`test/ops/self_attention.py` — build the causal mask on the same device as `query`, and drop the no-op `attn_bias.to(query.dtype)` call.

```diff
-    temp_mask = torch.ones(L, S, dtype=torch.bool).tril(diagonal=S-L)
+    temp_mask = torch.ones(L, S, dtype=torch.bool, device=query.device).tril(
+        diagonal=S-L
+    )
     attn_bias.masked_fill_(temp_mask.logical_not(), float("-inf"))
-    attn_bias.to(query.dtype)
```

## Motivation

Fixes #56.

`torch_self_attention()` created `attn_bias` on `query.device` but the `temp_mask` defaulted to CPU. Running `python test/ops/self_attention.py --device nvidia` therefore failed with a device-mismatch error at `attn_bias.masked_fill_`.

`Tensor.to()` returns a new tensor, so the old `attn_bias.to(query.dtype)` statement had no effect (and `attn_bias` is already allocated with `query.dtype`).

## Verification

- `python3 -m py_compile test/ops/self_attention.py` passes (Ubuntu VM).
- Runtime `--device nvidia` test not run here: the VM has no GPU/torch build of llaisys. The change is a one-line device placement fix matching the issue's suggestion.
