---
title: "LiteRT: The Universal Framework for On-Device AI (Google Developers Blog)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.googleblog.com/litert-the-universal-framework-for-on-device-ai/
fetched: 2026-05-02
publisher: Google Developers Blog (developers.googleblog.com)
publication_date: 2026-01-28
authors: ["Lu Wang (Software Engineer)", "Chintan Parikh (Product Manager)", "Jingjiang Li (Software Engineer)", "Terry Heo (Software Engineer)"]
raw: ../../raw/2026-01-28-litert-universal-framework-blog.md
tags: [google, litert, litert-lm, ml-drift, gpu, npu, qualcomm, mediatek, gemma-3, qwen, phi, fastvlm, blog-post, production-graduation]
---

# LiteRT: The Universal Framework for On-Device AI (Google Developers Blog)

Production-graduation announcement for LiteRT GPU + NPU acceleration on **2026-01-28** — the same date as the Prompt API beta1 / cache management launch and the Speech Recognition alpha1 launch (per the [release notes](./2026-05-02-ml-kit-release-notes.md)). Three coordinated Google AI Edge product events on a single day. Substantively refines the wiki's understanding of LiteRT-LM: it's the Nano runtime on Chrome and Pixel Watch (not just a developer-shipped path).

## Citation

- **URL:** https://developers.googleblog.com/litert-the-universal-framework-for-on-device-ai/
- **Publication date:** 2026-01-28
- **Authors:** Lu Wang (SWE), Chintan Parikh (PM), Jingjiang Li (SWE), Terry Heo (SWE)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-01-28-litert-universal-framework-blog.md](../../raw/2026-01-28-litert-universal-framework-blog.md)

## TL;DR

LiteRT GPU and NPU acceleration "fully graduated into the LiteRT production stack" on 2026-01-28, following a Google I/O '25 preview. Concrete numbers: **GPU 1.4× faster than TFLite**; **NPU up to 100× faster than CPU**, **10× faster than GPU**. **ML Drift** is the named GPU engine. MediaTek and Qualcomm NPU integration is production-ready. **LiteRT-LM characterization sharpens:** it's "a specialized orchestration layer built on top of LiteRT to manage LLM-specific complexities" and **powers Nano deployment on Chrome and Pixel Watch** — i.e., LiteRT-LM is Google-internal infrastructure for Nano on non-Android-phone surfaces, not just a developer-shipped path. Open-weight LLM ecosystem on Hugging Face: **Gemma 3, Qwen, Phi, FastVLM** pre-converted. NNAPI still unmentioned (17 sources). MediaPipe / ML Kit / AICore not mentioned in this source.

## Key claims

1. **Production graduation date: 2026-01-28** — LiteRT GPU + NPU acceleration "fully graduated into the LiteRT production stack." Preview at Google I/O '25.
2. **Performance:**
   - GPU vs TFLite: **1.4× faster**.
   - NPU vs CPU: **up to 100× faster**.
   - NPU vs GPU: **up to 10× faster**.
   - Gemma 3 vs llama.cpp on NPU (decode): **3× faster**.
   - Async + zero-copy buffer interop: **up to 2× latency reduction**.
3. **ML Drift = "our next-generation GPU engine"** with backends: OpenCL, OpenGL, Metal, WebGPU.
4. **Cross-platform support (sourced):** Android, iOS, macOS, Windows, Linux, Web, IoT.
5. **NPU production-ready for MediaTek and Qualcomm** with two technical deep-dive articles linked.
6. **Pre-converted open-weight LLMs on `huggingface.co/litert-community`:** Gemma 3, Qwen, Phi, FastVLM. First wiki sourcing of Qwen, Phi, FastVLM.
7. **LiteRT-LM:** "a specialized orchestration layer built on top of LiteRT to manage LLM-specific complexities."
8. **LiteRT-LM is the Nano runtime on Chrome and Pixel Watch** — significant refinement to wiki's prior framing. AICore is not the universal Nano runtime.
9. **GPU code surface:** `kLiteRtHwAcceleratorGpu` enum, `TensorBuffer::CreateFromGlBuffer(env, type, gl_buffer)` for zero-copy with OpenGL, `GetAhwb()` for AHardwareBuffer access on Android.
10. **AI Edge Gallery is on iOS TestFlight** in addition to Android Play Store (wiki had it as Android-only).
11. **Authoring frameworks:** PyTorch, TensorFlow, JAX. **Keras absent** — consistent with the Apr 2026 LiteRT overview's drop of Keras.
12. **`.tflite` format reaffirmed** as the "industry-standard, single-file format."
13. **NNAPI not mentioned.** **MediaPipe / ML Kit / AICore not mentioned.**

## Notable details

- **Three named SWEs + one PM** — the Google AI Edge GPU/NPU team's authorship surface.
- **GitHub repo for LiteRT-LM finally sourced:** `github.com/google-ai-edge/LiteRT-LM`.
- **`ai-edge-torch` canonical URL** is `github.com/google-ai-edge/ai-edge-torch`. The Apr 2026 LiteRT overview had `litert-torch` as outbound link; both URLs coexist (with `litert-torch/tree/main/litert_torch/generative` as a subdirectory referenced here).

## Contradictions / agreements with other sources

vs. [Sep 2024 rename announcement](./2024-09-04-tensorflow-lite-is-now-litert-blog.md):

- **Roadmap accuracy.** Sep 2024 announcement promised "more updates coming to LiteRT, improving how you deploy classic ML models, LLMs, and diffusion models with GPU and NPU acceleration across platforms." This Jan 2026 source delivers on classic ML + LLMs + GPU/NPU acceleration (diffusion still pending).
- **Authoring framework drift.** Sep 2024 had Keras as first-class; Jan 2026 lists only PyTorch/TF/JAX (Keras absent).
- **Cross-platform expansion.** Sep 2024 listed Android/iOS/embedded; Jan 2026 lists Android/iOS/macOS/Windows/Linux/Web/IoT.

vs. [Apr 2026 LiteRT overview](./2026-04-21-litert-overview.md):

- **ML Drift consistent.** Both sources name ML Drift as the GPU engine; Jan 2026 calls it "next-generation."
- **GPU/NPU vendor coverage consistent.** Both name MediaTek + Qualcomm for NPU.
- **Hardware acceleration matrix consistent** — same XNNPACK / OpenGL / OpenCL / Metal / WebGPU coverage.

vs. [LiteRT for Android Dec 2025](./2025-12-24-litert-android.md):

- **`CompiledModel` API** is the call-site in both sources (Dec 2025 had Kotlin example with `Accelerator.CPU`; Jan 2026 has C++ example with `kLiteRtHwAcceleratorGpu`).
- **Async / zero-copy** — Jan 2026 emphasizes; Dec 2025 deferred to Android build docs.

vs. [/ai/custom Apr 2026](./2026-04-29-android-developer-ai-custom.md):

- **Acceleration Service API not mentioned here**, but the GPU code in Jan 2026 uses explicit `kLiteRtHwAcceleratorGpu` (i.e. explicit-delegate-creation mode rather than automated-accelerator-selection). Both modes coexist.

vs. wiki's prior Gemini Nano deployment-surface framing:

- **Significant refinement.** Wiki had treated AICore as the universal Nano runtime (Android phones, Chrome via Chrome built-in AI APIs, etc.). This source establishes that **LiteRT-LM is the Nano runtime on Chrome and Pixel Watch** specifically. AICore is the Android-phone runtime; LiteRT-LM is the cross-Google-products LLM runtime.

vs. wiki's prior LiteRT-LM framing:

- **Sharpened from "GenAI specialization with `.litertlm` format" to "specialized orchestration layer built on top of LiteRT to manage LLM-specific complexities."** Plus the new positioning as Google-internal Nano infrastructure on Chrome and Pixel Watch.

## Resolved / partially resolved open questions

- **Production graduation of LiteRT GPU + NPU** — sourced as 2026-01-28 with Google I/O '25 preview reference.
- **Concrete LiteRT performance numbers** — first sourced (1.4× GPU vs TFLite; up to 100× NPU vs CPU).
- **Gemini Nano deployment surfaces beyond Android phones** — Chrome and Pixel Watch via LiteRT-LM (refines the wiki's prior parallel-paths picture).
- **Open-weight LLM ecosystem on LiteRT-LM** — Gemma 3, Qwen, Phi, FastVLM sourced as pre-converted.
- **LiteRT-LM characterization** — "specialized orchestration layer" (sharper than prior wiki phrasing).
- **AI Edge Gallery iOS support** — TestFlight sourced.
- **`github.com/google-ai-edge/LiteRT-LM`** — repo URL first sourced.

## New / refined open questions

- **Diffusion model support in LiteRT** — promised at Sep 2024 rename; still not sourced as a delivered feature in Jan 2026 (only classic ML + LLMs are covered).
- **Google I/O '25 specifics** — preview content not detailed; the I/O 2025 keynote / sessions could be ingested as a separate source.
- **Pixel Watch + Nano integration mechanics** — how does LiteRT-LM run on a wearable? Hardware constraints? Specific watch-only adapters?
- **Chrome + Nano integration** — the wiki has Chrome built-in AI APIs as a known surface (per Google AI Edge landing), but the relationship between Chrome built-in AI and LiteRT-LM is not fully sourced.
- **AICore vs LiteRT-LM scope on non-Android-phone Google products** — does AICore play any role on Chrome or Pixel Watch, or is LiteRT-LM the sole runtime there?

## Pages updated

No new entity pages.

Major updates:
- [LiteRT](../entities/litert.md) — production graduation of GPU + NPU on 2026-01-28; ML Drift sharpened ("next-generation GPU engine"); concrete performance claims (1.4× GPU vs TFLite, up to 100× NPU vs CPU); GPU code sample with `kLiteRtHwAcceleratorGpu`, `TensorBuffer::CreateFromGlBuffer`, `GetAhwb()`; Google I/O '25 preview; full GitHub repo inventory.
- [LiteRT-LM](../entities/litert-lm.md) — characterization sharpened ("specialized orchestration layer"); **Nano-on-Chrome and Nano-on-Pixel-Watch run through LiteRT-LM** (significant refinement); pre-converted open-weight LLM ecosystem (Gemma 3, Qwen, Phi, FastVLM); GitHub repo `github.com/google-ai-edge/LiteRT-LM`.

Minor updates:
- [Gemini Nano](../entities/gemini-nano.md) — multi-surface deployment picture: Android phones via AICore + ML Kit GenAI APIs; Chrome via LiteRT-LM; Pixel Watch via LiteRT-LM.
- [AICore](../entities/aicore.md) — clarify scope: AICore is specifically the Android-phone Nano substrate. LiteRT-LM serves the equivalent role on Chrome and Pixel Watch.
- [AI Edge Gallery](../entities/ai-edge-gallery.md) — iOS TestFlight added (was Android-only per Apr 2026 source).
- [Google AI Edge](../entities/google-ai-edge.md) — Jan 28 2026 noted as a coordinated launch date for three brand-level events.

Other:
- [Overview](../overview.md) — Historical timeline updated with 2026-01-28 as a coordinated launch date for Prompt API beta1 + Speech Recognition alpha1 + LiteRT GPU/NPU production. Refined parallel-runtime-paths picture (LiteRT / LiteRT-LM / AICore — not just LiteRT vs AICore).
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new pages for Gemma 3, Qwen, Phi, FastVLM** — each is one mention as a pre-converted LiteRT-LM model. Future GenAI-model-deep-dive sources would justify pages.
- **No new page for Pixel Watch** — one mention as a Nano deployment surface.
- **No new page for Google I/O '25** — one reference as a preview event.
- **No new page for ML Drift** — characterization remains "GPU engine" without API detail. Two source mentions but each is brief.
