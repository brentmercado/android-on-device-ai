---
title: Pixel Visual Core
type: entity
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2018-10-15-ai-benchmark-paper.md]
tags: [google, pixel, ai-chip, vpu, ipu, hdr-plus, intel, predecessor, historical, oct-2017]
aliases: [Visual Core, IPU]
---

# Pixel Visual Core

Google's first dedicated AI chip in a smartphone. **Introduced in Pixel 2 (XL) in late 2017.** Developed in collaboration with **Intel**. **Predecessor in Google's mobile AI silicon lineage** that later evolved into the Tensor G-series (Tensor G3 in Pixel 8, Tensor G4 in Pixel 9). Notably **NOT exposed to third-party developers** — Google chose not to release SDKs or NNAPI drivers, keeping the chip as a Google-internal accelerator primarily for HDR+ image processing.

## Position in Google's mobile AI silicon lineage

```
Pixel Visual Core (2017, Pixel 2)         ← this entity, Google's 1st mobile AI chip
       ↓ (~6 years of evolution)
Tensor G-series (2021+)                    ← Google's developer-accessible mobile AI chip family
       ↓
Tensor G3 (2024, Pixel 8 / Pixel 8 Pro)    ← runs Gemini Nano per AICore
Tensor G4 (2024-2025, Pixel 9 / Pixel 9 Pro)
Tensor G5 (forecast)
```

## Architecture

Per the [Ignatov et al. 2018 paper, Section 2.5](../sources/2018-10-15-ai-benchmark-paper.md):

- **1 Arm Cortex-A53 core** for handling communications with the main application processor
- **Integrated LPDDR4 RAM**
- **8 custom IPU (Image Processing Unit) cores**
- Each IPU contains:
  - 512 arithmetic logic units (ALUs)
  - 256 processing elements arranged as a **16×16 two-dimensional array**
  - Custom VLIW instruction set
- Native support for **8-bit and 16-bit integer** computations
- **Up to 3.2 TFLOPS** total

This is a meaningfully different architecture from typical mobile NPUs (which often use vector / matrix engines from licensed IP like Cambricon). Pixel Visual Core's IPU architecture was custom-developed.

## Developer access — none

Per the [2018 paper](../sources/2018-10-15-ai-benchmark-paper.md):

> "Although the Pixel Visual Core is generally compliant with TensorFlow (Lite), Google did not release the corresponding SDK and NNAPI drivers, thus it cannot be used by external developers for accelerating machine learning-based applications and its present use is mainly limited to Google's HDR+ image processing."

**No SDK released.** **No NNAPI drivers released.** Third-party Android apps could not leverage the Pixel Visual Core. This contrasts sharply with later Tensor G-series chips, which became developer-accessible via [AICore](./aicore.md) + [ML Kit GenAI APIs](./genai-apis.md) starting in the 2024 era.

## Primary use case (Google-internal)

- **HDR+ image processing** — Google's signature computational photography feature on Pixel devices.
- The chip was designed and used primarily to accelerate Google's own camera pipeline, not to provide a general-purpose AI accelerator for the Android ecosystem.

## Lineage to Tensor G-series

Pixel Visual Core (2017) was Google's first attempt at a dedicated mobile AI chip. The wiki's later sourcing of Tensor G-series chips:

- **Tensor G3** (in Pixel 8 / Pixel 8 Pro per [I/O 2024 transcript, May 2024](../sources/2024-05-io-google-ai-edge-session-transcript.md)) — Google's third-generation Tensor; runs Gemini Nano per AICore.
- **Tensor G4** (in Pixel 9 Pro per [AI-Benchmark.com (May 2026)](../sources/2026-05-03-ai-benchmark-com.md)) — current Pixel chip.
- **Tensor G5** (forecast) — referenced as Pixel 10 chip in passing across wiki sources.

The Tensor G-series philosophy reverses the Pixel Visual Core's developer-non-access stance: Tensor chips became the substrate for Google's developer-facing AICore + ML Kit GenAI APIs ecosystem. Pixel Visual Core (2017, Google-internal) and Tensor G-series (2021+, developer-accessible via AICore) bookend a shift in Google's mobile AI strategy.

## Architectural lineage

The Tensor G-series chips are designed by Google (with manufacturing at Samsung Foundry historically) and integrate Edge TPU technology — different lineage from the Pixel Visual Core's Intel-collaborative IPU design. **Whether any Pixel Visual Core IP carries forward into Tensor G-series is not directly sourced** in the wiki — likely they're separate engineering tracks under the broader "Google mobile AI silicon" umbrella.

## Open questions

- **Pixel Visual Core in Pixel 3 and later (2018+)?** The 2018 paper covers Pixel 2 / 2 XL specifically. Whether Pixel Visual Core continued in Pixel 3 / 4 / 5 generations or was dropped in favor of integrated Tensor capabilities is not directly sourced.
- **Why no developer SDK?** Google's decision to keep Pixel Visual Core Google-internal contrasts with the open-developer-access strategy of vendor SDKs (SNPE, HiAI, NeuroPilot) released in the same era. Strategic rationale not sourced.
- **Architectural carryover to Tensor G-series** — whether IPU designs influenced Tensor G architectures, or whether they're independent tracks.
- **Discontinuation date** — when did Pixel Visual Core stop being included in Pixel devices? Not sourced.

## Key facts

- **Released:** Pixel 2 / Pixel 2 XL, late 2017.
- **Designer / manufacturer:** Google, in collaboration with Intel.
- **Architecture:** 1 Arm Cortex-A53 + 8 custom IPU cores (512 ALUs / 256 PEs as 16×16 array each), custom VLIW.
- **Performance:** up to 3.2 TFLOPS.
- **Native precision:** 8-bit and 16-bit integer.
- **Developer access:** none (no SDK, no NNAPI driver). Google-internal only.
- **Primary use:** HDR+ camera image processing.
- **Lineage:** predecessor to the Tensor G-series (G3, G4, G5+) which IS developer-accessible via AICore.

## See also
- [Gemini Nano](./gemini-nano.md) — Google's flagship on-device LLM, runs on Tensor G-series successors via AICore.
- [AICore](./aicore.md) — Android-phone Nano substrate (Tensor G-series + others); developer-accessible Google AI runtime that contrasts with Pixel Visual Core's Google-internal-only stance.
- [NNAPI](./nnapi.md) — the Android NN API contemporary to Pixel Visual Core; notably NOT supported by Pixel Visual Core (Google chose not to release NNAPI drivers).

## Sources
- [Ignatov et al., "AI Benchmark: Running Deep Neural Networks on Android Smartphones" (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — Section 2.5; full architecture detail; Google's developer-non-access stance documented.
