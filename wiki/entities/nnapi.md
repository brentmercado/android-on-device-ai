---
title: NNAPI (Android Neural Networks API)
type: entity
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2018-10-15-ai-benchmark-paper.md]
tags: [google, android, nnapi, runtime, system-api, deprecated, historical, c-api, android-8-1]
aliases: [Android Neural Networks API, NN API]
---

# NNAPI (Android Neural Networks API)

Android's system-level C API for running neural networks on mobile hardware accelerators. **Introduced in Android 8.1 (API level 27+) in late 2017.** Designed as the unified API to abstract hardware-acceleration access across vendor-specific SoCs (Qualcomm DSP, Huawei NPU, MediaTek APU, etc.). **Functionally superseded by 2024** by [LiteRT](./litert.md) delegates + [AICore](./aicore.md) for Google's GenAI APIs.

> **Wiki framing note (May 2026):** This page documents NNAPI's historical role and current status. The wiki has tracked an "NNAPI absence pattern" across modern (2024+) Google sources — NNAPI is mentioned essentially nowhere in 35 modern wiki sources. Refined understanding: NNAPI was a major Android runtime API in the 2018-2024 era, but functional supersession by LiteRT delegates + AICore made it implicitly deprecated by Google's framing. No formal NNAPI deprecation announcement is sourced in the wiki, but the absence across modern Google docs is unambiguous.

## What it is

Per the [Ignatov et al. 2018 paper, Section 2.7](../sources/2018-10-15-ai-benchmark-paper.md):

> "Android Neural Networks API (NNAPI), designed to run deep learning models on mobile devices. This API is basically an intermediate layer between the higher-level machine learning framework and the device's hardware acceleration resources, and is responsible for their communication and for scheduling the execution of tasks on the most suitable hardware."

C API consumed by higher-level ML frameworks (TensorFlow Lite, etc.), not directly by Android apps. Apps reach NNAPI through the framework layer.

## System architecture

```
App
  ↓
ML framework (TF Lite, Caffe2, etc.)
  ↓
Android NN API (C API)
  ↓
Android NN Runtime
  ↓
Android NN HAL
  ↓
Vendor NN drivers
  ↓
Hardware (DSP / GPU / Specialized Processor / CPU fallback)
```

## Availability and platform requirements

- **Android 8.1+ (API level 27+).** Available on all devices running this OS or higher.
- **Vendor driver requirement:** NNAPI requires specialized vendor-supplied drivers to use anything beyond CPU. Without vendor drivers, NNAPI's runtime falls back to optimized CPU code.

## Historical NNAPI driver release timeline (per the [2018 paper](../sources/2018-10-15-ai-benchmark-paper.md))

| Vendor | First NNAPI driver | First commercial device | Notes |
|---|---|---|---|
| Qualcomm | Android O-MR1 | OnePlus 6, Xiaomi Mi8 | Initially quantized-only via Hexagon DSP; float via Adreno GPU added in Android P |
| Huawei | Android 8.1 (EMUI 8.1) | Kirin 970/980 phones | 16-bit float only at first; quantized planned later |
| MediaTek | for Helio P60 | Vivo V11 | Standalone version supporting float + quantized |
| Samsung | (Android 8.1+) | Note 9, Tab S4 | Used Google's default NNAPI drivers — CPU only |
| Google (Pixel Visual Core) | (none) | Pixel 2 | NOT exposed via NNAPI; Google didn't release SDK |

## Documented Android 8.1 NNAPI bug

Per the [2018 paper, Section 5.2](../sources/2018-10-15-ai-benchmark-paper.md):

> "due to a bug in Android 8.1 with default NNAPI drivers, the performance of (convolutional) operations is twice as slow as when these drivers are disabled."

The default NNAPI implementation in Android 8.1 had a 2× convolution slowdown bug. Custom NNAPI implementations (Huawei's for Kirin 970, etc.) used different code paths and avoided the bug. Affected the wiki's understanding of when NNAPI was truly performant on stock Android.

## Functional supersession (2024+)

Across the wiki's 35 post-2024 sources, NNAPI is essentially unmentioned. Pattern observations:

- The [Sep 2024 LiteRT rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) doesn't mention NNAPI.
- The [May 2024 I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md) doesn't mention NNAPI despite covering hardware acceleration extensively.
- The [Apr 2026 LiteRT overview](../sources/2026-04-21-litert-overview.md) describes the LiteRT delegate framework with no NNAPI reference.
- The [May 2025 ML Kit GenAI APIs launch](../sources/2025-05-20-on-device-genai-apis-blog.md) cites AICore (not NNAPI) as the runtime.

**Functional supersession story:** NNAPI's "single API to access all vendor accelerators" goal was inherited by:
- **LiteRT delegate framework** for classical ML models — handles cross-vendor NPU access (Qualcomm, MediaTek per [Apr 2026 LiteRT overview](../sources/2026-04-21-litert-overview.md)).
- **AICore + ML Kit GenAI APIs** for Google's Gemini Nano on Android phones — provides the unified developer API on top of Nano running on Google/MediaTek/Qualcomm accelerators.
- **Vendor SDKs** (Qualcomm QNN delegate, MediaTek NeuroPilot) continue to exist for their respective ecosystems.

No formal NNAPI deprecation announcement is sourced in the wiki — Google appears to have implicitly deprecated NNAPI by ceasing to mention it in modern documentation while building successor systems.

## Position in the stack (historical, ~2018-2024)

```
App
  ↓
TF Mobile / TF Lite / Caffe2 / etc.
  ↓
NNAPI (this entity, 2018-2024 active period)
  ↓
Vendor drivers (Qualcomm Hexagon DSP, Huawei NPU, MediaTek APU, etc.)
```

## Position in the stack (current, 2024+)

```
App
  ↓
ML Kit GenAI APIs                      LiteRT (CompiledModel API)
  ↓                                       ↓
AICore (Android-phone Nano substrate)  LiteRT delegates (cross-vendor NPU access)
  ↓                                       ↓
Hardware                               Hardware
```

NNAPI sits in neither modern path explicitly per current wiki sourcing.

## Open questions

- **Formal deprecation status?** No NNAPI deprecation announcement sourced. Wiki has only the implicit absence pattern.
- **Backward compatibility for legacy apps using NNAPI** — apps from the 2018-2022 era that target NNAPI directly: do they still work on Android 14/15? Not sourced.
- **NNAPI on non-AICore Android devices** — for apps running on devices without AICore (older Pixels, non-flagship OEM devices), is NNAPI still the canonical runtime path? Not sourced.
- **Latest Android API level NNAPI is supported on** — paper says API 27+. Current Android API levels (API 35+ as of 2026) — is NNAPI still nominally available? Not sourced.

## Key facts

- **Introduced:** Android 8.1 (API level 27+), late 2017.
- **Type:** C API.
- **Architectural role (2018-2024):** unified intermediate layer between ML frameworks and vendor hardware.
- **Vendor driver requirement:** CPU fallback otherwise.
- **Android 8.1 documented bug:** 2× slower convolutions with default drivers.
- **Functionally superseded:** by LiteRT delegates (classical ML) + AICore (GenAI APIs) by 2024.
- **First wiki documentation:** [Ignatov et al. 2018 paper](../sources/2018-10-15-ai-benchmark-paper.md).

## See also
- [LiteRT](./litert.md) — modern runtime with delegate framework that inherits NNAPI's "unified vendor access" goal.
- [AICore](./aicore.md) — Android-phone Nano substrate; provides Google's GenAI API path that supersedes the "use NNAPI directly" pattern.
- [GenAI APIs](./genai-apis.md) — modern developer-facing AI APIs (run via AICore, not NNAPI).
- [Pixel Visual Core](./pixel-visual-core.md) — Google's 2017 AI chip notably NOT exposed via NNAPI (Google chose not to release the SDK).

## Sources
- [Ignatov et al., "AI Benchmark: Running Deep Neural Networks on Android Smartphones" (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — comprehensive NNAPI documentation in Section 2.7; driver release timeline; documented Android 8.1 bug.
