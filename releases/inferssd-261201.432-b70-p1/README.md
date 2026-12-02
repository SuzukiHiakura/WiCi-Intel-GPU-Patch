# InferSSD 261201.432 Intel Arc Pro B70 patch p1

This source patch applies to [upstream InferSSD 261201.432](https://github.com/wici-ai/inferssd/releases/tag/261201.432), commit `c4dcdb24f7bd930cee605977f360632d98f5b11b`. The tested engine source revision is `b1fec7e7bb4926b3ebc7f9c03b2faf08a64a82f9`.

The port adapts routed expert copies to the new scheduler, keeps the stock dense-streaming path, and retains the B70 device-local allocation and no-fallback checks. It configures the host memory ledger separately from the upstream CPU expert executor when strict B70 streaming owns the cache. It also carries the DeepSeek graph changes onto the revised upstream Engram inputs.

## Tested system

All results were measured on one system on December 2, 2026. It ran Windows 10 Education 22H2 x64 (build 19045), Intel Core i7-8700K, MSI Z390-A PRO, 64 GiB DDR4 (2 × 32 GiB at 3200 MT/s) and Intel Arc Pro B70 32 GB with driver `32.0.101.8976`. The selected engine backend was Vulkan. Other operating systems, devices, drivers, and application launchers require separate verification.

## Verification

| Check | Result |
| --- | --- |
| Patch application | Clean against the exact upstream commit |
| Build | Release x64, MSVC 14.44, C++17, Vulkan SDK 1.4.363.0 and matching SPIR-V headers |
| Synthetic SSD transport | 23/23 B70 computations, zero maximum absolute error, 21 direct source reads, cache hits and evictions exercised, zero fallback |
| DeepSeek inference | DeepSeek V4.1 Flash 1017 mixed Q8_0/MXFP4 GGUF, 19 input tokens and four text tokens, returned `x * 2` |
| Model expert streaming | 16,560 logical source reads totaling 103,847,361,088 bytes, zero fallback |
| Process controls | 12 GiB job commit ceiling for model inference, 64 MiB GPU and 8 MiB host expert cache budgets, 24 GiB local and 1 GiB nonlocal process VRAM ceilings, 1 GiB WDDM headroom |
| Cleanup | Both accepted runs exited cleanly, released the owner lease and left zero owned processes |

The DeepSeek run took 162.91 seconds, including 130.23 seconds of prefill. Across the four text tokens, decode was about 0.161 tokens/s. These metrics describe the exact bounded run. The read total measures application-level logical source bytes. There were zero model-run GPU expert cache hits at the tested 64 MiB budget. The guarded native harness was used for both tests. The standard installer, reusable launcher, larger caches and other models were outside this qualification.

## Apply and roll back

Use a fresh checkout of the exact upstream revision. The SHA-256 of [`inferssd-261201.432-b70-p1.patch`](inferssd-261201.432-b70-p1.patch) is `0237238aa67df4bfb9ad6a72b913d1f98e5d838cb49a0a6e636947cb796927c8`.

```text
git switch --detach c4dcdb24f7bd930cee605977f360632d98f5b11b
git apply --check inferssd-261201.432-b70-p1.patch
git apply inferssd-261201.432-b70-p1.patch
```

Build the patched engine into a separate output directory with Vulkan enabled. The build requires the Khronos SPIR-V headers for Vulkan SDK 1.4.363.0, pinned at `496543121ce6419f23d6fa5d7194ba66c36212d2` for the test. Preserve your prior executable, DLLs, and configuration as a matched set. To roll back, point your launcher back to that set. Existing runtime certificates are bound to the exact build and need fresh qualification for the patched files.
