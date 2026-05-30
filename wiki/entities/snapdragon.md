---
title: Snapdragon
type: entity
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2018-10-15-ai-benchmark-paper.md, sources/2025-11-17-gherasim-android-hw-optimization-paper.md, sources/2024-03-18-yin-llmaas-paper.md, sources/2026-02-09-xiao-mobile-llm-perf-paper.md, sources/2026-05-03-ai-benchmark-com.md, sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2026-04-21-litert-overview.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2026-05-02-github-litert-repo.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md]
tags: [qualcomm, snapdragon, chip, soc, hexagon, npu, adreno, gpu, kryo, cpu, qnn, snpe, snapdragon-8-gen-2, snapdragon-8-gen-3, snapdragon-8-elite, snapdragon-8-elite-gen-5]
---

# Snapdragon

Qualcomm's mobile SoC family. **Wiki's most-extensively-sourced non-Google chip family** — Snapdragon SoCs appear across academic papers (Ignatov 2018, Yin 2024, Gherasim 2025, Xiao 2026), industry-standard benchmarks (MLPerf, AI-Benchmark), and Google product sources (AICore vendor list, LiteRT NPU integration). Snapdragon's AI subsystem is **Hexagon NPU** (called "Hexagon Processor" or "Hexagon DSP" in older sources), with **Adreno GPU** and **Kryo CPU** rounding out the SoC.

## Generations sourced in wiki

| Generation | Year | CPU prime | GPU | Wiki sourcing notes |
|---|---|---|---|---|
| **Snapdragon 820** | 2016 | — | Adreno 530 | Per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md) — historical context. |
| **Snapdragon 835** | 2017 | — | Adreno 540 | Per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md). |
| **Snapdragon 845** | 2018 | — | Adreno 630 | Per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md). |
| **Snapdragon 870** | 2021 | Cortex-A77 (3.2GHz) | Adreno 650 | Per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Huawei Matepad 11 Pro (despite Snapdragon SoC, runs Harmony OS). Llama2-7B 4-bit decode 2.5 tok/s. |
| **Snapdragon 8+ Gen 1** | 2022 | Cortex-X2 (3.2GHz) | Adreno 730 (3086 GFLOPS FP16) | Per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Xiaomi Pad 6 Pro. Llama2-7B 4-bit decode 3.4 tok/s. |
| **Snapdragon 8 Gen 2** | 2023 | Cortex-X3 (3.36GHz) | Adreno 740 (12 SP @ 719 MHz) | Per [Gherasim 2025](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md) — Samsung Galaxy Tab S9. SoC SM8550-AC. Hexagon NPU with **Micro Tile Inferencing**. ResNet50 INT8 ~120× speed-up vs CPU baseline. **Dynamic Quantization fails on Hexagon NPU** (no native runtime data type conversion). |
| **Snapdragon 8 Gen 3** | 2023 | Cortex-X4 (3.3GHz) | Adreno 750 (4314 GFLOPS FP16, 63 GB/s actual / 77 theo max) | Per [Yin 2024](../sources/2024-03-18-yin-llmaas-paper.md) — Xiaomi MI14, Hexagon 8 Gen 3 NPU. **Vendor LLM throughput claim: 20 tok/s** per Qualcomm product brief. Per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Xiaomi 14 Pro, Llama2-7B 4-bit decode 7.5 tok/s (independently confirms Yin 2024 ballpark). With smmla / sdot Armv8.7 instructions: **6.8× prefill speedup on Llama2-7B Q4_0**. |
| **Snapdragon 8 Elite** | 2024 | — | — | Per [AI-Benchmark.com (May 2026)](../sources/2026-05-03-ai-benchmark-com.md) — first sourced. Specific OEM devices not yet enumerated in wiki. |
| **Snapdragon 8 Elite Gen 5** | 2025 | — | — | Per [AI-Benchmark.com (May 2026)](../sources/2026-05-03-ai-benchmark-com.md) — Honor Magic8 Pro device. AI-Benchmark vision composite score: **24,555** (highest among non-Apple in May 2026 leaderboard). |

## CPU subsystem (Kryo)

Snapdragon's CPU is **Kryo** — Qualcomm's branded ARM Cortex implementation. Per [Gherasim 2025](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md), SD8G2 Kryo is asymmetric big.LITTLE: 3× Cortex-A510 + 2× Cortex-A710 + 2× Cortex-A715 + 1× Cortex-X3.

Per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md), SD8G3 Kryo: Cortex-X4 prime + 5× Cortex-A720 perf + 2× Cortex-A520 eff. **Six "big" cores total** — relatively wide compared to typical 4-big designs.

**Armv8 → Armv9 ISA transition** matters for LLM inference per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md):
- Armv8-A CPUs (Cortex-A76/A77 era, e.g., SD870, Kirin 9000E) → 2-4 tok/s decode for Llama2-7B
- **Armv9-A CPUs (Cortex-X4 in SD8G3 / Dimensity 9300) with smmla / sdot specialized instructions deliver substantial gains, comparable to Apple M1** — closes the gap

## GPU subsystem (Adreno)

Snapdragon's GPU is **Adreno** (originally from ATI/AMD lineage; acquired by Qualcomm 2009). Wiki-sourced Adreno SKUs span **Adreno 530 / 540 / 630 / 650 / 730 / 740 / 750**.

**Adreno performs better on LLM inference than Mali at equivalent theoretical compute** — per [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md): Adreno 750 achieves ~20% ALU utilization on LLM prefill via generic MLC LLM OpenCL kernels, vs Mali-G720 Immortalis MP12 (1.5× theoretical FP16) achieving only ~3% ALU utilization. Software-hardware alignment favors Adreno for LLM workloads.

**Qualcomm-optimized MLC LLM fork** (per Qualcomm Feb 2025 blog, sourced via [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md)): by reorganizing input matrix into 32×16 tiles with contiguous addresses, **prefill speed 6× faster** than generic MLC LLM on Adreno.

## NPU subsystem (Hexagon)

Snapdragon's NPU is **Hexagon** (originally a DSP, evolved into AI accelerator). Wiki-sourced Hexagon variants:
- **Hexagon DSP** family (older Snapdragons)
- **Hexagon Processor / Hexagon NPU** (modern Snapdragons; per Gherasim 2025 SD8G2)
- **Hexagon 8 Gen 3 NPU** (per Yin 2024 SD8G3) — Qualcomm vendor claim: **20 tok/s LLM execution**

**Micro Tile Inferencing** is Hexagon's technique per [Gherasim 2025](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md): partitions AI model layers, dispatches tensor / scalar / vector operations to dedicated execution units with shared internal memory.

**Limitation: Dynamic Quantization fails on Hexagon NPU** per Gherasim 2025 — no native support for runtime data type conversion. Costly NPU↔CPU casting overhead negates speed gains. NPU is "optimized for acceleration using data pre-calculated ahead of time, not for operations computed at runtime." Concrete on-device-NPU technical limitation.

## Vendor SDK lineage

| SDK | Release | Notes |
|---|---|---|
| **SNPE** (Snapdragon Neural Processing Engine) | May 2016 | Per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md). Qualcomm's pre-QNN AI SDK. Supported 17 Snapdragon SoCs at the time. |
| **QNN** (Qualcomm Neural Network) | (current) | Successor to SNPE. Powers the **Qualcomm QNN TFLite delegate**. |
| **Qualcomm QNN TFLite delegate** | **May 2024 (Google I/O 2024)** | Per [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md): co-announced at I/O 2024 with PyTorch beta. **5-year backward Snapdragon silicon compatibility at launch.** "Supports most models in our PyTorch test set and most TensorFlow and Jax models as well." |
| **Qualcomm AI Hub** | May 2024 | Per [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md): "cloud service that lets you upload a model and then test it against a wide pool of Android devices." |

## Integration with Google's Android AI stack

**Two paths Snapdragon SoCs serve:**

### AICore + Gemini Nano (productized GenAI)

Per [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md): "GenAI APIs are available on Android devices using optimized **MediaTek Dimensity, Qualcomm Snapdragon, and Google Tensor** platforms through AICore." Multi-vendor support since at least May 2025. Reaffirmed in [Apr 2 2026 Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md).

Snapdragon Hexagon NPU is presumably the AI accelerator AICore uses on Snapdragon-based Android phones (Samsung Galaxy S25/S26 in US/most regions, OnePlus, Xiaomi, etc.). Specific integration mechanism (does AICore call QNN directly?) not directly sourced.

### LiteRT (developer-shipped custom models)

Per [Apr 2026 LiteRT overview](../sources/2026-04-21-litert-overview.md) + [Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md): **Qualcomm NPU integration production-graduated 2026-01-28** alongside MediaTek. Dedicated docs at `/edge/litert/next/qualcomm`. Performance claims:
- NPU vs CPU: up to 100× faster
- NPU vs GPU: up to 10× faster

Production-ready; explicit LiteRT delegate path for Snapdragon Hexagon NPU.

Per [LiteRT main GitHub repo](../sources/2026-05-02-github-litert-repo.md): Snapdragon (via QNN) is one of the two shipped NPU delegates (alongside MediaTek).

## Production scale

Snapdragon is the dominant Android SoC — historically ~55% of the Android SoC market per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md) (2018 share: Qualcomm ~55%, MediaTek ~20%, HiSilicon ~10%, Samsung ~10%).

Among the ~140M+ AICore Nano deployments cumulative across Nano 1/2/3 generations (per [Apr 2 McCullough source](./aicore-developer-preview.md)), Snapdragon presumably accounts for the largest non-Pixel share — Samsung Galaxy S25/S26 (US/most regions on Snapdragon), OnePlus, Xiaomi, etc.

## Key facts

- **Vendor:** Qualcomm
- **CPU:** Kryo (ARM Cortex-based)
- **GPU:** Adreno
- **NPU:** Hexagon (originally DSP, evolved into NPU)
- **Modern AI SDK:** QNN (successor to SNPE 2016)
- **LiteRT integration:** production-graduated Jan 28, 2026
- **AICore vendor list:** Snapdragon is one of three (Google + MediaTek + Qualcomm) since at least May 2025
- **AI Hub:** Qualcomm AI Hub cloud testing service (May 2024)

## Open questions

- **Specific Snapdragon SKUs running AICore on which OEM devices** — wiki has the 13-OEM list (Samsung, OnePlus, Xiaomi, etc.) but not the SKU mapping. Samsung S25 region split (Snapdragon US / Exynos some regions) is partially known but not sourced explicitly.
- **AICore-to-QNN integration mechanism** — does AICore call QNN directly, or use NNAPI / LiteRT delegates as intermediary? Not sourced.
- **Snapdragon NPU LLM throughput beyond Qualcomm's 20 tok/s vendor claim** — Yin 2024 cites Qualcomm's vendor claim for SD8G3 NPU, but [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) explicitly notes vendor NPU SDKs are closed-source and "have yet to be validated through real-world applications." NPU LLM benchmarks remain a wiki gap.
- **Snapdragon 8 Elite + 8 Elite Gen 5 detailed CPU/GPU specs** — sourced via AI-Benchmark only as composite scores; CPU prime / GPU SKU breakdown not sourced.
- **Snapdragon X-series** (PC SoCs) — Copilot+ PC mentioned in [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) opener; Snapdragon X-series is likely the PC SoC line, but not sourced in wiki.
- **Tensor G-series TPU vs Hexagon NPU LLM head-to-head** — [Xiao 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) benchmarks SD8G3 + Apple M1 + Dimensity 9300 + Kirin variants on llama.cpp / MLC LLM but NOT Tensor (no Tensor device in test set). Cross-vendor LLM benchmark covering Tensor remains a gap.

## See also

- [Tensor G-series](./tensor-g-series.md) — Google's competing first-party Pixel SoC family.
- [LiteRT](./litert.md) — has production-graduated Qualcomm Hexagon NPU delegate; Adreno GPU delegate.
- [AICore](./aicore.md) — productized GenAI substrate using Snapdragon Hexagon NPU on non-Pixel Android.
- [Gemini Nano](./gemini-nano.md) — runs on Snapdragon SoCs via AICore.
- [Gemma](./gemma.md) — Apr 2 2026 announcement names Qualcomm Technologies as a Gemma 4 hardware partner.

## Sources

- [Ignatov et al., "AI Benchmark" academic paper (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — wiki's earliest sourced document; SNPE 2016 release; Snapdragon 820/835/845 historical context; 2018 SoC market shares; William Chou (Qualcomm) co-author.
- [Gherasim & García Sánchez, "Hardware optimization on Android" (arXiv 2511.13453v1, Nov 2025)](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md) — Snapdragon 8 Gen 2 (SM8550-AC) detailed CPU + Adreno 740 + Hexagon NPU; Micro Tile Inferencing technique; Hexagon NPU + Dynamic Quantization incompatibility.
- [Yin et al., "LLM as a System Service on Mobile Devices" (arXiv 2403.11805v1, March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — Snapdragon 8 Gen 3 / Hexagon 8 Gen 3 NPU; Qualcomm vendor claim 20 tok/s LLM throughput; Xiaomi MI14 device.
- [Xiao et al., "Understanding Large Language Models in Your Pockets" (arXiv 2410.03613v5, Feb 2026)](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — most extensive Snapdragon LLM benchmarking: SD870 + SD8+G1 + SD8G3 with detailed CPU configs; smmla/sdot ARM ISA acceleration; Adreno 750 / 730 / 650 detailed LLM throughput; Qualcomm-optimized MLC LLM fork (6× speedup).
- [AI-Benchmark.com (ETH Zurich, May 2026)](../sources/2026-05-03-ai-benchmark-com.md) — Snapdragon 8 Elite + Snapdragon 8 Elite Gen 5 first sourced; cross-vendor mobile-AI rankings.
- [Google I/O 2024 transcript (May 2024)](../sources/2024-05-io-google-ai-edge-session-transcript.md) — Qualcomm QNN TFLite delegate launch event; 5-year backward Snapdragon silicon compatibility; Qualcomm AI Hub cloud testing service.
- [LiteRT overview (Apr 2026)](../sources/2026-04-21-litert-overview.md) — Snapdragon (Qualcomm) NPU integration in LiteRT delegate matrix.
- [LiteRT: The Universal Framework (Jan 2026)](../sources/2026-01-28-litert-universal-framework-blog.md) — Qualcomm NPU integration production-graduated Jan 28, 2026.
- [LiteRT main GitHub repo (May 2026)](../sources/2026-05-02-github-litert-repo.md) — Snapdragon QNN as one of two shipped NPU delegates.
- [On-device GenAI APIs (May 2025)](../sources/2025-05-20-on-device-genai-apis-blog.md) — Snapdragon as AICore vendor (Google + MediaTek + Qualcomm).
- [Announcing Gemma 4 in the AICore Developer Preview (Apr 2026)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — reaffirms Snapdragon AICore vendor support.
