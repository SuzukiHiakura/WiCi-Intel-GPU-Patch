# InferSSD 261211.614 Intel Arc Pro B70 patch p1

This source patch applies to [upstream InferSSD 261211.614](https://github.com/wici-ai/inferssd/releases/tag/261211.614), commit `875de804fb0ac92f9ea76cc09bc807a680f4e75c`. It carries forward the strict B70 Vulkan expert-streaming path. GPT-OSS expert matrix weights stream from SSD while its per-expert biases stay resident.

## Tested system

The tests ran on one computer on December 11, 2026. It ran Windows 10 Education 22H2 x64 (build 19045), Intel Core i7-8700K, MSI Z390-A PRO, 80 GiB DDR4 (2 × 32 GiB and 2 × 8 GiB configured at 2400 MT/s), and Intel Arc Pro B70 32 GB with driver `32.0.101.9175`. The model was on a T-FORCE TM8FGQ004T NVMe SSD. The engine used Vulkan.

## Verification

| Check | Result |
| --- | --- |
| Patch and build | Clean application to the exact upstream commit. Release x64 build with MSVC 14.44 and Vulkan SDK 1.4.363. |
| GPT-OSS 120B inference | One bounded prompt on `gpt-oss-120b-Derestricted.MXFP4_MOE.gguf` produced the expected final answer `64` and reached end of generation. |
| Model expert streaming | 20,783 logical direct SSD reads totaling 91,674,312,704 bytes. Host-to-device transferred 91,588,782,976 bytes and device-to-device transferred 103,333,183,488 bytes. Zero fallbacks. |
| Synthetic transport | All 23 B70 computations agreed with the scalar reference. The test made 21 direct SSD reads and recorded zero maximum absolute error and zero fallbacks. |
| Process controls | The model test used a 12 GiB job commit ceiling, 2 GiB GPU and 512 MiB host expert caches, a 24 GiB local and 1 GiB nonlocal process VRAM ceiling, and 1 GiB WDDM headroom. Peak sampled process-local VRAM was 6.21 GiB. |
| Cleanup | Both owned tests exited normally, released custody and their leases, and left zero owned processes. |

The model test took 224.10 seconds, including 134.36 seconds of prefill for 78 input tokens. It recorded 27 generated tokens including end of generation, with 85.52 seconds between the first generated token and end of generation. Timings describe this prompt and machine. The standard installer, reusable launcher, DeepSeek on this release, and other systems require their own qualification.

## Apply and roll back

Use a fresh checkout of the exact upstream revision. The SHA-256 of [`inferssd-261211.614-b70-p1.patch`](inferssd-261211.614-b70-p1.patch) is `8ec2e16dd280d987f6b6174661ae3b76f33f46a7c38e394b9cb749f9d30a8e22`.

```text
git switch --detach 875de804fb0ac92f9ea76cc09bc807a680f4e75c
git apply --check inferssd-261211.614-b70-p1.patch
git apply inferssd-261211.614-b70-p1.patch
```

Build the patched engine into a separate directory with Vulkan enabled and the Khronos SPIR-V headers pinned to `496543121ce6419f23d6fa5d7194ba66c36212d2`. Keep your prior executable, DLLs, and configuration together for rollback. The guarded launcher binds its certificates to exact binaries and requires fresh qualification before switching builds.
