---
title: "LiteRT overview (ai.google.dev / Google AI Edge)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://ai.google.dev/edge/litert/overview
fetched: 2026-05-02
publisher: Google (ai.google.dev / Google AI Edge)
publication_date: 2026-04-21 (page-reported "last updated")
raw: ../../raw/2026-04-21-litert-overview.md
tags: [google, litert, runtime, hardware-acceleration, qualcomm, mediatek, litert-lm, ml-drift, compiledmodel]
---

# LiteRT overview (ai.google.dev / Google AI Edge)

The canonical LiteRT documentation. Highest-yield single source for LiteRT details — supplies the **`CompiledModel` vs `Interpreter` API split**, **dual model formats** (`.tflite` for classical ML, `.litertlm` for GenAI), the **full hardware acceleration matrix** including vendor NPU integration (Qualcomm, MediaTek, Google Tensor), and **partial resolution of the LiteRT-LM open question**. Confirms NNAPI's continued absence across wiki sources.

## Citation

- **URL:** https://ai.google.dev/edge/litert/overview
- **Page-reported "last updated":** 2026-04-21 UTC
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-04-21-litert-overview.md](../../raw/2026-04-21-litert-overview.md)

## TL;DR

LiteRT today has two APIs — `Interpreter` (legacy / TFLite-compatible) and `CompiledModel` (current recommended). It accepts models authored in **PyTorch, TensorFlow, JAX** (Keras and ONNX not listed) and outputs to **`.tflite`** (classical ML) or **`.litertlm`** (GenAI). Hardware acceleration via XNNPACK CPU on all platforms; **GPU via OpenGL/OpenCL/Metal/WebGPU** depending on platform; **NPU via MediaTek and Qualcomm on Android, Qualcomm on Linux/IoT** (Samsung Exynos not listed). Cross-platform: Android (Kotlin/C++), iOS/macOS (Swift/C++), Web (LiteRT.js), Linux/Windows (Python/C++), embedded (C++). **GPU performance "powered by ML Drift"** (new name). **LiteRT-LM** is now sourced as the GenAI-focused product with `.litertlm` format and an NPU-accelerated LLM deployment path. NNAPI absent across all 13 wiki sources — functionally superseded.

## Key claims

1. **`CompiledModel` is the current recommended API**; `Interpreter` (the original TFLite API) remains for backward compatibility.
2. **Two model formats:** `.tflite` for classical ML, `.litertlm` for GenAI.
3. **Authoring frameworks:** PyTorch, TensorFlow, JAX. **Not Keras (alone), not ONNX.**
4. **Hardware acceleration matrix** (per platform, sourced verbatim):
   - Android: XNNPACK / OpenGL+OpenCL / **MediaTek+Qualcomm**
   - iOS+macOS: XNNPACK / Metal+WebGPU / — (Core ML delegate)
   - Web: XNNPACK / WebGPU / —
   - Linux: XNNPACK / WebGPU+OpenCL / **Qualcomm**
   - Windows: XNNPACK / WebGPU+OpenCL / —
   - IoT: XNNPACK / WebGPU / **Qualcomm**
5. **Vendor NPU dedicated docs** at `/edge/litert/next/{qualcomm,mediatek}`.
6. **Google Tensor SDK** — separate "Tensor ML SDK" with experimental access for Pixel devices.
7. **LiteRT-LM** is a top-level product at `/edge/litert-lm`; `.litertlm` is its format; NPU-accelerated LLM path exists at `/edge/litert/next/litert_lm_npu`.
8. **ML Drift** — GPU acceleration backend. New name.
9. **LiteRT.js** — web JavaScript binding.
10. **AI Edge Quantizer** — separate model-quantization tool.
11. **MediaPipe Tasks** confirmed as higher-level alternative on top of LiteRT.
12. **No mention of NNAPI, ML Kit, or Samsung Exynos NPU** on this page.

## Notable details

- Page is **last-updated 2026-04-21**, recent.
- **No Gradle / Maven coordinates** on this overview — defers to per-platform sub-pages.
- **No concrete performance numbers** here — defers to benchmark tools (CompiledModel benchmark + Interpreter benchmark pages exist).
- **Sample repo** `github.com/google-ai-edge/litert-samples` plus a semantic-similarity sample using **EmbeddingGemma** at `github.com/google-ai-edge/LiteRT/tree/main/litert/samples/semantic_similarity` (first wiki mention of EmbeddingGemma — a Gemma variant for embeddings, presumably).

## Contradictions / agreements with other sources

vs. [Google AI Edge landing page](./2026-05-01-google-ai-edge-landing.md):

- **Authoring frameworks:** AI Edge landing said "JAX, Keras, PyTorch, TensorFlow." This page lists **PyTorch, TensorFlow, JAX** without Keras. Plausible reconciliation: Keras-trained models go through TensorFlow's path (`Keras → SavedModel → .tflite`), so Keras isn't a separate authoring track. Or Keras coverage tightened. **Worth flagging.**
- **LiteRT-LM:** AI Edge landing mentioned LiteRT-LM in the navigation but undescribed. This page gives it real content (top-level product, distinct format, GenAI-specific).

vs. wiki's prior LiteRT entity:

- **API split** is new content. Wiki had no prior detail on `Interpreter` vs `CompiledModel`.
- **Hardware acceleration matrix** is fully sourced for the first time. Wiki had only the AI Edge landing's generic "CPU, GPU, NPU" framing.
- **Cross-platform binding details** are now concrete (LiteRT.js for web, etc.).
- **Vendor NPU integration** for LiteRT specifically — distinct from the AICore path. The wiki has been treating vendor NPU integration as an open question; LiteRT now has a sourced answer.

vs. AICore distribution mechanism (open question):

- This page reinforces the parallel-paths reading: **LiteRT delegates to vendor NPUs (Qualcomm, MediaTek) directly**, separate from the AICore-managed Gemini Nano path. Two different developer audiences, two different runtime stacks. AICore's distribution mechanism remains the wiki's biggest open question; LiteRT's delegate framework doesn't help resolve it because they're different stacks.

## Resolved / partially resolved open questions

- **What is LiteRT-LM?** Partially resolved. It's a GenAI-focused LiteRT variant with the `.litertlm` file format and NPU-accelerated LLM deployment. Top-level product at `/edge/litert-lm`. The exact relationship between LiteRT-LM and Gemini Nano (which runs on AICore, not LiteRT-LM directly) is still not pinned down.
- **Vendor NPU integration for LiteRT** — sourced. Qualcomm, MediaTek, Google Tensor.
- **TFLite → LiteRT migration** — clearer now: `Interpreter` API stays (TFLite-compatible); `CompiledModel` is the new recommended path.

## New / refined open questions

- **Keras as authoring framework** — listed on AI Edge landing, not on this page. Folded into TensorFlow path? Dropped? Worth checking against the dedicated TensorFlow conversion doc.
- **ONNX support** — not mentioned in any source. Wiki should drop the assumption that ONNX is supported.
- **NNAPI deprecation timeline** — still not declaratively addressed across 13 sources. The pattern of absence is itself the answer for new development, but legacy NNAPI usage status is unclear.
- **Samsung Exynos NPU support in LiteRT** — Qualcomm and MediaTek listed; Samsung absent. Means LiteRT delegate path doesn't currently support Exynos chips? Or just not yet documented?
- **`com.google.ai.edge.litert:*` Gradle artifact** — exists implicitly (the LiteRT Android library has to ship somewhere) but not given on this page.
- **EmbeddingGemma** — referenced as a sample model (semantic similarity). Distinct Gemma variant for embeddings? First wiki mention; would need a Gemma source for context.
- **`.litertlm` format spec** — distinct from `.tflite` but the format details aren't on this page.

## Pages updated

New entity page:
- [LiteRT-LM](../entities/litert-lm.md) — GenAI-focused LiteRT variant, `.litertlm` format, NPU-accelerated LLM deployment.

Major updates:
- [LiteRT](../entities/litert.md) — `CompiledModel` vs `Interpreter` API split; full hardware acceleration matrix; dual model formats; cross-platform bindings (LiteRT.js etc.); ML Drift; vendor NPU integration; related tools (AI Edge Quantizer, Tensor ML SDK).

Minor updates:
- [Google AI Edge](../entities/google-ai-edge.md) — promote LiteRT-LM from inline mention to cross-link.
- [AICore](../entities/aicore.md) — note that LiteRT has its own vendor NPU integration paths (Qualcomm, MediaTek), separate from the AICore-managed Gemini Nano stack. Two parallel runtime paths.
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — confirm LiteRT-as-runtime-substrate framing, with citation.
- [Gemini Nano](../entities/gemini-nano.md) — minor cross-reference: LiteRT-LM is a separate LLM-on-device deployment path; Nano specifically deploys via AICore, not LiteRT-LM directly. Distinct stacks.

Other:
- [Overview](../overview.md) — LiteRT content significantly more concrete; LiteRT-LM resolved; vendor NPU paths sourced for both LiteRT and AICore tracks; NNAPI absence pattern noted across 13 sources.
- [Index](../index.md) — added LiteRT-LM and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new pages for ML Drift, LiteRT.js, AI Edge Quantizer, Tensor ML SDK, EmbeddingGemma.** Each has only one mention with no real description.
- **No `CompiledModel` separate entity page.** It's a class within LiteRT, not a separate product.
