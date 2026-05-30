---
title: Gemma
type: entity
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2026-04-02-google-blog-gemma-4.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-02-android-developers-gemma-4-agentic.md, sources/2026-04-11-android-authority-nano-4-benchmarks.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2026-04-21-litert-overview.md, sources/2024-03-18-yin-llmaas-paper.md, sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2026-05-02-github-google-ai-edge-gallery.md, sources/2026-02-09-xiao-mobile-llm-perf-paper.md]
tags: [google, deepmind, model, llm, gemma, gemma-4, open-weights, apache-2-0, hugging-face, kaggle]
---

# Gemma

Google DeepMind's family of **open-weight LLMs**. Apache 2.0 license. **400 million total downloads across all generations.** Sister product to closed-cloud Gemini and closed-on-device [Gemini Nano](./gemini-nano.md). The architectural pipeline (per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md)): **Gemini 3 (closed cloud research) → Gemma 4 (open weights) → Gemini Nano 4 (closed productized on-device)** — Gemma serves as the open-weights distillation of cloud Gemini that gets productized as Nano.

## Brand and lineage

Per the [Apr 2 2026 Google Blog "Gemma 4" announcement](../sources/2026-04-02-google-blog-gemma-4.md), authored by **Clement Farabet** (VP Research, Google DeepMind) and **Olivier Lacombe** (Group PM, Google DeepMind):

- **Authoring org:** **Google DeepMind** (first wiki sourcing of DeepMind as a publication org distinct from Google AI Edge / ML Kit / Android teams).
- **Upstream lineage:** "Built from the same world-class research and technology as Gemini 3."
- **Downstream productization:** Gemma N → Gemini Nano N pattern (per [Apr 2 Android Developers Blog Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)) — Gemma 4 → Gemini Nano 4.
- **License:** **Apache 2.0** (commercially permissive).

## Adoption metrics (sourced)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md):

- **400 million total Gemma downloads** across all generations
- **100,000+ "Gemmaverse" community variants** (community fine-tunes / derivatives)

First sourced concrete adoption metrics for Gemma. Suggests Gemma is a major open-source LLM in absolute terms — competitive with Llama family in download counts.

## Generations

### Gemma 1 (Feb 2024 era)

Per [Yin et al. March 2024 LLMaaS paper](../sources/2024-03-18-yin-llmaas-paper.md): "Gemma-2B" (the original 2-billion-parameter Gemma) was tested as a candidate compact LLM for on-device deployment. Released Feb 2024 era.

### Gemma 2 (mid-2024)

- **Gemma-2 2B** sourced as runnable on-device via [LiteRT-LM](./litert-lm.md) per [Mar 2026 MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md).

### Gemma 3 (2025)

Per [Mar 2026 MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md):

- **Gemma-3** family — multiple variants
- **Gemma-3 1B** — smallest Gemma 3 variant, on-device-friendly
- **Gemma-3n E2B / E4B** — **multimodal** (text + image + audio input). E2B/E4B nomenclature parallels Gemma 4's E2B/E4B.

The "E" prefix in Gemma-3n debuts here in the wiki's source corpus and continues into Gemma 4.

### Gemma 4 (April 2026 launch)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md), the **full Gemma 4 lineup is 4 variants**:

| Variant | Parameters | Tier | Productization (likely) |
|---|---|---|---|
| **E2B** | **2B effective** | Edge / on-device | → Gemini Nano 4 Fast (likely; per [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md)) |
| **E4B** | **4B effective** | Edge / on-device | → Gemini Nano 4 Full (likely) |
| **26B MoE** | **26B total, 3.8B activated** | Cloud / datacenter | (no on-device productization) |
| **31B Dense** | **31B** | Cloud / datacenter | (no on-device productization) |

**"E" prefix = "Effective parameters"** (first wiki sourcing of the semantic per Apr 2 Google Blog).

**Memory footprints (per [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md)):**

- E2B: **4.2 GB**
- E4B: **5.9 GB**
- (Cloud variants: unquantized bfloat16 fits on a single 80GB NVIDIA H100)

**Context window (per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md)):**

- Edge models (E2B/E4B): **128K**
- Cloud models (26B MoE / 31B Dense): up to **256K**

**First wiki sourcing of context window for any Google on-device LLM.** Likely Nano 4 inherits 128K from Gemma 4 E2B/E4B base.

#### Gemma 4 capabilities

- **Reasoning:** "Multi-step planning and deep logic"; significant improvements in math + instruction-following benchmarks
- **Agentic workflows:** Native function-calling + structured JSON output + native system instructions (these are **base capabilities, not "upcoming"** — refines Apr 11 Android Authority framing for Nano 4)
- **Multimodal:** **Video AND images** at variable resolutions; OCR + chart understanding excellence
- **Native audio input for E2B/E4B:** "speech recognition and understanding" (first sourced explicit native speech in on-device Gemma base model)
- **Languages:** 140+
- **Code generation:** "high-quality offline code"

#### Gemma 4 performance / rankings

- **31B Dense: #3 open model on Arena AI text leaderboard**
- **26B MoE: #6 open model on Arena AI text leaderboard**
- "Outcompetes models 20× its size"
- "Up to 4× faster than previous versions" (per Apr 2 Android source)
- "Up to 60% less battery when running on the TPU" (per [Apr 11 Android Authority refinement](../sources/2026-04-11-android-authority-nano-4-benchmarks.md))

## Specialized Gemma fine-tunes (sub-billion-parameter)

Per [May 2026 google-ai-edge/gallery README](../sources/2026-05-02-github-google-ai-edge-gallery.md):

- **FunctionGemma 270m** — **270M-parameter** Gemma fine-tune for action / tool-calling tasks. Used by [AI Edge Gallery](./ai-edge-gallery.md)'s Mobile Actions and Tiny Garden features.

First wiki sourcing of sub-billion-parameter task-specific Gemma fine-tune. Suggests Google is fine-tuning Gemma at multiple scales for specific application contexts (270M for action/tool-calling vs the 1B / 2B / E2B / E4B size classes for general use).

## Other Gemma variants sourced

- **Gemma 7B** — larger-model-on-web announcement at Google I/O 2024. Per [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md): "Our latest release enables larger models like Gemma 7B."
- **EmbeddingGemma** — sample referenced in [LiteRT semantic-similarity sample](../sources/2026-04-21-litert-overview.md); first-class Gemma variant for embeddings (vs text-generation Gemmas).

## License and distribution

- **License:** Apache 2.0 (commercially permissive)
- **Primary distribution:** Hugging Face, Kaggle, Ollama
- **Google-hosted access:** Google AI Studio (cloud experimentation), [AI Edge Gallery](./ai-edge-gallery.md) (Android Play Store + iOS App Store + APK download), Vertex AI (Google Cloud model garden), Google Colab (training/adaptation)
- **Production deployment:** Vertex AI, Cloud Run, GKE, Sovereign Cloud (Google Cloud paths)
- **Android-developer access:** [AICore Developer Preview](./aicore-developer-preview.md) (for prototyping agentic flows with Gemma 4 → Nano 4); [ML Kit GenAI Prompt API](./prompt-api.md) (for production Android apps using productized Nano 4)
- **Android Studio Agent Mode** supports Gemma 4 (first wiki sourcing — agentic developer-tooling pattern beyond Gemini in Android Studio's existing AI coding companion)

## Framework compatibility (Gemma 4 era)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md), Gemma 4 has the broadest framework compatibility sourced in the wiki — **~17 frameworks**:

| Framework | Vendor / Org |
|---|---|
| **LiteRT-LM** | Google |
| **vLLM** | UC Berkeley + community |
| **llama.cpp** | Georgi Gerganov + community |
| **Transformers** | HuggingFace |
| **TRL** (Transformer Reinforcement Learning) | HuggingFace |
| **Transformers.js** | HuggingFace |
| **Candle** (Rust ML) | HuggingFace |
| **MLX** | Apple |
| **NVIDIA NIM** | NVIDIA |
| **NVIDIA NeMo** | NVIDIA |
| **LM Studio** | Community |
| **Unsloth** | Community |
| **SGLang** | Community |
| **Cactus** | Community |
| **Baseten** | Baseten |
| **Docker** | Docker |
| **MaxText** (JAX) | Google |
| **Tunix** (JAX) | Google |
| **Keras** | Google / community |

## Hardware partners (Gemma 4 era)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md):

- **Google:** Tensor (Pixel on-device, via TPU); Trillium TPU + Ironwood TPU (datacenter)
- **Qualcomm:** Snapdragon (per Apr 2 Android source)
- **MediaTek:** Dimensity (per Apr 2 Android source)
- **NVIDIA:** Jetson Orin Nano (edge), Blackwell GPUs (datacenter), NIM (deployment runtime)
- **AMD:** ROCm™ stack (datacenter)
- **Raspberry Pi** (mentioned in distribution context)

**No Samsung Exynos** (per [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) explicit confirmation of vendor list).

## Customer / use cases (sourced)

- **INSAIT** (Bulgaria) — **BgGPT** Bulgarian-language model. First sourced Gemma-derived national-language LLM.
- **Yale University** — **Cell2Sentence-Scale** cancer therapy discovery research. First sourced scientific-research Gemma application.
- **Google internal:** AI Edge Gallery (Android/iOS sample app showcases Gemma 4)

## Relationship to other Google models

| Lineage relation | Wiki framing |
|---|---|
| **Upstream** | **Gemini 3** (closed cloud flagship) → Gemma 4 (per Apr 2 2026 Google Blog) |
| **Downstream productization** | **Gemma 4 → Gemini Nano 4** (per Apr 2 Android Developers Blog) |
| **Sister cloud models** | [Gemini Pro](./gemini-pro.md), [Gemini Flash](./gemini-flash.md) (cloud-only; not Gemma-derived) |
| **Sister on-device model** | [Gemini Nano](./gemini-nano.md) (closed; productized from Gemma) |
| **Specialized fine-tunes** | FunctionGemma 270m (action/tool-calling); EmbeddingGemma (embeddings) |

The **Gemini 3 → Gemma 4 → Nano 4** pipeline is wiki's first end-to-end sourced model-family flow: cloud research → open weights → on-device productization. Implies Google is using Gemma as a "research distillation" of cloud Gemini that then gets productized as Nano.

## Marketing framing

- **"Intelligence-per-parameter"** — Google's positioning per Apr 2 2026 Google Blog DeepMind. Captures the philosophy: smaller models that punch above their weight via architectural improvements (MoE, training data quality, etc.).
- **"Gemma 4 outcompetes models 20× its size"** (Apr 2 Google Blog DeepMind).
- **"A new standard for local agentic intelligence"** — Apr 2 2026 Android Developers Blog (Matthew McCullough VP) headline positioning specifically for Gemma 4 → Nano 4 productization. Reinforces agentic-on-device pattern as Google's Gemma 4 era positioning.

## Three coordinated Apr 2 2026 Gemma 4 launches

| # | Blog | Title | Author | Scope |
|---|---|---|---|---|
| 1 | Android Developers | "Announcing Gemma 4 in the AICore Developer Preview" | (not directly sourced) | AICore Dev Preview-focused; Prompt API code samples |
| 2 | Google Blog (DeepMind) | "Gemma 4" | Clement Farabet + Olivier Lacombe (DeepMind) | Full Gemma 4 lineup; Apache 2.0; framework + customer breadth |
| 3 | Android Developers (second post same day) | "Gemma 4: A new standard for local agentic intelligence" | **Matthew McCullough** (VP Product Mgmt, Android Development) | "Local agentic intelligence" positioning; first sourced 140M+ Nano installed base |

**Three teams coordinating on a single date** suggests Gemma 4 is a Google strategic priority at leadership level (McCullough at VP), not just a feature launch. Two distinct Android Developers Blog posts same day partitions the messaging by audience (technical onboarding vs product positioning).

## Community engagement

- **Gemma 4 Good Challenge** on Kaggle — for "products that create meaningful, positive change."

## Open questions

- **Gemma 1 / Gemma 2 / Gemma 3 absolute parameter counts** for non-2B variants — not directly sourced. Wiki has Gemma 7B from I/O 2024 but no other Gemma 2/3 variant sizes besides Gemma-3 1B.
- **Gemma 4 quantization defaults** — Apr 11 Android Authority gives memory footprints (E2B 4.2GB, E4B 5.9GB) implying ~4-bit quantization for E2B (since 2B params at 4-bit = ~1GB, but 4.2GB suggests something larger — possibly fp16 base weights or higher bit width). Not directly sourced.
- **Gemma → Gemini Nano historical pipeline before Gemma 4 → Nano 4** — wiki has Gemma 4 → Nano 4 sourced. Whether Gemma 1, 2, 3 had analogous Nano counterparts is not directly sourced.
- **EmbeddingGemma full specs** — referenced as a sample model but no description.
- **FunctionGemma 270m architecture details** — 270M parameters sourced; training data, quantization, inference framework not specified.
- **Gemma 4 cloud-variant downloads vs edge-variant downloads** — 400M total downloads sourced; per-variant breakdown not.

## See also

- [Gemini Nano](./gemini-nano.md) — closed productization of Gemma 4 E2B/E4B as Nano 4 Fast/Full
- [AICore Developer Preview](./aicore-developer-preview.md) — Android-developer access to pre-release Gemma 4 / Nano 4 builds
- [LiteRT](./litert.md) and [LiteRT-LM](./litert-lm.md) — runtime for Gemma deployment on Android (LiteRT-LM also serves Nano on Chrome / Pixel Watch)
- [AI Edge Gallery](./ai-edge-gallery.md) — Gemma 4 featured model in the cross-platform sample app
- [Prompt API](./prompt-api.md) — Android-developer API for production Gemma 4 / Nano 4 use
- [Gemini Pro](./gemini-pro.md), [Gemini Flash](./gemini-flash.md) — sister cloud models (not Gemma-derived; Gemma's lineage runs from Gemini 3)
- [LoRA](../concepts/lora.md) — fine-tuning technique used in Gemmaverse community variants
- [LLMaaS](../concepts/llmaas.md) — paradigm under which Gemma 4 → Nano 4 ships as an OS system service

## Sources

- [Google Blog — "Gemma 4" announcement (April 2, 2026)](../sources/2026-04-02-google-blog-gemma-4.md) — DeepMind broader Gemma 4 launch (full lineup, license, framework compatibility, customer use cases, Gemini 3 lineage); paired with the Android Developers Blog post same day.
- [Announcing Gemma 4 in the AICore Developer Preview (Android Developers Blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — Android-team Gemma 4 launch focused on AICore Developer Preview; first concrete Prompt API code with Gemma 4.
- [Android Developers Blog — "Gemma 4: A new standard for local agentic intelligence" (April 2, 2026)](../sources/2026-04-02-android-developers-gemma-4-agentic.md) — Matthew McCullough (VP Product Management, Android Development); third coordinated Apr 2 launch (second Android Developers Blog post same day); "local agentic intelligence" positioning framing; first sourced 140M+ Nano installed base.
- [Android Authority — Gemini Nano 4 benchmarks (2026-04-11)](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) — first sourced Gemma 4 parameter counts + memory footprints (E2B = ~2B/4.2GB, E4B = ~4B/5.9GB); Nano 4 Fast/Full as productized Gemma 4 E2B/E4B.
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — Gemma family expansion: Gemma-3n (E2B/E4B multimodal), Gemma-3 1B, Gemma-2 2B sourced.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — EmbeddingGemma sample reference.
- [Yin et al., "LLM as a System Service on Mobile Devices" (March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — original Gemma-2B (Feb 2024 era) first sourced as candidate compact LLM.
- [Google I/O 2024 session transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md) — Gemma 7B first sourced; Gemini and Gemma "trained in Jax" framing.
- [google-ai-edge/gallery GitHub repo (May 2026)](../sources/2026-05-02-github-google-ai-edge-gallery.md) — FunctionGemma 270m first sourced.
- [Xiao et al., "Understanding LLMs in Your Pockets" (Feb 2026)](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Gemma 3-1B benchmarked as on-device LLM (HuggingFace path `google/gemma-3-1b-it`).
