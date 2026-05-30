---
title: MediaPipe Tasks
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-04-21-litert-overview.md, sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2026-03-31-mediapipe-llm-inference-android.md, sources/2025-09-09-mediapipe-solutions-guide.md, sources/2024-05-io-google-ai-edge-session.md, sources/2024-05-io-google-ai-edge-session-transcript.md]
tags: [google, google-ai-edge, mediapipe, high-level-api]
---

# MediaPipe Tasks

The high-level, low-code API layer of [Google AI Edge](./google-ai-edge.md). Exposes turnkey APIs for common AI tasks across vision, text, audio, and generative AI.

> **MediaPipe Solutions umbrella context** (per the [Sep 2025 MediaPipe Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md)): MediaPipe Tasks is **one of four sub-products** under the broader **MediaPipe Solutions** umbrella:
>
> - **MediaPipe Tasks** — cross-platform deployable APIs (this entity).
> - **MediaPipe Models** — pre-trained, ready-to-run models per solution.
> - **MediaPipe Model Maker** — customize models with user data (covers only 6 of 23 tasks).
> - **MediaPipe Studio** — browser-based visualization and benchmarking.
>
> The wiki keeps `mediapipe-tasks.md` as the primary entity (most MediaPipe content lives here). Studio / Models / Model Maker would get their own pages when source material substantively describes them.

## What it is

Per the [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md), MediaPipe Tasks provides "low-code APIs for common AI tasks." It is the easiest entry point into the stack — developers who don't need to author or wire pipelines themselves call into MediaPipe Tasks rather than into [MediaPipe Framework](./mediapipe-framework.md) or [LiteRT](./litert.md) directly.

## Position in the stack

```
MediaPipe Tasks         ← high-level, turnkey APIs (this page)
MediaPipe Framework     ← lower-level pipeline construction
LiteRT                  ← runtime executing the underlying models
```

Confirmed by the [LiteRT overview](../sources/2026-04-21-litert-overview.md), which positions MediaPipe Tasks as the higher-level alternative for developers who don't need direct LiteRT control: "Users looking for plug-and-play solutions may prefer MediaPipe Tasks, which provides ready-made solutions..."

Generative AI tasks (LLMs, image generation) are explicitly called out as a category alongside the traditional vision/text/audio task families.

## Customization

The landing page mentions **Model Maker** as the customization path: "Customize the models in our MediaPipe Tasks with your own data." Per the [Sep 2025 Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md), Model Maker covers **only 6 of the 23 tasks** — it's a minority customization tool, not universal across the catalog. Named: Object detection, Image classification, Gesture recognition, Text classification (plus two not extracted). Most MediaPipe Tasks ship as fixed pre-trained models; only the named subset can be customized with user data.

## Full task catalog (Sep 2025)

Per the [Sep 2025 MediaPipe Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md), the catalog spans **23 tasks** across four categories:

### Vision (12 enumerated; the source said 13)

Object detection · Image classification · Image segmentation · Interactive segmentation · Hand landmark detection · Gesture recognition · Image embedding · Face detection · Face landmark detection · Pose landmark detection · Holistic landmark detection · Image generation.

### Text (3)

Text classification · Text embedding · Language detection.

### Audio (1)

Audio classification.

### Generative AI (3)

- **LLM Inference** — text-to-text generation. **Deprecated for Android/iOS as of 2026-03-31; migrate to [LiteRT-LM](./litert-lm.md). Web remains GA.** See deprecation sub-section below.
- **RAG** — first wiki sourcing. Status on Android/iOS unclear (see open questions).
- **Function Calling** — first wiki sourcing. Status on Android/iOS unclear (see open questions).

### No GA / Beta / Preview labels

Unlike the [ML Kit GenAI APIs](./genai-apis.md) hub (which has explicit Beta/Alpha tags per API), the MediaPipe Solutions guide does not display status labels per task. Implies all-GA-except-where-deprecated.

## Cross-platform support matrix (per task category)

Per the [Sep 2025 Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md):

| Category | Android | Web | Python | iOS |
|---|---|---|---|---|
| Vision (12) | ✅ | ✅ | ✅ | ✅ |
| Text (3) | ✅ | ✅ | ✅ | ✅ |
| Audio (1) | ✅ | ✅ | ✅ | ❌ |
| GenAI (3) | ⚠️ deprecated for LLM Inference | ✅ | ✅ | ❌ |

**iOS supports 15 of 23 tasks** (vision + text only). Audio and GenAI tasks are iOS-excluded. C++ SDK not mentioned at the umbrella level.

## Legacy deprecations (historical)

Per the [Sep 2025 Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md), several legacy MediaPipe solutions ended support **pre-2023** (out of wiki scope but recorded for historical completeness): **Box Tracking, Objectron, KNIFT, AutoFlip.**

## Open questions

- **RAG and Function Calling deprecation status on Android/iOS** — the LLM Inference Android/iOS deprecation is sourced; whether RAG and Function Calling share that deprecation is **not explicitly stated** in any current source. Three plausibilities:
  - (a) They share the LLM Inference Android/iOS deprecation (umbrella-wide for MediaPipe GenAI on mobile).
  - (b) Only LLM Inference is deprecated; RAG and Function Calling remain active on Android.
  - (c) RAG and Function Calling never had Android/iOS support to begin with (consistent with the iOS-exclusion in the cross-platform matrix).
- **Twenty-third vision task** — the Solutions guide says 13 vision tasks but only 12 individually named. One missing identification.
- **Sub-products as separate entities** — MediaPipe Studio, Models, Model Maker each have one-mention sourced descriptions. Future per-tool sources would justify dedicated pages.

## Historical context

### Position at Google I/O 2024 (May 2024)

Per the [Google I/O 2024 session "Generative AI on mobile and web with Google AI Edge"](../sources/2024-05-io-google-ai-edge-session.md), MediaPipe Tasks was positioned as **the primary deployment surface for "popular gen AI models" on mobile/web** at I/O 2024. The session pitched three on-device GenAI paths: MediaPipe Tasks (deployment), a Python authoring API (customization), and a then-new PyTorch-to-TensorFlow Lite converter (model conversion).

### Replacing TFLite Tasks (Sep 2024)

Per the [Sep 2024 TFLite → LiteRT rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md), MediaPipe Tasks was positioned as **the successor to TFLite Tasks for new development.** First sourced acknowledgment of this displacement. Apps still on TFLite Tasks could continue to work, but MediaPipe Tasks was the recommended path going forward at the rename.

### Long arc to LLM Inference deprecation (Mar 2026)

The MediaPipe-Tasks-as-GenAI-deployment-surface positioning at May 2024 I/O began a **22-month evolution** to the [Mar 2026 deprecation of MediaPipe LLM Inference for Android/iOS](../sources/2026-03-31-mediapipe-llm-inference.md) (with [LiteRT-LM](./litert-lm.md) as the named successor). The deprecation wasn't a sudden switch — it was a multi-year arc. Web LLM Inference remains GA throughout.

## LLM Inference API — full lifecycle (March 2024 launch → March 2026 deprecation)

### Launch event (2024-03)

Per the [Google I/O 2024 session transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Cormac Brick stated: **"In March, we released the MediaPipe LLM Inference API."** **First sourced launch date.** Cross-platform at launch (Android, iOS, web). Framed as "experimental release." Pre-optimized models plus bring-your-own-weights from Hugging Face or own fine-tunes.

### LoRA support added (2024-05, Google I/O 2024)

Per the [Google I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), LoRA support was announced as a new feature for the LLM Inference API at I/O 2024 — only ~2 months after launch:

> "Today, we're also excited to announce LoRA support... LoRA is a fine tuning method that's really easy to use... the resulting LoRA fine tuned files are also pretty small. They're only a few megabytes compared to the base models that are often several gigabytes. So now today, LLM Inference API now supports LoRA. So this means you can use several small LoRAs on top of the same larger base model which can make it easy to ship multiple compelling features in a single application, all sharing the same base model."

**Major timeline correction for the wiki:** developer-facing LoRA on MediaPipe LLM Inference was available from May 2024 — ~22 months earlier than the wiki's prior anchor (Mar 2026 MediaPipe LLM Inference deprecation page). The multi-LoRAs-shared-base-model architectural pattern was a Google framing from the original LoRA-launch event.

**Larger-model-on-web added at I/O 2024:** "Our latest release enables larger models like Gemma 7B." First wiki sourcing of Gemma 7B as a runnable on-device model (via web).

### Deprecation event (2026-03)

Per the [MediaPipe LLM Inference guide](../sources/2026-03-31-mediapipe-llm-inference.md), MediaPipe's **LLM Inference API is deprecated for Android and iOS** (Web remains GA). Migration target: **[LiteRT-LM](./litert-lm.md)**.

**Lifecycle:** clean **24-month arc** from March 2024 launch to March 2026 Android/iOS deprecation. Web LLM Inference path persists.

- **Status by platform:** Web — GA. Android — deprecated. iOS — deprecated.
- **Historical class hierarchy** (no new code should target this surface): `LlmInference.createFromOptions(context, options)` with `LlmInferenceOptions.builder()`. Supported models included Gemma-3n, Gemma-3 1B, Gemma-2 2B, Phi-2.
- **Historical Gradle artifact** (Android, deprecated path): `com.google.mediapipe:tasks-genai:0.10.27`. Per the [Android sub-page](../sources/2026-03-31-mediapipe-llm-inference-android.md). Captured for brownfield-app identification only — new code should not target this artifact.
- For new Android/iOS LLM development, use [LiteRT-LM](./litert-lm.md). Page provides explicit migration *guidance* but **no migration tooling** — the deeper Android sub-page also recommends LiteRT-LM without supplying conversion utilities, code-shape mappings, or step-by-step paths. The migration gap remains an open wiki question.

**First sourced declarative deprecation event in the wiki** (across 19 sources at parent ingest; 20 sources after this Android sub-page). The wiki records this as a canonical lineage milestone alongside the AI Edge SDK → ML Kit GenAI APIs migration and the TFLite → LiteRT rename.

## Key facts

- Task families called out: **generative AI, vision, text, audio**.
- **MediaPipe Studio** (mentioned but not described in detail) provides demos for trying tasks before integration.

## Open questions

- What is the actual catalog of tasks? The landing page lists categories, not specific tasks. Need a sub-page source to enumerate.
- Which tasks are available on which platforms? Cross-platform parity is asserted at the brand level but not at the task level.
- For generative AI tasks specifically: what's the relationship to [Gemini Nano](./gemini-nano.md) and [AICore](./aicore.md)? Are some MediaPipe Tasks generative-AI offerings powered by Nano via AICore on Android, or are they separate code paths?
- How does Model Maker's customization compare to LoRA / fine-tuning approaches at the framework level?

## See also
- [Google AI Edge](./google-ai-edge.md)
- [MediaPipe Framework](./mediapipe-framework.md)
- [LiteRT](./litert.md)
- [Gemma](./gemma.md) — open-weights model family runnable on-device via the MediaPipe LLM Inference task (deprecated for Android/iOS Mar 2026, succeeded by LiteRT-LM); Gemma-2 2B / Gemma-3 1B / Gemma-3n E2B/E4B sourced as MediaPipe LLM Inference targets.

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — confirms MediaPipe Tasks as the higher-level alternative on top of LiteRT.
- [TensorFlow Lite is now LiteRT (Google Developers Blog, 2024-09-04)](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) — first sourced positioning of MediaPipe Tasks as "replacing TFLite Tasks" for new development at the LiteRT rename.
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — first sourced deprecation event: MediaPipe LLM Inference API deprecated for Android/iOS; LiteRT-LM is the named successor.
- [MediaPipe LLM Inference Android sub-page (2026-03-31, minimal review)](../sources/2026-03-31-mediapipe-llm-inference-android.md) — Gradle artifact for the deprecated Android path (`com.google.mediapipe:tasks-genai:0.10.27`); confirms migration tooling is undocumented.
- [MediaPipe Solutions guide (ai.google.dev / Google AI Edge, 2025-09-09)](../sources/2025-09-09-mediapipe-solutions-guide.md) — refines MediaPipe structure (Solutions umbrella over four sub-products: Tasks + Models + Model Maker + Studio); full 23-task catalog; first wiki sourcing of RAG and Function Calling as MediaPipe GenAI tasks; Model Maker scope (6 of 23 tasks); cross-platform iOS gap.
- [Google I/O 2024 session: "Generative AI on mobile and web with Google AI Edge" (May 2024)](../sources/2024-05-io-google-ai-edge-session.md) — MediaPipe Tasks pitched as primary GenAI deployment surface for mobile/web; 22-month arc to Mar 2026 LLM Inference deprecation begins here.
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — high-yield: MediaPipe LLM Inference launch anchored to March 2024; LoRA support announced at I/O 2024 (22-month timeline correction for developer-facing LoRA); Gemma 7B web execution; cross-platform launch (Android/iOS/web).
