---
title: Tensor G-series
type: entity
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-05-03-ai-benchmark-com.md, sources/2026-04-11-android-authority-nano-4-benchmarks.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-02-google-blog-gemma-4.md, sources/2018-10-15-ai-benchmark-paper.md]
tags: [google, pixel, chip, soc, tensor, tensor-g3, tensor-g4, tensor-g5, tpu, npu]
---

# Tensor G-series

Google's Pixel-exclusive system-on-chip (SoC) family with **integrated TPU** for on-device AI acceleration. Successor strategy to the [Pixel Visual Core](./pixel-visual-core.md) (2017): where Pixel Visual Core was Google-internal-only (HDR+ image processing, no developer access), Tensor G-series **exposes its AI accelerator to developers** through [AICore](./aicore.md) + [Gemini Nano](./gemini-nano.md). The TPU is the AI accelerator in Tensor G-series specifically (vs the generic NPU framing for Snapdragon Hexagon / Dimensity APU / Exynos NPU).

## Lineage and generations

| Generation | Pixel device | Year | Wiki sourcing notes |
|---|---|---|---|
| **(predecessor) Pixel Visual Core** | Pixel 2 / 2 XL | late 2017 | Google's first dedicated mobile AI chip; Google-internal HDR+ only; NOT developer-exposed. See [Pixel Visual Core entity](./pixel-visual-core.md). Per [Ignatov 2018](../sources/2018-10-15-ai-benchmark-paper.md). |
| **Tensor (G1)** | Pixel 6 / 6 Pro | 2021 | Not directly sourced in wiki; predates wiki's source coverage |
| **Tensor G2** | Pixel 7 / 7 Pro | 2022 | Not directly sourced in wiki |
| **Tensor G3** | **Pixel 8 / Pixel 8 Pro** | 2023 | Per [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Sachin: *"our third generation Google Tensor G3 chip on the Pixel 8 and Pixel 8 Pro, which is powerful enough to run Gemini Nano fully on the device."* First sourced Tensor SKU in wiki. |
| **Tensor G4** | Pixel 9 / Pixel 9 Pro | 2024 | First sourced via [AI-Benchmark.com (May 2026)](../sources/2026-05-03-ai-benchmark-com.md) as the chip in Pixel 9 Pro. AI-Benchmark cross-vendor scores: Pixel 9 Pro / Tensor G4 = 1,172 vs Snapdragon 8 Elite Gen 5 = 24,555 on vision workloads (~20× lower; methodology caveat — may reflect non-AICore-optimized paths). Per [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md): Pixel 9 Pro Nano throughput **510 tok/s prefill, 11 tok/s decode**. |
| **Tensor G5** | Pixel 10 series | 2025 | First sourced specifically via [Apr 11 2026 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) as the chip with the **TPU** that runs Gemini Nano 4 Fast/Full. Per [Aug 2025 nano-v3 launch blog](../sources/2025-08-22-latest-gemini-nano-blog.md): Pixel 10 Pro nano-v3 **940 tok/s prefill** (vs nano-v2's 510 tok/s ≈ 84% gain). Nano 3 decode: 9.6 tok/s; Nano 4 Fast: 19.14 tok/s; Nano 4 Full: 5.3 tok/s on Pixel 10 Pro XL Tensor G5 TPU per Android Authority. |
| **Tensor G6** (forecast) | Pixel 11 series (forecast late 2026) | 2026 forecast | Not directly sourced. Per [Apr 2 2026 McCullough source](../sources/2026-04-02-android-developers-gemma-4-agentic.md): Nano 4 GA destination is "new flagship Android devices later this year" — implies Pixel 11 era flagships, presumably with Tensor G6. |

## "TPU" naming

Per [Apr 11 2026 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md): the AI accelerator in Tensor G-series is specifically called a **TPU** (Tensor Processing Unit), not a generic NPU. **Wiki's first sourcing of TPU as Tensor's accelerator type** — prior wiki framing used generic NPU/Tensor terminology.

The TPU naming connects Tensor mobile AI accelerators to Google's broader datacenter TPU lineage (Trillium TPU + Ironwood TPU first sourced via [Apr 2 2026 Google Blog Gemma 4](../sources/2026-04-02-google-blog-gemma-4.md)). Mobile TPU + datacenter TPU share branding; whether they share architecture is not directly sourced.

The Apr 2 2026 Gemma 4 announcement's "**up to 60% less battery**" claim is per Apr 11 Android Authority refinement specifically **"when running on the TPU"** — TPU-specific battery efficiency, not generic across CPU / GPU paths.

## Performance numbers (sourced Pixel-side)

| Device | Chip | Workload | Number | Source |
|---|---|---|---|---|
| Pixel 9 Pro | Tensor G4 | Nano (nano-v2) prefill | **510 tok/s** | [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md) |
| Pixel 9 Pro | Tensor G4 | Nano (nano-v2) decode | **11 tok/s** | [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md) |
| Pixel 9 Pro | Tensor G4 | AI-Benchmark vision composite | 1,172 | [AI-Benchmark.com](../sources/2026-05-03-ai-benchmark-com.md) (methodology caveat) |
| Pixel 10 Pro | Tensor G5 | Nano (nano-v2) prefill (benchmark) | 610 tok/s | [Aug 2025 nano-v3 blog](../sources/2025-08-22-latest-gemini-nano-blog.md) |
| Pixel 10 Pro | Tensor G5 | Nano (nano-v3) prefill | **940 tok/s** | [Aug 2025 nano-v3 blog](../sources/2025-08-22-latest-gemini-nano-blog.md) |
| Pixel 10 Pro | Tensor G5 | Nano (nano-v3) image encoding | 0.6 sec | [Aug 2025 nano-v3 blog](../sources/2025-08-22-latest-gemini-nano-blog.md) |
| Pixel 10 Pro XL | Tensor G5 (TPU) | Nano 3 decode avg | 9.6 tok/s | [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) |
| Pixel 10 Pro XL | Tensor G5 (TPU) | Nano 4 Fast decode avg | 19.14 tok/s | [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) |
| Pixel 10 Pro XL | Tensor G5 (TPU) | Nano 4 Full decode avg | 5.3 tok/s | [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) |

**Cross-generation Nano throughput trend:** Pixel 9 Pro (Tensor G4) nano-v2 = 11 tok/s decode → Pixel 10 Pro (Tensor G5) nano-v3 = 940 tok/s prefill (no decode published in Aug 2025) → Pixel 10 Pro XL (Tensor G5) Nano 3 = 9.6 tok/s decode → Pixel 10 Pro XL (Tensor G5) Nano 4 Fast = 19.14 tok/s decode (~2× Nano 3).

## Chip-vendor pattern

Per multiple sources ([May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md), [Apr 2 2026 Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)), AICore + Nano supports three accelerator vendors:

- **Google** (Tensor G-series TPU)
- **Qualcomm** (Snapdragon Hexagon NPU)
- **MediaTek** (Dimensity APU)
- (**Samsung Exynos NPU** — explicitly NOT in the AICore-supported vendor list per [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md))

Tensor G-series is the Google-Pixel-only first-party path; the other vendors serve non-Pixel OEMs in the 13-OEM AICore device list.

## Production ecosystem context

Pixel installed base is historically ~50-70M, while [AICore now serves 140+ million Nano devices cumulatively](./aicore.md#deployment-scale-first-sourcing) (per [Apr 2 McCullough source](../sources/2026-04-02-android-developers-gemma-4-agentic.md)). Implies ~70-90M+ AICore deployments are non-Pixel — running on Snapdragon / Dimensity rather than Tensor G-series. Tensor G-series is the **first-party reference platform** for Nano, but quantitatively the minority of the AICore installed base.

## Key facts

- **Vendor:** Google
- **Devices:** Pixel-only (Pixel 6 series and later)
- **AI accelerator name:** **TPU** (Tensor Processing Unit), per Apr 11 Android Authority
- **Predecessor strategy:** Pixel Visual Core (2017) — Google-internal only, not developer-exposed
- **Current strategy:** Developer-exposed via AICore + Gemini Nano via the GenAI APIs
- **Generations sourced in wiki:** G3 (Pixel 8), G4 (Pixel 9), G5 (Pixel 10)
- **Forecast:** G6 (Pixel 11, late 2026) implied by Nano 4 GA timeline
- **Datacenter sibling:** Trillium TPU + Ironwood TPU (Google datacenter TPUs, first sourced via Apr 2 2026 Google Blog Gemma 4)

## Open questions

- **Tensor G1 / G2** — wiki has no direct sourcing for these earlier generations (Pixel 6 / 7 era).
- **Tensor G6** — not directly sourced; inferred from Nano 4 GA forecast.
- **Mobile TPU vs datacenter TPU architecture relationship** — both branded TPU but architectural relationship not sourced.
- **Tensor G-series operator support breadth** — AICore-managed; vendor SDK details (analogous to Qualcomm QNN / MediaTek NeuroPilot for those vendors) not sourced. Apr 2026 LiteRT overview mentions a separate "Tensor ML SDK" with experimental access for non-AICore Tensor use, but it's NOT mainline LiteRT delegate integration.
- **TPU quantization formats supported** — INT8 / INT4 / FP16 / etc. not directly sourced for Tensor G-series.
- **AI-Benchmark vision-workload methodology disadvantage** — Tensor G4's ~20× lower AI-Benchmark score vs Snapdragon 8 Elite Gen 5 is methodology-dependent. AI-Benchmark may not exercise AICore-optimized paths or Google's TFLite GPU/NPU delegates. Wiki records the score factually but does NOT assert "Tensor G4 is 20× slower."
- **Nano version × Tensor SKU compatibility matrix** — which Tensor generations can run which Nano versions? Anchors so far: Pixel 8/8 Pro (Tensor G3) ran Nano in Aug-Sep 2024 (Recorder, TalkBack); Pixel 9 (Tensor G4) was the Oct 2024 broad-developer launch device; Pixel 10 (Tensor G5) ships nano-v3 → Nano 4. Older Pixels presumably can't run newer Nano.

## See also

- [Pixel Visual Core](./pixel-visual-core.md) — predecessor (2017); Google-internal HDR+ only.
- [Gemini Nano](./gemini-nano.md) — the on-device LLM Tensor G-series TPU runs.
- [AICore](./aicore.md) — the Android system service that hosts Nano on Tensor G-series (and on Snapdragon / Dimensity for non-Pixel devices).
- [LiteRT](./litert.md) — has a separate Tensor ML SDK path with experimental access (not mainline LiteRT delegate integration) for Tensor.
- [Gemma](./gemma.md) — open-weights upstream of Nano; Gemma 4 → Nano 4 productization runs on Tensor G5 TPU.

## Sources

- [Google I/O 2024 session TRANSCRIPT (May 2024)](../sources/2024-05-io-google-ai-edge-session-transcript.md) — first sourced Tensor G3 chip name; Pixel 8 + Pixel 8 Pro running Nano via Tensor G3.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — Pixel 10 + nano-v3 launch; throughput numbers including Tensor G5 940 tok/s prefill on nano-v3.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — Pixel 9 Pro / Tensor G4 Nano numbers (510 prefill, 11 decode).
- [AI-Benchmark.com (ETH Zurich, fetched 2026-05-03)](../sources/2026-05-03-ai-benchmark-com.md) — Tensor G4 first sourced specifically; AI-Benchmark cross-vendor scores (with methodology caveat for the ~20× gap vs Snapdragon).
- [Android Authority — Gemini Nano 4 benchmarks (April 11, 2026)](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) — **Tensor G5 TPU first sourced specifically** (vs prior generic NPU/Tensor framing); Pixel 10 Pro XL with Tensor G5 TPU running Nano 3/4 Fast/Full benchmarks; "60% less battery" claim refined as TPU-specific.
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — Google + MediaTek + Qualcomm vendor list framing.
- [Google Blog — "Gemma 4" announcement (April 2, 2026)](../sources/2026-04-02-google-blog-gemma-4.md) — datacenter TPU siblings (Trillium + Ironwood) first sourced; Google Pixel team named as collaboration partner.
- [Ignatov et al., "AI Benchmark" paper (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — predecessor context (Pixel Visual Core 2017 in Pixel 2; Google's pre-Tensor-G era).
