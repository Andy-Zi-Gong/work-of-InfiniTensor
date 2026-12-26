## Problem
`GGufFileName::try_from` consumed a candidate encoding and version before it knew whether the size label matched. For instance, `test-cases-00002-of-00005.gguf` formatted back as `test-00002-of-00005.gguf`. This also allowed shards named `test-cases` and `test-weights` to appear to belong together.

## Change
Parse candidate suffixes on a separate slice. If there is no size label, retain the full stem after removing the shard and file type. Check round trips, mismatched shards, and the individual fields of a conventional versioned and quantized name.

## Verification
Two regression cases failed on the unpatched parser. On Linux, `cargo test --offline -p ggus` passed (63 unit tests and 1 doctest). The full workspace was not tested: the offline cache lacks an `xtask` dependency.
