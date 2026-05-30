---
title: LiteRT-LM
type: entity
created: 2026-05-02
updated: 2026-05-02
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-04-21-litert-overview.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2026-05-02-github-litert-repo.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2026-05-02-github-google-ai-edge-org.md, sources/2024-05-io-google-ai-edge-session-transcript.md]
tags: [google, google-ai-edge, litert, litert-lm, on-device, llm, generative-ai, gemma, qwen, phi, lora]
---

# LiteRT-LM

A **specialized orchestration layer built on top of [LiteRT](./litert.md) to manage LLM-specific complexities** (per the [Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md)). Top-level product at `ai.google.dev/edge/litert-lm`. Distinct file format (`.litertlm`) for generative AI models. NPU-accelerated LLM deployment.

LiteRT-LM is **both** a developer-facing runtime for shipping app-bundled LLMs **and** Google-internal infrastructure for deploying [Gemini Nano](./gemini-nano.md) on Google products outside Android phones — specifically **Chrome and Pixel Watch**.

> **Multi-surface deployment refinement (May 2026):** The wiki had been treating LiteRT-LM as exclusively a developer-shipped LLM path, parallel to [AICore](./aicore.md) (Android-phone Nano substrate). The Jan 2026 Universal Framework source establishes that **LiteRT-LM also powers Nano on Chrome and Pixel Watch** — i.e. it's the cross-Google-products LLM runtime, while AICore is specifically the Android-phone Nano substrate. The two are not strictly parallel in scope.

> **Migration target for MediaPipe LLM Inference apps (May 2026):** Per the [MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md), MediaPipe's LLM Inference API has been **deprecated for Android and iOS**, and **LiteRT-LM is the explicitly named successor**: "Migrate your mobile projects to LiteRT-LM to ensure continued support and performance." Web MediaPipe LLM Inference remains GA. This makes LiteRT-LM the canonical Android/iOS on-device LLM runtime for app-shipped models going forward. **First sourced declarative deprecation event in the wiki.**

## What it is

Per the [Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md):

> "LiteRT-LM is a specialized orchestration layer built on top of LiteRT to manage LLM-specific complexities."

> "battle-tested infrastructure powering Gemini Nano deployment across Google products, including Chrome and Pixel Watch."

LiteRT-LM is the GenAI specialization of LiteRT — same general runtime philosophy (cross-platform, on-device, hardware-accelerated) but with:

- A **distinct file format**: `.litertlm` (vs `.tflite` for classical ML).
- An **orchestration layer** for LLM-specific complexities (token generation, KV cache management, etc. — exact API surface not yet sourced).
- **NPU-accelerated LLM deployment** as a production path (graduated 2026-01-28 from a Google I/O '25 preview).

Both `.tflite` and `.litertlm` are valid LiteRT outputs from the conversion path:

> "LiteRT supports streamlined conversion from PyTorch, TensorFlow, and JAX Frameworks to `.tflite` or `.litertlm` format." ([LiteRT overview](../sources/2026-04-21-litert-overview.md))

## Open-weight LLM ecosystem

Per the [Jan 2026 source](../sources/2026-01-28-litert-universal-framework-blog.md), pre-converted LLMs are available on the **LiteRT Hugging Face Community** (`huggingface.co/litert-community`):

- **Gemma 3** (Google open-weight)
- **Qwen** (Alibaba open-weight LLM family)
- **Phi** (Microsoft open-weight LLM family)
- **FastVLM** (Apple open-weight VLM — visual-language model)

First wiki sourcing of Qwen, Phi, FastVLM. The Hugging Face Community is the canonical location for LiteRT-ready LLMs.

**Additionally sourced:** **TinyLlama** — used in the [I/O 2024 AI Edge Torch Generative API demo](../sources/2024-05-io-google-ai-edge-session-transcript.md) for paraphrasing. Compact LLM family (non-Google), on-device-friendly, predates LiteRT-LM's productization but compatible with the same `.litertlm` runtime path via the AI Edge Torch generative converter.

## Two consumer populations

LiteRT-LM serves two distinct consumer populations:

1. **App developers** shipping their own LLMs (custom or open-weight). They package `.litertlm` model files in their apps and call into LiteRT-LM via the developer-facing APIs. Includes apps migrating from the deprecated MediaPipe LLM Inference path.
2. **Google-internal teams** deploying Gemini Nano on non-Android-phone surfaces — confirmed for Chrome and Pixel Watch.

Same runtime, different consumers. The boundary between LiteRT-LM (developer surface + non-phone Nano runtime) and [AICore](./aicore.md) (Android-phone Nano substrate) is now clearer than the wiki had it.

## Developer-facing LoRA fine-tuning

Per the [MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md), **developer-facing LoRA fine-tuning is real** — apps can ship their own LoRA-fine-tuned variants alongside a base model. While that source documents LoRA via the deprecated MediaPipe API surface (`setLoraPath(...)`), the migration guidance to LiteRT-LM strongly implies an analogous developer LoRA surface exists in LiteRT-LM (or LiteRT-LM is the path to use for LoRA-fine-tuned LLMs going forward).

**Constraints (sourced via the deprecated MediaPipe path; presumed to carry over to LiteRT-LM):**

- **GPU backend only.** LoRA disabled on CPU.
- **Attention layers only:** `q_proj`, `v_proj`, `k_proj`, `o_proj` (Gemma); `dense` (Phi-2). Other layers can't be LoRA-fine-tuned.
- **Output:** base model `.tflite` + LoRA model `.tflite`. Developer ships both.
- Example community LoRA-fine-tuned models cited: `monsterapi/gemma-2b-lora-maths-orca-200k`, `lole25/phi-2-sft-ultrachat-lora`.

**Resolves a long-standing wiki open question.** The Aug 2025 source had positioned LoRA as Google-internal task adaptation (deployed by Google for the GenAI APIs in ML Kit). This source confirms developer-facing LoRA also exists. **Both are true:**

- **Google-internal LoRA:** the per-API adapters Google trains and ships for ML Kit GenAI APIs (Summarization, Proofreading, etc.). Not developer-controllable.
- **Developer-facing LoRA:** apps fine-tune their own attention-layer LoRA on Gemma / Phi base models and ship the adapter alongside.

**Caveat on the LiteRT-LM mapping:** the source describes the LoRA surface in the context of the now-deprecated MediaPipe API. Whether the LoRA surface in LiteRT-LM (the recommended successor) is identical, similar, or different is **not directly sourced** — needs the dedicated LiteRT-LM developer docs.

## Position in the stack

```
App
  ↓ deploys
LiteRT-LM (.litertlm format) for LLMs
or
LiteRT (.tflite format) for classical ML
  ↓ uses
LiteRT runtime + delegates (XNNPACK CPU, GPU via ML Drift, vendor NPUs)
  ↓ executes on
Hardware (CPU / GPU / NPU)
```

The Gemini Nano deployment picture has multiple surfaces:

- **Android phones:** [AICore](./aicore.md) substrate + [GenAI APIs](./genai-apis.md) developer-facing API. Nano is platform-managed by AICore, not deployed via LiteRT-LM on this surface.
- **Chrome (web):** LiteRT-LM. Per Jan 2026 source.
- **Pixel Watch:** LiteRT-LM. Per Jan 2026 source.
- **Other Google products:** "across Google products" per Jan 2026 source — exact list unspecified beyond Chrome and Pixel Watch.

App developers always use LiteRT-LM (with `.litertlm` files) for shipping their own LLMs (custom or open-weight) — independent of which Google-platform surface they're on. AICore is **not** an app-developer-facing surface for custom LLMs.

## Repo metrics (May 2026)

Per the [Google AI Edge GitHub organization page](../sources/2026-05-02-github-google-ai-edge-org.md):

- **Repo:** `github.com/google-ai-edge/LiteRT-LM` (PascalCase form on the org page; resolves case-insensitively to the lowercase form referenced in other docs).
- **Stars:** 4,661.
- **Forks:** 454.
- **Language:** C++.
- **Last update:** 2026-05-02.
- **Description:** none on the org page.

**Notable: LiteRT-LM has 2× the stars of the LiteRT main repo** (4,661 vs 2,317). The GenAI specialization has more community attention than the classical-ML runtime — possibly reflecting the broader open-weight LLM ecosystem (Gemma 3, Qwen, Phi, FastVLM) drawing users to LiteRT-LM specifically.

## Distribution / packaging

This source pair doesn't address LiteRT-LM's runtime distribution. Plausibilities:

- LiteRT-LM is part of the LiteRT runtime (single library, two output formats handled by the same runtime).
- LiteRT-LM is a separate runtime layer or library specialization.

Not yet sourced.

## Hardware acceleration

LiteRT's hardware acceleration matrix (see [LiteRT](./litert.md)) presumably applies to LiteRT-LM workloads as well, but with possibly different NPU paths:

- LiteRT NPU support: Qualcomm + MediaTek on Android, Qualcomm on Linux/IoT.
- LiteRT-LM has a dedicated NPU page (`/edge/litert/next/litert_lm_npu`) — implies the LLM NPU path may have specifics distinct from classical ML.

Tensor ML SDK (Pixel) is documented under LiteRT but its applicability to LiteRT-LM is unclear.

## Tooling

- **[Model Explorer](./model-explorer.md)** — graph visualization and debugging tool from Google AI Edge. Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Aaron Karp explicitly demoed it on Gemma 2B (an LLM with "almost 2,000 nodes") and noted it was tested up to 50,000-node graphs. Useful for debugging LLM-specific complexity in `.litertlm` models — though no LiteRT-LM-specific Model Explorer integration is sourced separately.
- [AI Edge Quantizer](https://github.com/google-ai-edge/ai-edge-quantizer) (referenced from the LiteRT overview) presumably handles LiteRT-LM quantization too — important for on-device LLMs given size constraints. Not directly sourced.

## Open questions

- **`.litertlm` format spec** — distinct from `.tflite` but format details aren't sourced.
- **Orchestration layer details** — what specific complexities does LiteRT-LM "manage"? Token generation, KV cache, batching, prompt formatting? Surface-level characterization is sourced; specifics aren't.
- **EmbeddingGemma** — referenced in a LiteRT sample at `/litert/samples/semantic_similarity`. A Gemma variant for embeddings; not yet detailed.
- **Pixel Watch + Nano integration mechanics** — how does LiteRT-LM run on a wearable? Hardware constraints? Specific watch-only adapters?
- **Chrome + Nano integration** — the wiki has Chrome built-in AI APIs as a known surface (per Google AI Edge landing); how do those relate to LiteRT-LM's role on Chrome? Layered, or different paths?
- **Other Google products beyond Chrome + Pixel Watch** — Jan 2026 source says "across Google products" but only names two. Other surfaces?
- **AICore vs LiteRT-LM scope on non-Android-phone Google products** — does AICore play any role on Chrome or Pixel Watch, or is LiteRT-LM the sole runtime there?
- **Performance characteristics** — LLM-specific (tokens/sec generation, KV cache management, batching) not directly sourced. The Gemma 3 vs llama.cpp NPU benchmark (3× decode advantage) is the closest data point.
- **Quantization support** — int4 (the typical on-device LLM format)? AWQ / GPTQ? Not addressed.

## See also
- [LiteRT](./litert.md) — parent runtime; LiteRT-LM is its GenAI specialization.
- [Google AI Edge](./google-ai-edge.md) — umbrella brand.
- [Gemini Nano](./gemini-nano.md) — Google's on-device LLM, but on AICore, not LiteRT-LM. Different stack.
- [Gemma](./gemma.md) — open-weights model family commonly deployed via LiteRT-LM (Gemma 1/2/3/4 and specialized fine-tunes like FunctionGemma 270m + EmbeddingGemma).
- [GenAI APIs](./genai-apis.md) — turnkey on-device GenAI on the AICore path; LiteRT-LM is the alternative for developer-shipped LLMs.
- [Model Explorer](./model-explorer.md) — graph visualization tool that's been demoed on Gemma 2B (a typical LiteRT-LM model class).

## Sources
- [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md) — LiteRT-LM listed in nav, no description.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — primary; `.litertlm` format, top-level product positioning, NPU-accelerated LLM path.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — characterization sharpened ("specialized orchestration layer"); Nano-on-Chrome and Nano-on-Pixel-Watch via LiteRT-LM; pre-converted open-weight LLM ecosystem on Hugging Face; GitHub repo `github.com/google-ai-edge/LiteRT-LM`.
- [LiteRT main GitHub repository (fetched 2026-05-02)](../sources/2026-05-02-github-litert-repo.md) — confirms canonical repo URL casing as `github.com/google-ai-edge/litert-lm` (lowercase). The `LiteRT-LM` form used in the Jan 2026 source resolves to the same repo on GitHub (case-insensitive URLs); the lowercase form is the canonical URL.
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — establishes LiteRT-LM as the explicit Android/iOS successor to the deprecated MediaPipe LLM Inference API; documents developer-facing LoRA fine-tuning support (resolves a long-standing wiki open question).
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — concrete star counts (4,661⭐, 2× the LiteRT main repo); confirms canonical repo location.
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — TinyLlama added to runnable LLM family inventory.
