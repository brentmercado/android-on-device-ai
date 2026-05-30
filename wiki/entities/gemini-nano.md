---
title: Gemini Nano
type: entity
created: 2026-05-01
updated: 2026-05-03
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-05-01-android-developer-ai-landing.md, sources/2026-05-01-android-developer-gemini-nano.md, sources/2026-05-01-aicore-dev-preview.md, sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-30-ml-kit-genai-overview.md, sources/2026-04-30-ml-kit-genai-summarization-android.md, sources/2026-01-28-ml-kit-genai-prompt-android.md, sources/2026-05-02-ml-kit-release-notes.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2026-04-21-litert-overview.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2026-05-02-github-google-ai-edge-gallery.md, sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md, sources/2026-05-03-mlperf-inference-mobile.md, sources/2026-05-03-mlperf-mobile-working-group.md, sources/2026-05-03-github-mlcommons-mobile-open.md, sources/2026-04-01-mlperf-inference-v6-results.md, sources/2025-09-09-mlperf-inference-v5-1-results.md, sources/2026-05-03-ai-benchmark-com.md, sources/2018-10-15-ai-benchmark-paper.md, sources/2025-11-17-gherasim-android-hw-optimization-paper.md, sources/2024-03-18-yin-llmaas-paper.md, sources/2026-02-09-xiao-mobile-llm-perf-paper.md, sources/2026-04-11-android-authority-nano-4-benchmarks.md, sources/2026-04-02-google-blog-gemma-4.md, sources/2026-04-02-android-developers-gemma-4-agentic.md]
tags: [google, model, llm, on-device, multimodal, gemini, gemini-nano, gemma, gemma-4, llmaas]
---

# Gemini Nano

Google's flagship on-device model. The [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md) calls it **"Google's most powerful, on-device model."** **Multimodal across input modalities** (text, image, audio in → text out), per the [Gemini Nano dev page](../sources/2026-05-01-android-developer-gemini-nano.md). Hosted **inside** [AICore](./aicore.md) on Android — apps don't load the model themselves.

> **Naming hazard:** "Nano Banana" is **not** a Gemini Nano variant — it is a cloud [Gemini Flash](./gemini-flash.md) image-generation capability.

## Capabilities

- **Modalities:** **text in → text out, image in → text out, audio in → text out** (per Gemini Nano dev page). Multimodal across input modalities; text-only output.
- **Image generation is not a Nano capability** — image generation lives in cloud [Imagen](./imagen.md) / Nano Banana ([Gemini Flash](./gemini-flash.md)).
- **Speech recognition is on-device via Nano**, exposed through the [GenAI APIs](./genai-apis.md) Speech Recognition surface — somewhat surprising; Nano isn't only an LLM in the narrow sense.
- **Parameter counts (first sourced May 2026):** **1.8B and 3.25B** — see [Parameter counts](#parameter-counts-per-xiao-et-al-2026) below.
- **Context length (first sourced May 2026):** **128K for Nano 4 E2B/E4B base** (per Apr 2 2026 Google Blog Gemma 4 announcement — Nano 4 is productized from Gemma 4 E2B/E4B which have 128K context window). Nano 1/2/3 context length still not disclosed.
- **Quantization, memory footprint, language coverage** — partially sourced via Gemma 4 framing (140+ languages; E2B = 4.2GB, E4B = 5.9GB memory per Apr 11 Android Authority).

## Parameter counts (per Xiao et al. 2026)

Per the [Xiao et al. Feb 2026 paper](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md), citing Google's gemini.google.com:

> "Google's Gemini Nano, specifically designed for mobile devices, comes in **1.8B and 3.25B sizes**, which have been integrated into Pixel 8 Pro and can perform text summarization and provide intelligent responses locally."

**Wiki implication:** First sourced concrete parameter counts for Gemini Nano. Wiki had this as a long-standing open question across all prior 38 sources.

**Likely correspondence:**

| Variant | Parameters (per Xiao 2026) | Wiki anchor |
|---|---|---|
| **Nano 1** | **1.8B** | Oct 2024 launch blog (Pixel 8 Pro era) |
| **Nano 2** | **3.25B** | Oct 2024 launch blog: "nearly twice the size" of Nano 1 |

Justification: "nearly twice the size" + 1.8 × ~1.8 ≈ 3.25 fits the arithmetic exactly. The 3.25B figure is also consistent with AICore's claimed memory profile (a 3.25B model at 4-bit quantization ≈ 1.6 GB weights — fits comfortably within 8 GB phone RAM alongside other apps).

**Caveats:**
- Reference [41] in Xiao et al. is Google's gemini.google.com homepage — indirect citation, not a first-party Google paper or doc the wiki has direct access to.
- Paper does not specify which Nano version maps to 1.8B vs 3.25B; correspondence above is the most natural reading.
- **nano-v3 / Gemini Nano 4 / E2B / E4B parameter counts not addressed.** The Apr 2026 Gemma 4 source describes E4B and E2B variants where "B" presumably denotes a parameter class — but absolute counts for these are not sourced.
- Filed as a third-party academic citation, not a Google-confirmed claim.

## Versions

### Naming convention

Two formats appear in sourced material:

- **"Nano N"** in the [Oct 2024 launch post](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) ("Nano 1," "Nano 2").
- **"nano-vN"** in the [Aug 2025 post](../sources/2025-08-22-latest-gemini-nano-blog.md) ("nano-v2," "nano-v3").

Same model series, different formatting. Wiki uses the formatting from whichever source is being cited.

### Nano 1 vs Nano 2 (Oct 2024 launch benchmarks)

Nano 2 was the launch model for developer experimental access (Oct 2024), described as "nearly twice the size" of Nano 1, with "capabilities that rival much larger models."

| Benchmark | Nano 1 | Nano 2 | Delta |
|---|---|---|---|
| MMLU (5-shot) | 46% | 56% | +10 pp |
| MATH (4-shot) | 14% | 23% | +9 pp |
| Paraphrasing | 44% | 90% | +46 pp |
| Smart Reply | 44% | 82% | +38 pp |

Source paper: arxiv `2312.11805` (not yet ingested).

### nano-v3 (2025-08-22 launch)

Shipped on Pixel 10 series on **2025-08-22** alongside the Pixel 10 launch. Pixel 9 Pro stays on nano-v2. First confirmed device-list expansion since the Oct 2024 Pixel 9 launch.

Throughput numbers from the Aug 2025 post (per the [source](../sources/2025-08-22-latest-gemini-nano-blog.md)):

| Metric | nano-v2 (Pixel 9 Pro) | nano-v2 (Pixel 10 Pro)* | nano-v3 (Pixel 10 Pro) |
|---|---|---|---|
| Text-to-text prefix speed | 510 tok/s | 610 tok/s | 940 tok/s |
| Image-to-text prefix speed | 510 tok/s | 610 tok/s | 940 tok/s |
| Image encoding time | 0.8 sec | 0.7 sec | 0.6 sec |

\* Benchmarking only; Pixel 10 Pros launch with nano-v3.

nano-v3 vs nano-v2 on Pixel 10 Pro: **~84% throughput gain** (510 → 940 tok/s), **~25% faster image encoding** (0.8 → 0.6 s).

> Note: the table above shows **prefix (input prefill) speed**. The [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md) gives the **output decode speed** for nano-v2 on Pixel 9 Pro: **11 tok/s**. Decode is the relevant number for generation latency; prefill is what's relevant for first-token latency given a given input. The 510 tok/s and 11 tok/s numbers describe different phases of the same inference on the same device. No decode numbers are sourced for Pixel 10 Pro / nano-v3 yet.

### Concurrent preview / stable

The [AICore Developer Preview](./aicore-developer-preview.md) source describes a model picker inside the AICore app distinguishing a "preview version of Gemini Nano" from the "stable model" — i.e. multiple builds exist concurrently. As of the May 2026 ingest, **the mapping between today's preview/stable channels and named versions (nano-v3, possible nano-v4) is not directly sourced.** Most natural reading: stable today = nano-v3 (per the Aug 2025 launch); preview = whatever's next.

### Gemini Nano 4 (in AICore Developer Preview as of April 11, 2026)

The [Apr 2 2026 Gemma 4 announcement (Android Developers Blog)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) forecast **Gemini Nano 4 shipping "later this year" (2026)** as the productized form of Gemma 4. **9 days later, per [Android Authority's Apr 11 2026 benchmarks article](../sources/2026-04-11-android-authority-nano-4-benchmarks.md), Nano 4 was already real and benchmarkable in the [AICore Developer Preview](./aicore-developer-preview.md) on Pixel 10 Pro XL.** Tightens Apr 2 → Apr 11 launch arc to 9 days. Forward-compatibility claim from Apr 2: code written against the AICore Developer Preview's Gemma 4 "will automatically work on Gemini Nano 4-enabled devices."

#### Three-tier model-family pipeline (first sourced end-to-end via Apr 2 Google Blog)

Per the [Apr 2 2026 Google Blog Gemma 4 announcement](../sources/2026-04-02-google-blog-gemma-4.md) (DeepMind, distinct from same-day Android Developers Blog post): **Gemma 4 is "built from the same world-class research and technology as Gemini 3."** Combined with the existing Gemma N → Gemini Nano N pattern, the wiki now has the full pipeline sourced end-to-end:

```
Gemini 3 (closed cloud research, DeepMind)
    ↓ open-weights distillation
Gemma 4 (Apache 2.0 open weights, DeepMind)
    ↓ on-device productization
Gemini Nano 4 Fast / Full (closed productized on-device, AICore)
```

**First wiki sourcing of the cloud-research → open-weights → on-device-productization three-tier pipeline.** Implies Google uses Gemma as a "research distillation" of cloud Gemini that then gets productized as Nano. See the new [Gemma entity page](./gemma.md) for the consolidated Gemma family content.

Gemma 4 / Nano 4 capability claims (from the Apr 2 source, reaffirmed Apr 11):

- **Reasoning** — chain-of-thought, conditional statements.
- **Math** — improved arithmetic.
- **Time understanding** — calendars, reminders, alarms.
- **Image understanding** — OCR, chart understanding, handwriting.
- **Multimodal** — text, image, audio.
- **Languages** — 140+.
- **Performance** — "up to 4× faster than previous versions" (Apr 2). **Refined Apr 11:** "up to 60% less battery" applies specifically **when running on the TPU** (not generic).

#### Two-tier Nano 4 strategy: Fast vs Full (first sourcing)

Per [Android Authority Apr 11 2026](../sources/2026-04-11-android-authority-nano-4-benchmarks.md), Nano 4 ships as **two distinct variants**, not a single model:

| Nano 4 variant | Optimization | Throughput (Pixel 10 Pro XL, Tensor G5 TPU) |
|---|---|---|
| **Nano 4 Fast** | Throughput | **19.14 tok/s avg** (~2× Nano 3) |
| **Nano 4 Full** | Accuracy | **5.3 tok/s avg** (lower than Nano 3, but higher accuracy on logic/math) |
| (baseline) Nano 3 | — | 9.6 tok/s avg |

**Notable architectural shift:** Prior generations (Nano 1 → 2 → 3) followed single-line scaling. Nano 4 splits into a **speed-vs-quality two-tier strategy**.

**Likely correspondence to Gemma 4 variants** (article doesn't state explicitly):
- **Nano 4 Fast ↔ Gemma 4 E2B** (smaller, faster — matches Apr 2's "E2B is 3× faster than E4B")
- **Nano 4 Full ↔ Gemma 4 E4B** (larger, more accurate — matches Apr 2's "E4B has higher reasoning power")

#### Gemma 4 parameter counts and memory (FIRST SOURCING)

Per [Android Authority Apr 11 2026](../sources/2026-04-11-android-authority-nano-4-benchmarks.md):

| Variant | Parameters | Memory |
|---|---|---|
| **Gemma 4 E2B** | **~2 billion** | **4.2 GB** |
| **Gemma 4 E4B** | **~4 billion** | **5.9 GB** |

**Resolves Apr 2 source's "B" suffix open question — confirms "B" = billion parameters.** Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md): **"E" = "Effective parameters."** Full Gemma 4 lineup is 4 variants (E2B + E4B + 26B MoE + 31B Dense) — see [Gemma entity](./gemma.md) for the full table. **Wiki's first sourcing of MoE (Mixture of Experts) for Gemma family.** On-device Nano 4 productizations only inherit from E2B and E4B (the edge-tier variants); the 26B MoE and 31B Dense Gemma 4 variants are datacenter/cloud only.

#### Context window (FIRST SOURCING via Apr 2 Google Blog)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md), Gemma 4 edge variants (E2B/E4B) have **128K context window**; cloud variants (26B MoE / 31B Dense) up to **256K**. **Wiki's first sourcing of context window for any Google on-device LLM** (resolves a long-standing open question across all prior 39 sources). **Likely Nano 4 Fast/Full inherit 128K from Gemma 4 E2B/E4B base** (productization typically preserves architectural specs). Caveat: inferred — Google has not directly stated Nano 4 context length, only Gemma 4 edge-tier context length.

#### Function calling, structured JSON, system instructions are BASE capabilities (refines Apr 11 framing)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md), Gemma 4 has **"native support for function-calling, structured JSON output, and native system instructions"** as **BASE CAPABILITIES** — already shipped in the open Gemma 4 weights. **Refines Apr 11 Android Authority framing** that listed function calling / structured outputs / system prompts as Nano 4 "upcoming features." The "upcoming" framing in Android Authority likely referred to AICore Developer Preview rollout schedule for these features in the Android-developer API surface, not the model capabilities themselves. Nano 4 Fast/Full inherit these by virtue of being Gemma 4 productizations.

#### Multimodal expanded: video + native audio (per Apr 2 Google Blog)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md):

- **All Gemma 4 models natively process video AND images** at "variable resolutions" — wiki's prior framing was image-input-only; **video processing is new**.
- **E2B and E4B feature "native audio input for speech recognition and understanding"** — first sourced explicit native speech in on-device Gemma base model. Implies Nano 4 (= Gemma 4 productized) has native speech baked into the base model — wiki's existing Speech Recognition GenAI API may now be a Nano-feature wrapper rather than a distinct model.
- Excellence in **OCR and chart understanding**.

Combined with [Xiao et al. Feb 2026 Nano 1 / Nano 2 parameter sourcing](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md), the cross-generation parameter scaling pattern emerges:

| Generation | Parameters | Notes |
|---|---|---|
| Nano 1 | 1.8B | Per Xiao 2026 citing Google |
| Nano 2 | 3.25B | Per Xiao 2026 citing Google |
| Nano 4 Fast | ~2B | Per Android Authority Apr 11 (likely = Gemma 4 E2B) |
| Nano 4 Full | ~4B | Per Android Authority Apr 11 (likely = Gemma 4 E4B) |

**Pattern: Google's Nano parameter range stayed in 1.8 - 4B band across 4 generations. Google has stopped strict upscaling and moved to a two-tier (speed-vs-quality) split for Nano 4.**

Caveat: Both sources are third-party (academic + tech press), not Google-confirmed. nano-v3 / Nano 3 absolute parameter count still unsourced.

#### Verbosity / time-to-completion finding

Per Android Authority's testing on Pixel 10 Pro XL: **Nano 4 Fast is "more verbose" — produces 50% more text or double for same queries.** Practical implication: **wall-clock time-to-completion can be slower than Nano 3 despite 2× tok/s decode rate.**

**Important caveat for the wiki's existing throughput-as-metric framing:** higher tokens/sec doesn't always equal faster perceived response. User UX depends on both throughput AND output length. Vendor / Google metrics like "up to 4× faster" measure throughput, not user wall-clock latency.

#### Upcoming features (per Apr 11 article)

- **Tool calling** — implied via FunctionGemma 270m in May 2026 Gallery README; explicit for Nano 4 here
- **Structured outputs** — first wiki sourcing for Nano 4
- **System prompts** — first wiki sourcing for Nano 4
- **Thinking mode** — **first wiki sourcing of "thinking mode" for Nano**. Chain-of-thought reasoning capability. Aligns with broader industry trend (DeepSeek-R1 reasoning model in MLPerf v5.1 Sept 2025).

## Relationship to Gemma

Per the [Apr 2026 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md), **Gemma is the open-weights / preview lineage; Gemini Nano is the productized closed/on-device form.** Specifically:

- **Gemma 4** open models are made available in the [AICore Developer Preview](./aicore-developer-preview.md) for developer testing.
- **Gemini Nano 4** is announced as the production form of those models, shipping "later this year" (2026).

Wiki implication: Gemma N → Gemini Nano N appears to be the productization pipeline. Whether prior Gemma versions (Gemma 2, Gemma 3) had analogous Nano counterparts is not directly sourced.

### Sourced Gemma family members (May 2026)

Multiple Gemma variants are now sourced as runnable on-device via [LiteRT-LM](./litert-lm.md) (and historically the deprecated MediaPipe LLM Inference API):

| Gemma variant | Notes | Source |
|---|---|---|
| **Gemma-2 2B** | Mid-size open-weight | [MediaPipe LLM Inference (2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) |
| **Gemma-3** | Open-weight family (Jan 2026 source); 1B variant specifically named in Mar 2026 source | [Jan 2026](../sources/2026-01-28-litert-universal-framework-blog.md), [Mar 2026](../sources/2026-03-31-mediapipe-llm-inference.md) |
| **Gemma-3 1B** | Smallest Gemma 3 variant, on-device-friendly | [Mar 2026](../sources/2026-03-31-mediapipe-llm-inference.md) |
| **Gemma-3n E2B / E4B** | **Multimodal** (text + image + audio input). E2B/E4B nomenclature parallels Gemma 4's E2B/E4B. | [Mar 2026](../sources/2026-03-31-mediapipe-llm-inference.md) |
| **Gemma 4 (E2B / E4B)** | Forecast → Gemini Nano 4 in 2026 | [Apr 2026](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) |
| **EmbeddingGemma** | Sample referenced in LiteRT semantic-similarity sample; first-class Gemma variant for embeddings | [Apr 2026](../sources/2026-04-21-litert-overview.md) |
| **FunctionGemma 270m** | **270M-parameter** Gemma fine-tune for action / tool-calling tasks. Used by [AI Edge Gallery](./ai-edge-gallery.md)'s Mobile Actions and Tiny Garden features. First wiki sourcing of FunctionGemma. | [May 2026 Gallery README](../sources/2026-05-02-github-google-ai-edge-gallery.md) |
| **Gemma 7B** | Larger-model-on-web announcement at I/O 2024 ("Our latest release enables larger models like Gemma 7B"). | [May 2024 I/O transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md) |
| **TinyLlama** | Used in I/O 2024 AI Edge Torch Generative API demo for paraphrasing. Compact LLM family (non-Google). | [May 2024 I/O transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md) |

The Gemma family is broader and more multimodal-aware than the wiki had it — Gemma-3n is a multimodal-input subfamily distinct from the text-only Gemma-3 1B/2 2B sizes. Gemma 4 (forecast → Nano 4) reuses the E2B/E4B nomenclature from Gemma-3n, suggesting a consolidated naming convention going forward. **FunctionGemma 270m** (May 2026) is a task-specific fine-tune at a much smaller scale than the standard Gemma sizes (270M parameters vs the 1B / 2B / E2B / E4B size classes), implying Gemma is also being fine-tuned at sub-billion-parameter scales for very specific application contexts (here: action/tool-calling).

## Installed base (FIRST SOURCING)

Per the [Apr 2 2026 "Gemma 4: a new standard for local agentic intelligence" Android Developers Blog post](../sources/2026-04-02-android-developers-gemma-4-agentic.md) by **Matthew McCullough** (VP Product Management, Android Development):

> "Gemini Nano previously available on **140+ million devices**."

**Wiki implication:** First sourced concrete Gemini Nano installed-base metric across all 41 prior sources. Past-tense framing ("previously available") implies cumulative installed base across **Nano 1 + Nano 2 + Nano 3** generations PRIOR to Nano 4 launch (Apr 2026).

For context: Pixel installed base is historically ~50-70M, so the bulk of 140M+ Nano devices is non-Pixel OEMs (Samsung Galaxy S25/S26/Z Fold7, OnePlus, Xiaomi, vivo, OPPO, Honor, Motorola, iQOO, POCO, realme — per the 13-OEM list in the [Apr 2026 ML Kit GenAI hub](../sources/2026-04-30-ml-kit-genai-overview.md)). **140M+ ≈ 5% of Android global installed base** — significant penetration, broader than Pixel-only.

**Reinforces [AICore](./aicore.md) deployment scale.** AICore is the substrate for those 140M+ Nano deployments on Android phones.

## Production use cases (sourced)

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), Sa-ryong Kang enumerates Pixel features and Google products powered by Gemini Nano (May 2025):

### Google product integrations

- **Recorder** (Aug 2024) — voice/transcript summarization. Already wiki-sourced.
- **Talkback** (Sep 2024) — multimodal image descriptions. Already wiki-sourced.
- **Messages** (May 2025) — summarization, rewriting, image description. **NEW to wiki.**
- **GBoard** (May 2025) — same. **NEW to wiki.**
- **Google Home Status widget** (May 2025) — Nano analyzes device status, camera, events, activity logs → "simple summary report." **First sourced cost-savings framing:** "Google Home engineers found that Gemini Nano is excellent for handling specialized tasks and saving on server costs." NEW to wiki.

### Pixel-specific features (sourced May 2025)

All NEW to wiki:

- **Weather app** — "personalized forecast summary."
- **On-device scam detection** in Messages and Phone — privacy-preserving security feature.
- **Pixel Screenshots app** — analyzes screenshots to suggest actions: "navigating to an address... query information like package tracking number or a Wi-Fi password."
- **Phone by Google** — call transcription + summarization + "creates action items or appointments on your calendar."

### Third-party production users

- **Envision** (May 2025) — visually-impaired-assistance app; uses GenAI summarization API for captured documents. Per Sa-ryong: "Built out this new gen AI powered feature in **just a couple of hours**." First sourced developer-effort metric.
- **Kakao Mobility / KakaoT** (May 2025) — Korean rideshare/delivery app; uses Prompt API for chat-message entity extraction. See [Prompt API](./prompt-api.md) for the full case study, including hybrid AI routing pattern with Gemini Flash cloud fallback. **40 seconds saved per delivery order.**

## Operational characteristics

- **First-inference latency: ~1 minute** (model initialization). Subsequent inferences faster; each response carries a `total inference time in milliseconds` field.
- **Models are "relatively large"** — Wi-Fi required for download. (Confirms the size pressure that motivates [Play for On-Device AI](./play-for-on-device-ai.md), though Nano itself doesn't use that distribution path.)
- **Production quota is runtime-enforced** at the AICore layer — see [AICore](./aicore.md) for the BUSY-error and Pixel-only bypass details.

## How an Android app invokes Nano

The canonical Android-developer path **today** is the **six [GenAI APIs](./genai-apis.md) in [ML Kit](./ml-kit.md)**: Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition. ML Kit GenAI APIs sit on top of [AICore](./aicore.md), which hosts Nano in a sandboxed Android service.

```
App → ML Kit GenAI APIs → AICore (system service) → Gemini Nano
```

Apps do **not** load the model themselves. AICore manages it.

**Historically (Oct 2024 launch),** the developer-facing SDK was named **[AI Edge SDK](./ai-edge-sdk.md)** with Gradle artifact `com.google.ai.edge.aicore:aicore:0.0.1-exp01` and method `generativeModel.generateContent()`. The relationship between the AI Edge SDK and today's GenAI APIs in ML Kit is unresolved — see the [AI Edge SDK page](./ai-edge-sdk.md) for the lineage discussion.

## Distribution surfaces (multi-surface)

Per the [Jan 2026 LiteRT Universal Framework post](../sources/2026-01-28-litert-universal-framework-blog.md), Gemini Nano is deployed through different runtimes depending on the Google product / surface:

| Surface | Runtime | Notes |
|---|---|---|
| **Android phones** | [AICore](./aicore.md) | Platform-managed substrate. App developers call via [GenAI APIs](./genai-apis.md) in [ML Kit](./ml-kit.md). Distribution + updates via PCS. |
| **Chrome (web)** | [LiteRT-LM](./litert-lm.md) | Per Jan 2026 source: "battle-tested infrastructure powering Gemini Nano deployment across Google products, including Chrome and Pixel Watch." |
| **Pixel Watch** | [LiteRT-LM](./litert-lm.md) | Per Jan 2026 source. |
| **Other Google products** | LiteRT-LM (per "across Google products" framing) — exact list unspecified | |

**AICore is not the universal Nano runtime.** It's specifically the Android-phone Nano substrate. LiteRT-LM serves the equivalent role on non-phone Google surfaces (Chrome, Pixel Watch). Both are runtime infrastructure for the same underlying Gemini Nano model.

### Android-specific distribution details

- **AICore manages distribution and updates** of Nano on Android phones. Apps do not bundle the model.
- **Model downloads route through [Private Compute Services](./private-compute-services.md)** — the open-source companion APK that brokers AICore's internet access per [Private Compute Core](./private-compute-core.md) principles.

This means [Play for On-Device AI](./play-for-on-device-ai.md) is **not** the distribution mechanism for Nano — it's for app-specific custom models. Nano is platform-managed.

## Privacy & safety properties

Per the Gemini Nano dev page:

- **Request isolation:** "AICore is built to isolate each request and doesn't store any record of the input data or the resulting outputs after processing them to protect user privacy."
- **Built-in safety filters:** the AICore architecture diagram shows input and output safety-signal processing.
- **Developer responsibility:** "Developers are solely responsible for the safety of their API client and their app's user experience." Google ships safety filters; final responsibility is on the developer.
- **Legal:** ML Kit GenAI APIs are governed by separate Additional Terms of Service (`developers.google.com/ml-kit/genai-terms`).

## Shipped uses (per the Android dev landing page)

- **Recorder (Pixel)** — Aug 2024 — voice/transcript summarization on-device.
- **TalkBack** — Sep 2024 — accessibility, image descriptions for low-vision users (consistent with the multimodal claim).
- **Firebase AI showcase** — Oct 2024 — broader showcase of apps using Google AI on Android (cloud, not Nano specifically).
- **Envision** — May 2025 — summarization with the new GenAI APIs.

(Referenced as blog posts; not yet ingested as standalone sources.)

## Key facts

- **Model class:** on-device, multimodal LLM (text/image/audio in, text out).
- **API surface:** six [GenAI APIs](./genai-apis.md) in [ML Kit](./ml-kit.md).
- **Hosting:** runs inside [AICore](./aicore.md) (Android system service); not loaded by apps.
- **Distribution:** AICore-managed; downloads via [Private Compute Services](./private-compute-services.md).
- **Cross-Google-surface:** also available in Chrome via Chrome built-in AI APIs.

## Devices (sourced)

The [ML Kit GenAI hub](../sources/2026-04-30-ml-kit-genai-overview.md) (Apr 2026) is the canonical source for current per-API device support — see [GenAI APIs → Device support](./genai-apis.md#device-support-apr-2026--canonical) for the full per-API breakdown. **Pixel-exclusive sourced state ends with that page**; 13 OEMs run the feature APIs as of Apr 2026.

Summary by category:

| Pixel devices | Status |
|---|---|
| Pixel 8 Pro | Ran Nano internally for Google apps (Recorder Aug 2024, TalkBack Sep 2024). **No source** confirms developer access on Pixel 8 Pro. |
| Pixel 9 series | First developer-supported devices at the Oct 2024 experimental-access launch. |
| Pixel 9 Pro | Aug 2025 source: still on nano-v2. |
| Pixel 10 series | Launched 2025-08-22 with **nano-v3** preinstalled. |
| Pixel 10 Pro | Aug 2025 source: ships with nano-v3. Speech Recognition Advanced is Pixel 10-only. |

| Non-Google manufacturers (per Apr 2026 hub) | Notable named devices |
|---|---|
| Samsung | Galaxy S25, Galaxy S26, Galaxy Z Fold7 |
| OnePlus | Including OnePlus 15 (nano-v3 cohort) |
| OPPO, vivo (X200 series), Xiaomi, Honor (Magic 8 Pro), Motorola, iQOO, POCO, realme | brands listed; specific devices sparser |

**Chip-vendor support sourced from May 2025 launch.** The [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md) names "MediaTek Dimensity, Qualcomm Snapdragon, and Google Tensor platforms" as supported accelerators — multi-vendor support was already in place at the ML Kit GenAI APIs launch. The Apr 2026 [Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) reaffirms the same vendor list.

> **Performance numbers are vendor-controlled, not neutral cross-vendor.** Per the [May 2026 MLPerf Mobile page](../sources/2026-05-03-mlperf-inference-mobile.md), MLPerf Inference: Mobile v5.0 (the industry-standard cross-vendor mobile inference benchmark from MLCommons) **does NOT include public LLM workloads**. Stable Diffusion 1.5 (text-to-image) is the only generative AI workload in v5.0. Wiki's existing Nano throughput numbers (e.g., Pixel 9 Pro 510 tok/s prefill, 11 tok/s decode from the May 2025 launch blog; nano-v3 vs nano-v2 ~84% gain on Pixel 10 Pro from the Aug 2025 blog) are all from Google-controlled benchmarks. There is **no neutral cross-vendor benchmark for mobile LLM inference** as of v5.0 — meaning Tensor G-series vs Snapdragon NPU vs Dimensity APU vs Exynos NPU LLM-throughput comparisons cannot be sourced at industry-standard level.
>
> **However:** Per the [`mlcommons/mobile_open` repo (May 2026 fetch)](../sources/2026-05-03-github-mlcommons-mobile-open.md), the upstream repo has a top-level **`llm/` directory** alongside the existing `language/bert/` and `vision/` directories. **Implies active LLM-benchmark development at the repo level**, even though no public Mobile v5.0 LLM workloads exist. Whether this represents a Mobile-roadmap item, preview workloads, or scaffolding is not directly sourced — directory contents weren't extracted in the May 2026 fetch.
>
> **Important scope distinction (per the [Apr 2026 MLPerf Inference v6.0 announcement](../sources/2026-04-01-mlperf-inference-v6-results.md) and [Sept 2025 v5.1 announcement](../sources/2025-09-09-mlperf-inference-v5-1-results.md)):** **MLPerf Inference is the broad benchmark suite** with sub-tracks (datacenter / edge / mobile / tiny). **Both v5.1 (Sept 2025) and v6.0 (Apr 2026) broad rounds include LLM workloads** — Llama 2 70B (continued; 24 v5.1 submitters; ~50% YoY improvement), Llama 3.1 8B (new in v5.1; 128K context; replaces older GPT-J), DeepSeek-R1 (new in v5.1; reasoning model with speculative decoding), Whisper Large V3 (new in v5.1; speech-to-text), GPT-OSS 120B (new in v6.0). **All are datacenter/edge category — NOT Mobile sub-track.** MLPerf Mobile v5.0 remains the latest visible Mobile-track version with no public LLM workloads. The two tracks are on different cadences: MLPerf Inference broad cycles every ~6 months (v5.0 → v5.1 → v6.0 all 6 months apart); MLPerf Mobile cycle is independent. **No mobile vendors submitted to MLPerf Inference v5.1 or v6.0** — Qualcomm, MediaTek, Samsung, Apple, Arm all absent from both broad rounds, presumably reserving submissions for MLPerf Mobile.
>
> **Industry-trend datapoint:** the Sept 2025 v5.1 announcement reports best Llama 2 70B scenarios "improved by as much as 50% over the best system in v5.0 release just six months ago" — first sourced concrete year-over-year datacenter LLM gain. Wiki's existing per-vendor on-device numbers (Pixel 9 Pro 11 tok/s decode, etc.) are vendor-controlled snapshots; the 50% YoY datacenter trend is industry-wide neutral context.
>
> Per the [MLPerf Mobile working group page](../sources/2026-05-03-mlperf-mobile-working-group.md), the working group is **co-chaired by MediaTek and Samsung** (not Google) and the MLPerf Mobile app is **publicly downloadable from Google Play Store since 2025-07-10** — meaning Pixel devices with Nano can be benchmarked on the available v5.0 workloads (vision, Mobile-BERT, Stable Diffusion 1.5) but not on LLM inference specifically.

**Specific Tensor chip SKU sourced from I/O 2024 (May 2024).** Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Sachin: "our **third generation Google Tensor G3 chip on the Pixel 8 and Pixel 8 Pro**, which is powerful enough to run Gemini Nano fully on the device." **First wiki sourcing of:**
- **Tensor G3** chip name (specific SKU vs the generic "Tensor" family).
- **Pixel 8** running Nano (in addition to Pixel 8 Pro). Wiki had Pixel 8 Pro only previously.

**Predecessor lineage: [Pixel Visual Core](./pixel-visual-core.md) (Pixel 2, late 2017).** Per the [Ignatov et al. 2018 paper](../sources/2018-10-15-ai-benchmark-paper.md), Google's first dedicated mobile AI chip was the Pixel Visual Core in Pixel 2 — developed in collaboration with Intel, 1 Cortex-A53 + 8 custom IPU cores, up to 3.2 TFLOPS. **Notably NOT exposed to developers** (no SDK, no NNAPI drivers); Google-internal use only (HDR+ image processing). Tensor G-series (Tensor G3+ from 2024) reverses that strategy — developer-accessible via AICore + ML Kit GenAI APIs.

**Tensor G4 first sourced via [AI-Benchmark.com (May 2026)](../sources/2026-05-03-ai-benchmark-com.md)** as the chip in Pixel 9 Pro. Per the AI-Benchmark cross-vendor rankings (Honor Magic8 Pro with Snapdragon 8 Elite Gen 5: 24,555; vivo X300 Pro with Dimensity 9500: 22,633; Pixel 9 Pro with Tensor G4: 1,172), Tensor G4 scores ~20× lower than Snapdragon 8 Elite Gen 5 on AI-Benchmark vision workloads (face recognition + image classification + image enhancement).

> **Methodology caveat:** AI-Benchmark's specific runtime / delegate use is not visible on the homepage. Tensor G4's low score may reflect (a) real performance gap, (b) AI-Benchmark methodology that disadvantages Tensor (e.g., not using AICore-optimized paths or Google's TFLite GPU/NPU delegates), or (c) configuration. **Wiki records the score factually but does NOT assert "Tensor G4 is 20× slower on AI"** — runtime configuration is unknown. Google's own Pixel 9 Pro Nano numbers (510 tok/s prefill, 11 tok/s decode for Nano per [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md)) are LLM-specific and may exercise different accelerator paths than AI-Benchmark's vision workloads.

**Many other wiki-new chip SKUs and devices sourced from AI-Benchmark:** Snapdragon 8 Elite Gen 5, Snapdragon 8 Elite, MediaTek Dimensity 9500 / 9400+ / 9400, Apple A19 Pro / A18 Pro / A17 Pro, plus specific OEM devices Honor Magic8 Pro, vivo X300 Pro, Oppo Find X9 Pro, Asus ROG Phone 9, iPhone 17 Pro / 16 Pro.

**Snapdragon 8 Gen 2 detail (per [Gherasim & García Sánchez Nov 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md)):** Tested on Samsung Galaxy Tab S9. SoC SM8550-AC has Kryo CPU (8 cores: 3× Cortex-A510 @ 2.016GHz + 2× Cortex-A710 @ 2.803GHz + 2× Cortex-A715 @ 2.803GHz + 1× Cortex-X3 @ 3.36GHz, asymmetric big.LITTLE), **Adreno 740** GPU (12 Shader Processors @ 719 MHz), and **Hexagon Processor** NPU using **Micro Tile Inferencing** (partitions AI model layers, dispatches tensor/scalar/vector operations to dedicated execution units with shared internal memory). Fills wiki gap between older Snapdragons (845/835/820 from 2018) and newer (8 Elite / 8 Elite Gen 5 from 2026 AI-Benchmark). Concrete benchmark: ResNet50 INT8 on Hexagon NPU at ~120× speed-up vs CPU single-thread baseline. **Notable on-device-NPU technical limitation sourced:** Dynamic Quantization (DYN) **fails on Hexagon NPU** due to lack of native support for runtime data type conversion — costly NPU↔CPU casting overhead negates speed gains. NPU is "optimized for acceleration using data pre-calculated ahead of time, not for operations computed at runtime."

**Snapdragon 8 Gen 3 detail (per [Yin et al. March 2024 LLMaaS paper](../sources/2024-03-18-yin-llmaas-paper.md)):** Tested on **MI14 / Xiaomi 14** smartphone (8GB RAM, UFS 4.0, **Hexagon 8 Gen 3 NPU**). Fills the wiki gap between Snapdragon 8 Gen 2 (Gherasim Nov 2025) and Snapdragon 8 Elite Gen 5 (AI-Benchmark May 2026). **Vendor LLM-throughput claim:** Per Qualcomm's product brief, Snapdragon 8 Gen 3 NPU is "meticulously designed with generative AI in mind, capable of executing LLM at **20 tokens/second**." First sourced Qualcomm-side LLM throughput claim — adjacent to Google's existing Pixel-side claims (Pixel 9 Pro Tensor G4: 11 tok/s decode, 510 tok/s prefill from May 2025 launch blog). Methodology not specified (which model, which precision); treat as headline vendor figure.

### Concrete on-device LLM context memory data (Yin et al. 2024)

The Yin et al. 2024 paper provides wiki's first concrete sourced data on the actual memory footprint and recompute cost of running 7B-class LLMs on a current-gen Android device. **Measured on MI14 / Snapdragon 8 Gen 3 with llama.cpp:**

| Model | Weights | Activation buffers | Context memory | Context window |
|---|---|---|---|---|
| Llama2-7B (4-bit GPTQ) | 3.92 GB | 0.03 GB | **2.02 GB** | 4k |
| OPT-7B | 3.81 GB | 0.04 GB | **1.02 GB** | 2k |

**Key operational metrics:**
- **Loading 4-bit Llama2-7B from disk:** 4.76 seconds (≈ time to generate 95 tokens)
- **Recomputing Llama2-7B 4k context from prompt:** **22.92 seconds + 94.57 J energy** (≈ 1 minute YouTube playback)
- **Decoding a single token:** 0.05 seconds

**Wiki implications for Nano:**
- **Why per-app LLMs are infeasible on current Android:** A 7B model's context alone is ~50% of model weights. Multiple per-app LLMs would blow up 8GB RAM. This is the architectural rationale for the [LLMaaS](../concepts/llmaas.md) paradigm and AICore's shared-LLM design.
- **Why KV cache persistence matters:** Recomputing a long context costs ~23 seconds + non-trivial battery. Without persistence, every multi-turn invocation pays this cost.
- **Sets a lower bound on Nano memory:** Paper measures Llama2-7B specifically; Nano's parameter count is undisclosed, but if Nano is in the 4-7B range, similar memory dynamics apply.

### LLM quantization techniques sourced

The Yin et al. 2024 paper introduces several quantization first-sourcings to the wiki:

- **GPTQ** (Frantar et al. 2023) — post-training weight-only quantization for generative LLMs. Used in the paper for 4-bit Llama2-7B weights.
- **SmoothQuant** (Xiao et al. 2023) — "state-of-the-art LLM activation quantization" technique.
- **1-bit quantization** — references BitNet b1.58 ("The Era of 1-bit LLMs"). Lowest-precision quantization in wiki to date.

These are research-side techniques, not specifically Nano-deployed. But they bound the on-device LLM quantization design space. Nano's actual quantization scheme is not directly sourced.

### Other model first sourcings (Yin et al. 2024)

The paper introduces these models to the wiki:

- **Llama2-7B** — Meta's 7B LLM, 4-bit GPTQ in test.
- **OPT-7B / OPT-6.7B** — Meta Open Pretrained Transformer; first wiki sourcing of OPT family.
- **Falcon-1B** — TII Abu Dhabi 1B-parameter compact LLM; first wiki sourcing of Falcon family.
- **Original Gemma-2B** — Google's compact 2B-parameter LLM (Feb 2024 release era). Wiki had Gemma-2 2B (mid-size open-weight from Mar 2026) but not the original 2B from Feb 2024 era.

These appear in the paper's discussion of compact-LLM viability for on-device deployment, not as Nano variants.

### Cross-vendor on-device LLM throughput context (Xiao et al. 2026)

Per the [Xiao et al. Feb 2026 paper](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md), the most comprehensive cross-vendor LLM benchmark in the wiki to date — 7 devices × 4 SoC vendors × 6 LLMs × 2 frameworks (llama.cpp, MLC LLM) × 7 quantization schemes. **Wiki's first non-Google cross-vendor LLM throughput numbers.** Llama2-7B 4-bit, llama.cpp CPU, 64-token prompt + 128-token generation:

| Device | Prefill tok/s | Decode tok/s |
|---|---|---|
| iPad Pro M1 | 20.2 | **10.3** |
| Vivo Pad 3 Pro (Dimensity 9300) | 13.2 | 9.3 |
| Xiaomi 14 Pro (SD8G3) | 11.5 | 7.5 |
| Xiaomi Pad 6 Pro (SD8+G1) | 7.0 | 3.4 |
| Huawei Matepad 12.6 Pro (Kirin 9000E) | 6.9 | 4.5 |
| Huawei Matepad 11 Pro (SD870) | 5.4 | 2.5 |
| Huawei Nova 7 (Kirin 985) | 5.6 | 3.0 |

**Wiki implications for Nano context:**

- **Cross-corroborates Yin et al. 2024** for Snapdragon 8 Gen 3 LLM throughput. Yin: ~7 tok/s decode for Llama2-7B 4-bit on MI14 / SD8G3. Xiao: 7.5 tok/s decode for Llama2-7B Q4 on Xiaomi 14 Pro / SD8G3. Independent confirmation.
- **Apple silicon vs Android silicon for the first time.** Wiki had no direct Apple-vs-Android LLM comparisons. Apple M1 (laptop-grade) ~10 tok/s decode for Llama2-7B; Armv8-A non-Apple devices (Cortex-A76/A77) only 2-4 tok/s decode. **Armv9-A Cortex-X4 with smmla / sdot specialized instructions closes the gap.**
- **Empirical case for [LLMaaS](../concepts/llmaas.md):** A developer shipping their own 7B LLM via llama.cpp gets 2-4 tok/s decode on most Android phones. LLMaaS via AICore + Nano gets 11 tok/s decode on Pixel 9 Pro (per May 2025 launch blog). **The shared-LLM efficiency thesis holds empirically** — LLMaaS-served Nano is ~3-5× faster than developer-shipped 7B alternatives on equivalent silicon.
- **Mali "better hardware, worse software":** Mali-G720 Immortalis MP12 has 1.5× theoretical FP16 throughput vs Adreno 750 (6456 vs 4314 GFLOPS) but achieves only ~3% ALU utilization on LLM prefill — generic OpenCL kernels mismatched with Mali architecture. Apple M1 GPU achieves 92% ALU utilization (~8× over Adreno 750).
- **Hybrid CPU+GPU within-device inference recommendation** (paper's headline architectural finding): GPU for prefill (compute-bound), CPU for decode (memory-bound). Distinct from wiki's existing on-device + cloud hybrid (Kakao Mobility — Nano + Gemini Flash). Concept-page candidate; flag, don't file yet.
- **HuggingFace model paths first sourced:** `meta-llama/Llama-3.2-1B-Instruct`, `meta-llama/Llama-3.2-3B-Instruct`, `Qwen/Qwen3-1.7B`, `Qwen/Qwen3-4B-Instruct-2507`, `google/gemma-3-1b-it`, `meta-llama/Llama-2-7b-chat-hf`. First wiki sourcing of HF model paths for on-device LLMs.

### Wiki-new model families (Xiao et al. 2026)

The paper introduces these to the wiki:

- **Llama 3.2 family** (1.23B / 3.21B / 7B Instruct variants) — Meta's Sept 2024 release. First wiki sourcing of Llama 3.2 family (wiki had Llama 3.1 8B from MLPerf v5.1 sourcing).
- **Qwen3 family** (1.7B / 4B Instruct-2507) — Alibaba's May 2025 release. First wiki sourcing of Qwen family.
- **Mistral-7B** — Mistral AI's 7B compact LLM. First wiki sourcing of Mistral family (CLAUDE.md scope item, was zero-sourced before).
- **Phi-3 mini (3.8B) and Phi-3 small (7B)** — Microsoft. First wiki sourcing of specific Phi-3 variants (CLAUDE.md scope item).

**Qwen3-1.7B beats Llama2-7B by ~15% on MMLU** despite ~4× fewer parameters — wiki's first cross-family on-device LLM accuracy benchmark.

### Wiki-new chip SKUs (Xiao et al. 2026)

- **Snapdragon 8+ Gen 1** (Cortex-X2 prime + Cortex-A710 perf + Cortex-A510 eff + Adreno 730) — fills wiki Snapdragon lineage gap.
- **Snapdragon 870** (1× Cortex-A77 prime + Adreno 650) — older Qualcomm SoC.
- **Snapdragon 8 Gen 3 detailed CPU configuration** — Cortex-X4 prime 3.3GHz + 5× Cortex-A720 perf + 2× Cortex-A520 eff. Wiki had SD8G3 from Yin et al.; this adds the exact CPU configuration.
- **Dimensity 9300 detailed CPU** — All-Big-Core architecture: 1× Cortex-X4 prime 3.25GHz + 3× Cortex-X4 perf 2.85GHz + 4× Cortex-A720 perf 2GHz, **NO efficiency cores**. First sourced All-Big-Core Android SoC (per MediaTek's Dimensity 9300 All-Big-Cores whitepaper, referenced by Xiao). Architectural choice contrasts with traditional big.LITTLE.
- **Kirin 9000E** (1× Cortex-A77 prime 3.13GHz + 3× Cortex-A77 perf + 4× Cortex-A55 eff + Mali-G78 MP22) — fills Kirin lineage gap (wiki had Kirin 970 from Ignatov 2018).
- **Kirin 985** (Cortex-A76 + Mali-G77 MP8) — fills another Kirin gap.
- **Apple M1 in iPad Pro 11-inch 3rd gen** — first wiki sourcing of Apple silicon LLM benchmarks. Paper acknowledges M1 is "laptop-grade silicon," not directly comparable to phone SoCs.

### Adjacent system services context (Xiao et al. 2026)

Paper opens by citing **Apple Intelligence** (Apple's iOS 18+ on-device LLM system service) and **Copilot+ PC** (Microsoft's NPU-accelerated LLM PC platform, May 2024) as system service deployments of LLMs. **First wiki sourcing of both as peers of AICore in the [LLMaaS](../concepts/llmaas.md) landscape.** Contextualizes AICore as one of multiple LLMaaS implementations — the paradigm is OS-neutral.

## Minimum Android version (sourced, per API)

Per-API API-level minimums differ:

- **Summarization API: API 26+** (Android 8.0 Oreo), per the [Apr 2026 Summarization page](../sources/2026-04-30-ml-kit-genai-summarization-android.md).
- **Speech Recognition Basic mode: API 31+** (Android 12+), per the [Apr 2026 ML Kit hub](../sources/2026-04-30-ml-kit-genai-overview.md).
- **Other GenAI APIs (Prompt, Proofreading, Rewriting, Image Description, Speech Recognition Advanced):** not yet sourced. Device-specific requirements rather than API-level for current sources.

Other runtime constraints worth flagging:

- **Bootloader must be locked.** "Not supported on devices with unlocked bootloader" (Summarization page). Likely applies broadly across the GenAI APIs.

## Per-API modality and language coverage

Base Nano supports text/image/audio input and text output (Gemini Nano dev page; Apr 2026 Gemma 4 source). Per-API surfaces expose narrower subsets:

| API | Input modalities | Languages |
|---|---|---|
| [Prompt API](./prompt-api.md) | text, or text + image | not yet per-API-sourced |
| [Summarization API](./summarization-api.md) | text | EN / JA / KO |
| Image Description | image (implied) | not yet per-API-sourced |
| Speech Recognition | audio | not yet per-API-sourced |
| Proofreading, Rewriting | text (implied) | not yet per-API-sourced |

Notable: the **Prompt API does not accept audio input** — audio routes through the separate Speech Recognition API ([Prompt API hub](../sources/2026-01-28-ml-kit-genai-prompt-android.md)). Per-API capability is consistently narrower than the underlying base model. The Apr 2026 Gemma 4 base-model claim of "140+ languages" sets an upper bound; per-API rollout is much narrower (Summarization is 3 languages) and presumably expands over time.

## Multimodality timeline (sourced)

- **Oct 2024:** Developer access was **text-to-text only**. Multimodal Nano was running internally in Google apps (Recorder for audio→text summarization; TalkBack for image→text descriptions).
- **Aug 2025:** Multimodal **confirmed for developers**. Image-to-text is benchmarked; Image Description is named as a developer API.

The exact cutover date between the Oct 2024 text-only state and the Aug 2025 multimodal-for-developers state is not sourced.

## Open questions

- ~~**Parameters**~~ — **largely resolved.** Per [Xiao et al. Feb 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md): Nano 1 = 1.8B, Nano 2 = 3.25B (citing Google sources). Per [Android Authority Apr 11 2026](../sources/2026-04-11-android-authority-nano-4-benchmarks.md): Gemma 4 E2B = ~2B / 4.2GB, Gemma 4 E4B = ~4B / 5.9GB (likely = Nano 4 Fast / Nano 4 Full). Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md): "E" = "Effective parameters" semantic confirmed. Apr 11 Android Authority and Xiao 2026 are third-party citations; "Effective parameters" framing is first-party Google. **nano-v3 / Nano 3 absolute parameter count still open.**
- ~~**Context length**~~ — **largely resolved for Nano 4.** Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md): Gemma 4 edge variants (E2B/E4B) = **128K context window**. **Likely Nano 4 inherits 128K from Gemma 4 E2B/E4B base** (productization typically preserves architectural specs). Nano 1/2/3 context length still open.
- **Quantization** — partially sourced via Gemma 4 framing (E2B = 4.2GB and E4B = 5.9GB memory footprint per Apr 11 Android Authority — implies non-trivial quantization since 2B params at fp16 alone = ~4GB without overhead).
- **Pixel 8 Pro developer access** — Nano ran on Pixel 8 Pro for Google apps in Aug/Sep 2024 but no source confirms developer-facing access to Nano on Pixel 8 Pro at any point. Apr 2026 hub does not list Pixel 8 Pro for any API.
- **Specific chips per OEM** — Apr 2026 sources name Google/MediaTek/Qualcomm vendors and 13 OEM brands, but no specific Dimensity / Snapdragon / Tensor SKUs.
- **AICore on non-Pixel devices** — feature APIs run on Samsung Galaxy S25/S26/Z Fold7, OnePlus, OPPO, Xiaomi, vivo, etc. Implies AICore (or an AICore-equivalent) ships on those devices. The wiki has been treating AICore as Google-platform-managed; how does it reach a Samsung Galaxy S26?
- **Tensor G5 / Tensor G6** — Tensor G5 (Pixel 10) referenced indirectly via the Pixel 10 launch post; not yet ingested. Tensor G6 likely powers the forecast Pixel 11 / Nano 4 launch but not yet sourced.
- **Multimodal-for-developers cutover date** — happened sometime between Oct 2024 and Aug 2025; not sourced.
- **LoRA on Nano:** [Aug 2025 source](../sources/2025-08-22-latest-gemini-nano-blog.md) confirms adapters "deployed on top of the Gemini Nano base model" — strong implication this is **Google-internal per-API task adaptation** to maintain quality across base-model versions. Whether developer-facing fine-tuning is offered remains unclear.
- **Concrete production quota numbers** — `ErrorCode.BUSY` and `ErrorCode.PER_APP_BATTERY_USE_QUOTA_EXCEEDED` are documented (Apr 2026 hub), but actual rate / battery thresholds are not published.
- **Speech Recognition Basic mode implementation** — works on most Android devices with API 31+ without AICore. Is it CPU-based, cloud-fallback, or a different model? Not addressed.
- **Gemma → Nano historical pipeline** — Gemma 4 → Nano 4 is sourced. Whether Nano 1, 2, 3 had analogous Gemma counterparts is not.
- **`ModelPreference.FULL`** (from the Apr 2026 API surface) — implies a non-FULL alternative (e.g. a smaller/faster variant). Not enumerated.
- **"Explicit cache management"** — added to the Prompt API in `genai-prompt:1.0.0-beta1` (2026-01-28) per the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md). What does this control — prompt response caching, KV cache, model state? No source elaborates.

## See also
- [GenAI APIs](./genai-apis.md) — the canonical current Android API for invoking Nano.
- [AI Edge SDK](./ai-edge-sdk.md) — the developer SDK as named at the Oct 2024 launch; lineage to GenAI APIs is unresolved.
- [ML Kit](./ml-kit.md) — the SDK hosting GenAI APIs.
- [AICore](./aicore.md) — the service hosting Nano.
- [AICore Developer Preview](./aicore-developer-preview.md) — opt-in channel for pre-release Nano builds.
- [Private Compute Core](./private-compute-core.md), [Private Compute Services](./private-compute-services.md) — the privacy architecture underneath.
- [Google AI Edge](./google-ai-edge.md) — the cross-platform brand under which Nano is also surfaced.
- [Gemini Flash](./gemini-flash.md) — cloud counterpart; **not** related to Nano despite the "Nano Banana" naming.

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md)
- [ML Kit GenAI — AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md) — confirms preview/stable concurrency, ~1 min first inference, runtime quota model.
- [Gemini Nano experimental access available on Android (blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — confirms Nano 1/Nano 2 with benchmarks; Pixel 9 launch device; AI Edge SDK as launch developer SDK.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — nano-v3 launch on Pixel 10; throughput numbers; multimodal-for-developers confirmed; LoRA adapter architecture detail.
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — first Gemma↔Nano lineage; Gemini Nano 4 forecast for 2026; E2B/E4B variants; capabilities (reasoning/math/time/image); Google/MediaTek/Qualcomm hardware.
- [Overview of the ML Kit GenAI APIs (developers.google.com hub, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-overview.md) — breaks Pixel-exclusive sourced state; 13 OEMs run feature APIs; first sourced minimum Android version (API 31+ for Speech Recognition Basic); Pixel 10-only Speech Recognition Advanced.
- [GenAI Summarization API (developers.google.com / ML Kit, Android, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-summarization-android.md) — Summarization API min API 26+ (different from SR Basic's 31+); EN/JA/KO language coverage (vs base-model 140+); bootloader-lock requirement.
- [GenAI Prompt API overview (developers.google.com / ML Kit, Android, 2026-01-28)](../sources/2026-01-28-ml-kit-genai-prompt-android.md) — Prompt API modality boundary (text + image input only; no audio); per-API rollout narrower than base-model capability.
- [ML Kit Release Notes (developers.google.com)](../sources/2026-05-02-ml-kit-release-notes.md) — full version history for the GenAI APIs; lineage timeline; "explicit cache management" feature added to Prompt API Jan 2026.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — first sourced output decode speed (11 tok/s on Pixel 9 Pro); chip-vendor support back-dated to May 2025; per-API LoRA quality boost benchmark.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — establishes [LiteRT-LM](./litert-lm.md) (`.litertlm` format) as the alternative on-device LLM deployment path for app-shipped models. Distinct stack from AICore + Gemini Nano.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — refines the multi-surface deployment picture: LiteRT-LM is the Nano runtime on Chrome and Pixel Watch (not just a developer-shipped path). AICore is specifically the Android-phone Nano substrate.
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — Gemma family expansion: Gemma-3n (E2B/E4B multimodal), Gemma-3 1B, Gemma-2 2B sourced.
- [google-ai-edge/gallery GitHub repo (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-gallery.md) — FunctionGemma 270m (270M-parameter action/tool-calling Gemma fine-tune) added to family inventory.
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — Tensor G3 chip name first sourced; Pixel 8 (in addition to Pixel 8 Pro) running Nano; limited Android developer access by May 2024 (~5 months before Oct 2024 broad access via AI Edge SDK); Gemma 7B + TinyLlama added to family table; Sachin's vision quote.
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — 6+ new Pixel feature production use cases sourced (Google Home Status widget / Messages / GBoard / Weather / scam detection / Screenshots / Phone-with-calendar); Envision "couple of hours" integration time; Kakao Mobility / KakaoT case study with hybrid AI routing; language coverage roadmap (German + Spanish added to EN/JA/KO).
- [MLPerf Inference Mobile (MLCommons benchmark page, fetched 2026-05-03)](../sources/2026-05-03-mlperf-inference-mobile.md) — first non-Google source; contextualizes wiki's existing Nano throughput numbers as vendor-controlled (no neutral cross-vendor mobile LLM benchmark exists in MLPerf Mobile v5.0).
- [MLCommons Mobile Working Group page (fetched 2026-05-03)](../sources/2026-05-03-mlperf-mobile-working-group.md) — MLPerf Mobile app on Google Play Store since 2025-07-10 (public-access benchmarking); MediaTek + Samsung-co-chaired governance.
- [`mlcommons/mobile_open` GitHub repo (fetched 2026-05-03)](../sources/2026-05-03-github-mlcommons-mobile-open.md) — `llm/` directory exists in upstream MLPerf Mobile repo, refining wiki's prior unhedged "no LLM benchmarks" claim; LiteRT/TFLite confirmed as reference runtime for Stable Diffusion 1.5.
- [MLCommons Releases New MLPerf Inference v6.0 Benchmark Results (Apr 2026)](../sources/2026-04-01-mlperf-inference-v6-results.md) — scope-adjacent: MLPerf Inference broad suite v6.0 has LLM workloads (GPT-OSS 120B, DeepSeek-R1 with speculative decoding) but Mobile sub-track v6.0 not in this announcement; refines MLPerf-LLM framing; no mobile vendors (Qualcomm/MediaTek/Samsung/Apple/Arm) submitted to broad v6.0; **first wiki sourcing of speculative decoding**.
- [MLCommons Releases New MLPerf Inference v5.1 Benchmark Results (Sept 2025)](../sources/2025-09-09-mlperf-inference-v5-1-results.md) — scope-adjacent: v5.1 broad has Llama 2 70B + Llama 3.1 8B (new) + DeepSeek-R1 (new) + Whisper Large V3 (new); first wiki sourcing of Llama family + Whisper + GPT-J (now displaced); 50% YoY Llama 2 70B improvement; broad-vs-Mobile distinction confirmed across two rounds; 6-month cadence triangulated.
- [AI-Benchmark.com (ETH Zurich mobile AI benchmark, fetched 2026-05-03)](../sources/2026-05-03-ai-benchmark-com.md) — first academic-origin source in the wiki; first concrete cross-vendor mobile-AI performance comparison; Tensor G4 first sourced (in Pixel 9 Pro) ranking ~20× lower than Snapdragon 8 Elite Gen 5 on AI-Benchmark vision workloads (methodology-contingent); many wiki-new chip SKUs and OEM devices.
- [Ignatov et al., "AI Benchmark" academic paper (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — wiki's earliest sourced document; Pixel Visual Core (Pixel 2, 2017) sourced as Google's pre-Tensor-G AI chip; concrete quantization trade-off (FP32 → INT8 on MobileNet-V1: ~1.0pp accuracy drop, 2× speed, 4× size); Cambricon Technologies as Kirin 970 NPU IP source.
- [Gherasim & García Sánchez, "Hardware optimization on Android" (arXiv 2511.13453v1, Nov 2025)](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md) — UCM academic paper; Snapdragon 8 Gen 2 / Kryo / Adreno 740 / Hexagon NPU SKU detail; Micro Tile Inferencing as Hexagon technique; up to 298× NPU speed-up on YOLOv8x; NPU + Dynamic Quantization incompatibility sourced as concrete on-device limitation.
- [Yin et al., "LLM as a System Service on Mobile Devices" (arXiv 2403.11805v1, March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — Peking University / BUPT / Tsinghua AIR academic paper; coins LLMaaS paradigm; Snapdragon 8 Gen 3 / Hexagon 8 Gen 3 NPU + MI14 / Xiaomi 14 SKU detail; 20 tok/s vendor LLM throughput claim for SD8G3; first concrete on-device 7B-LLM context memory data (Llama2-7B 2GB context, recompute 22.92s); 4-bit GPTQ + SmoothQuant + 1-bit BitNet quantization first sourcings; Llama2-7B + OPT-7B + Falcon-1B + original Gemma-2B model first sourcings.
- [Xiao et al., "Understanding Large Language Models in Your Pockets" (arXiv 2410.03613v5, Feb 2026)](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Sun Yat-Sen + Nanjing University academic paper; **first sourced Gemini Nano parameter counts (1.8B Nano 1 / 3.25B Nano 2, citing Google sources)** — resolves long-standing wiki open question; most comprehensive cross-vendor on-device LLM benchmark in wiki (7 devices × 4 SoC vendors × 6 LLMs × 2 frameworks × 7 quantization schemes); first Apple silicon LLM benchmarks (Apple M1 in iPad Pro); Mali "better hardware, worse software" finding; hybrid CPU+GPU within-device inference recommendation; Snapdragon 8+ Gen 1 / SD870 / Kirin 9000E / Kirin 985 / Apple M1 chip first sourcings; Llama 3.2 + Qwen3 + Mistral-7B + Phi-3 model family first sourcings; Apple Intelligence + Copilot+ PC as LLMaaS peers of AICore; cites Yin et al. 2024 LLMaaS paper at reference [9] — direct connection to wiki's most recent ingest.
- [Android Authority — Gemini Nano 4 benchmarks (April 11, 2026)](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) — **wiki's first tech-press / journalism source** by Robert Triggs; Nano 4 in AICore Dev Preview as of Apr 11 2026 (9 days after Apr 2 announcement); **Nano 4 Fast / Nano 4 Full variant naming first sourced** (likely = Gemma 4 E2B / E4B); first sourced Gemma 4 parameter counts + memory (E2B ~2B / 4.2GB, E4B ~4B / 5.9GB) — resolves Apr 2 source's "B" open question; concrete throughput Nano 3 = 9.6 / Nano 4 Fast = 19.14 / Nano 4 Full = 5.3 tok/s on Pixel 10 Pro XL Tensor G5 TPU; verbosity / wall-clock time-to-completion caveat; thinking mode + tool calling + structured outputs + system prompts upcoming features; Tensor G5 TPU first sourced specifically; "60% less battery" claim refined as TPU-specific.
- [Google Blog — "Gemma 4" announcement (April 2, 2026)](../sources/2026-04-02-google-blog-gemma-4.md) — **DeepMind broader Gemma 4 announcement** (distinct from same-day Android Developers Blog post); first wiki sourcing of Google DeepMind as a publication org; full Gemma 4 lineup (4 variants: E2B + E4B + 26B MoE + 31B Dense); **"E" = "Effective parameters" semantic** first sourced; **MoE (Mixture of Experts) for Gemma family** first sourced; **128K context window for Gemma 4 edge variants** first sourced (resolves long-standing Nano context length open question — likely Nano 4 inherits 128K); **Gemini 3 → Gemma 4 → Nano 4 upstream lineage** made explicit; function calling + structured JSON + system instructions as base capabilities (refines Apr 11 "upcoming" framing); **video processing** + **native audio for E2B/E4B speech recognition** first sourced; Apache 2.0 license; broad framework compatibility (~17 frameworks); hardware vendor list expanded (NVIDIA + AMD + Google datacenter TPUs).
- [Android Developers Blog — "Gemma 4: A new standard for local agentic intelligence" (April 2, 2026)](../sources/2026-04-02-android-developers-gemma-4-agentic.md) — **third Apr 2 2026 Gemma 4 source** (third coordinated launch, second post on Android Developers Blog same day, distinct from "Announcing Gemma 4 in the AICore Developer Preview"); author **Matthew McCullough** (VP Product Management, Android Development) — first wiki sourcing of McCullough; **first sourced concrete Gemini Nano installed base: 140+ million devices** (across Nano 1/2/3 generations cumulatively, prior to Nano 4 launch); "local agentic intelligence" Google positioning framing for Gemma 4 → Nano 4; Android Bench planned to include Gemma 4 (first wiki sourcing of Android Bench, sparse); Nano 4 GA destination "new flagship Android devices later this year" (likely Pixel 11 era).
