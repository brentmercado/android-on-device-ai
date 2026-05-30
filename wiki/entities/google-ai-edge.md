---
title: Google AI Edge
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-05-01-android-developer-ai-landing.md, sources/2026-04-21-litert-overview.md, sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2025-09-09-mediapipe-solutions-guide.md, sources/2026-05-02-github-google-ai-edge-org.md, sources/2024-05-io-google-ai-edge-session.md, sources/2024-05-io-google-ai-edge-session-transcript.md]
tags: [google, google-ai-edge, brand, runtime-stack]
---

# Google AI Edge

Google's umbrella brand for its on-device / edge AI stack. Not itself a runtime — it groups the runtimes, APIs, tools, and the on-device flagship model under a single product surface at `ai.google.dev/edge`. **Cross-platform** (Android, iOS, web, embedded), in contrast to the Android-app-developer-specific surface at `developer.android.com/ai`.

## What's under the brand

Per the [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md), Google AI Edge bundles:

- **Runtime layer:** [LiteRT](./litert.md) — the runtime that executes models authored in JAX, Keras, PyTorch, or TensorFlow on CPU, GPU, or NPU.
- **Pipeline layer:** [MediaPipe Framework](./mediapipe-framework.md) — lower-level construction of accelerated ML pipelines combining multiple models with pre/post processing.
- **MediaPipe Solutions** — four-component umbrella (per the [Sep 2025 MediaPipe Solutions guide](../sources/2025-09-09-mediapipe-solutions-guide.md)):
  - [MediaPipe Tasks](./mediapipe-tasks.md) — cross-platform deployable APIs (23 tasks: vision/text/audio/GenAI). Primary developer-facing surface.
  - **MediaPipe Models** — pre-trained ready-to-run models (no dedicated wiki page; one-mention sourced).
  - **MediaPipe Model Maker** — customize models with user data (covers 6 of 23 tasks; no dedicated wiki page).
  - **MediaPipe Studio** — browser-based visualization and benchmarking (no dedicated wiki page).
- **Flagship on-device model:** [Gemini Nano](./gemini-nano.md).
- **LLM-focused offering:** [LiteRT-LM](./litert-lm.md) — GenAI specialization of LiteRT with the `.litertlm` file format and NPU-accelerated LLM deployment. Top-level product at `ai.google.dev/edge/litert-lm`.
- **Tooling:** Model Explorer (visualize/debug/benchmark models), AI Edge Portal (benchmarking at scale, private preview), Model Maker (customize MediaPipe Tasks models), MediaPipe Studio (demos) — all mentioned but undescribed at the landing-page level; no dedicated wiki pages yet.
- **[AI Edge Gallery](./ai-edge-gallery.md)** — samples surface (GitHub) and Play Store app (`com.google.ai.edge.gallery`) used as a CPU-fallback testing path for non-AICore devices. Promoted to its own page after the [Apr 2026 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) gave it a concrete operational role.

[AICore](./aicore.md) is named on the AI Edge landing page but lives outside the AI Edge brand surface (it's an Android-platform substrate at `developer.android.com/ai/aicore`). It is the substrate underneath which [Gemini Nano](./gemini-nano.md) executes on Android.

## Relationship to ML Kit (resolved 2026-05-01)

The original AI Edge landing page omits ML Kit, which raised an open question. The [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) resolves it: **ML Kit is alive, central, and lives on a different documentation surface** (`developers.google.com/ml-kit`). The reconciliation:

- **[Google AI Edge](./google-ai-edge.md)** = cross-platform brand for runtimes, pipelines, and tooling. Used by app developers across Android, iOS, web, embedded.
- **[ML Kit](./ml-kit.md)** = Android-app-developer-facing SDK for turnkey on-device ML, including the new on-device generative AI via [GenAI APIs](./genai-apis.md).

ML Kit's GenAI APIs are presumably implemented atop AI Edge runtimes (LiteRT) and the AICore platform substrate, but this is not explicitly stated on either landing page.

## Positioning

The landing page frames Google AI Edge as a "full AI edge stack" with "flexible frameworks, turnkey solutions, hardware accelerators." The pitch is reduced latency, offline capability, local data privacy, and cross-platform consistency across Android, iOS, web, and embedded.

## Supported targets

- **Platforms:** Android, iOS, Web, embedded / microcontrollers.
- **Acceleration:** CPU, GPU, NPU.
- **Authoring frameworks (for LiteRT):** JAX, Keras, PyTorch, TensorFlow.

## Brand history (sourced)

- **2024-05 (Google I/O 2024) — likely the brand's public unveiling.** Per the [I/O 2024 session transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Sachin Kotwani's framing was: "Now, we are bringing all of these technologies under a single umbrella called Google AI Edge, where you'll find all the runtimes, tools, trainings, samples, support, and documentation all in one place to make your life easier." This reads as an unveiling — TFLite (2017) and MediaPipe predate the consolidation, but the Google AI Edge brand as a unified destination appears to debut here. **Refines the wiki's prior framing** which had treated the brand as already-established before I/O 2024 — closer reading suggests I/O 2024 was the brand's public debut. (Earlier Google-internal use of the brand cannot be ruled out.)
- **2024-05 — four major launches at I/O 2024** (per [transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md)):
  1. **PyTorch beta support for TFLite** (`ai-edge-torch`, 70+ tested models, with Torch Export / PT to E / Core A10 PyTorch-native dependencies).
  2. **AI Edge Torch Generative API** (alpha; 10% of handwritten C++ performance; CPU+PyTorch at launch with GPU/quantization/MPU/Jax roadmap).
  3. **Model Explorer** ([entity page](./model-explorer.md)) public release — graph visualization tool, Python package.
  4. **Qualcomm QNN TFLite delegate** co-announced — openly available May 2024, compatible with Qualcomm silicon from prior 5 years.
  Plus: Jax support refresh, LoRA support added to MediaPipe LLM Inference (~2 months after the API's March 2024 launch), and Gemma 7B as larger-model-on-web for MediaPipe LLM Inference.
- **2024-05 — speakers and team affiliations** (per [transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md)):
  - **Aaron Karp** — "I work on Google's AI Edge platform." First explicit "Google AI Edge platform" team naming.
  - **Cormac Brick** — Principal SWE, **Core Machine Learning**. First wiki sourcing of this Google org name.
  - **Sachin Kotwani** — Group PM, "central AI and ML team thinking about machine learning, running on the edge."
  - **Google Silicon team** — first sourced via Model Explorer testimonial; team responsible for Gemini Nano's Pixel deployment.
  - Three distinct Google org names sourced from one transcript: "Google AI Edge platform" / "Core Machine Learning" / "Google Silicon team."
- **2024-05 — early-access partners** (per [transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md)): **Shopify** (Mustafa as contact; on-device background removal for product images), **Niantic**, **Adobe**.
- **2024-09-04 (LiteRT rename):** the brand becomes more visible via the rename announcement byline ("Google AI Edge team," no individual byline). Documentation migrates to `ai.google.dev/edge/...`.
- **2026-01-28 (coordinated launch event):** three brand-level products graduate/launch on the same day (LiteRT GPU/NPU production + Prompt API beta + Speech Recognition alpha).

**Implication:** the brand likely **debuted publicly at May 2024 I/O**. The Sep 2024 LiteRT rename was the second major brand event (giving the flagship runtime a name aligned with the umbrella). Prior wiki framing ("brand already active by May 2024") was directionally correct but understated — May 2024 was likely the unveiling moment.

## Key facts

- **Earliest sourced brand event:** Google I/O 2024 session in **May 2024** (per the [I/O 2024 session card](../sources/2024-05-io-google-ai-edge-session.md)).
- **Rebrand event:** TensorFlow Lite was renamed to LiteRT on **2024-09-04**. The canonical announcement is the [Google Developers Blog post](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md), authored by the **"Google AI Edge team"** (no individual byline). "LiteRT" stands for "Lite Runtime."
- **Documentation migration** at rename: `tensorflow.org/lite` → `ai.google.dev/edge/litert` as the new primary docs home.
- **Generative AI is first-class** on the brand — the landing page calls out "Generative AI tasks" as a distinct category alongside vision/text/audio.
- **Coordinated launch event 2026-01-28:** three brand-level products graduated/launched on the same day per the [Jan 2026 universal framework post](../sources/2026-01-28-litert-universal-framework-blog.md) and [release notes](../sources/2026-05-02-ml-kit-release-notes.md):
  - LiteRT GPU + NPU acceleration → production graduation (preview at Google I/O '25).
  - [Prompt API](./prompt-api.md) → Beta with cache management.
  - Speech Recognition → Alpha launch.

## Repository inventory (May 2026)

Per the [Google AI Edge GitHub organization page](../sources/2026-05-02-github-google-ai-edge-org.md) at `github.com/google-ai-edge`, the org has **12 total public repositories**, of which **10 are visible** in the listing (2 hidden — could be archived, low-priority, or pagination-related).

### Visible repos by tier (May 2026)

**Core runtime / infrastructure**

| Repo | Lang | Stars | Description |
|---|---|---|---|
| `LiteRT` | C++ | 2,317 | On-device framework for high-performance ML & GenAI deployment on edge platforms |
| `LiteRT-LM` | C++ | 4,661 | (no description) — but powers Nano on Chrome / Pixel Watch + developer LLMs |
| `ai-edge-quantizer` | Python | 129 | "AI Edge Quantizer: flexible post training quantization for LiteRT models" |

**Tooling / visualization**

| Repo | Lang | Stars | Description |
|---|---|---|---|
| `model-explorer` | JS | 1,458 | Modern model graph visualizer and debugger |
| `litert-torch` | Jupyter | 1,016 | Support PyTorch model conversion with LiteRT |
| `litert-samples` | Kotlin | 294 | (no description) |

**Apps / samples / demos**

| Repo | Lang | Stars | Description |
|---|---|---|---|
| `mediapipe` | C++ | 35,038 | Cross-platform, customizable ML solutions for live and streaming media |
| `gallery` | Kotlin | 22,477 | Showcases on-device ML/GenAI use cases ([AI Edge Gallery](./ai-edge-gallery.md)) |
| `mediapipe-samples` | Jupyter | 2,681 | (no description) |
| `mediapipe-samples-web` | TS | 17 | Examples for the MediaPipe Task APIs that can run fully inside your browser |

### Notable patterns

- **All 10 visible repos active April-May 2026** — no archived/deprecated repos visible.
- **`mediapipe` is the org's most popular repo** at 35k⭐ — consistent with this being the canonical primary MediaPipe repo (rather than just a fork or mirror), strengthening the wiki's framing of MediaPipe as part of the AI Edge brand.
- **`LiteRT-LM` is 2× the popularity of `LiteRT` main** (4.7k vs 2.3k stars). The GenAI specialization has more community attention than the classical-ML runtime.
- **No vendor delegate repos** under this org (no separate Qualcomm AI Engine Delegate or MediaTek Neuron Delegate repo). Vendor NPU integration presumably lives inside `LiteRT` itself.
- **`ai-edge-torch` absent from visible 10.** Wiki's prior sourcing (the [Mar 2026 MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md)) treated `ai-edge-torch` (stable) and `litert-torch` (early development) as distinct repos. This fetch shows `litert-torch` actively maintained at 1k⭐ — partially inconsistent with "early development." Three plausibilities: (a) `ai-edge-torch` is among the 2 hidden repos; (b) `ai-edge-torch` was renamed/merged into `litert-torch`; (c) `ai-edge-torch` lives under a different org. **Refined open question** — see [LiteRT](./litert.md) Tooling section.
- **Hidden repos caveat:** the listing shows only 10 of 12 — inventory is incomplete. The wiki should not over-claim org-completeness on this fetch alone.

## Open questions

- Is **NNAPI** formally deprecated, and on what timeline? Not mentioned on either landing page so far.
- ~~What exactly is **LiteRT-LM**?~~ **Partially resolved**: per the [Apr 2026 LiteRT overview](../sources/2026-04-21-litert-overview.md), it's the GenAI specialization of LiteRT with the `.litertlm` file format. See [LiteRT-LM](./litert-lm.md). Whether it's a separate runtime or a same-runtime/different-format split is still unclear.
- **How does ML Kit's GenAI APIs implementation actually use AI Edge underneath?** Inferred to use LiteRT + AICore but not sourced explicitly.

## See also
- [LiteRT](./litert.md)
- [LiteRT-LM](./litert-lm.md) — GenAI specialization of LiteRT.
- [MediaPipe Tasks](./mediapipe-tasks.md)
- [MediaPipe Framework](./mediapipe-framework.md)
- [Gemini Nano](./gemini-nano.md)
- [AICore](./aicore.md)
- [AI Edge Gallery](./ai-edge-gallery.md) — Play Store sample/fallback app under the AI Edge brand.
- [ML Kit](./ml-kit.md) — Android-app-developer surface that lives outside this brand.

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) — resolves ML Kit's status; treats AI Edge's MediaPipe as one of three on-device options.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — adds substantive content on LiteRT-LM, vendor NPU integration, and the LiteRT API surface.
- [TensorFlow Lite is now LiteRT (Google Developers Blog, 2024-09-04)](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) — canonical rename announcement; "Google AI Edge team" first sourced as a publisher; documentation migration `tensorflow.org/lite` → `ai.google.dev/edge/litert`.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — coordinated brand-level launch event (LiteRT production graduation + Prompt API beta + Speech Recognition alpha on the same day).
- [MediaPipe Solutions guide (ai.google.dev / Google AI Edge, 2025-09-09)](../sources/2025-09-09-mediapipe-solutions-guide.md) — four-component umbrella structure (Tasks + Models + Model Maker + Studio); 23-task catalog.
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — full org-level repo inventory (12 total, 10 visible); concrete star counts; first sourced quantization tool (`ai-edge-quantizer`); confirms `mediapipe` (35k⭐) under the org; refines `ai-edge-torch` vs `litert-torch` reading.
- [Google I/O 2024 session: "Generative AI on mobile and web with Google AI Edge" (May 2024)](../sources/2024-05-io-google-ai-edge-session.md) — earliest sourced brand event; pushes brand history back from Sep 2024 LiteRT rename to May 2024 I/O; Aaron Karp / Cormac Brick / Sachin Kotwani as speakers; Cormac Brick's "Core Machine Learning" Google org affiliation.
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — high-yield transcript: brand likely debuted at I/O 2024; four major launches (PyTorch beta, AI Edge Torch Generative API alpha, Model Explorer public release, Qualcomm QNN delegate co-announcement); three Google org names sourced ("Google AI Edge platform" via Aaron, "Core Machine Learning" via Cormac, "Google Silicon team" via Model Explorer testimonial); early-access partners (Shopify/Niantic/Adobe).
