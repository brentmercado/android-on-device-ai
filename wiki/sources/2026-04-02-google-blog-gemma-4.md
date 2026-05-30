---
title: Google Blog — "Gemma 4" announcement (April 2, 2026)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [google, deepmind, gemma, gemma-4, blog-google, e2b, e4b, mixture-of-experts, moe, apache-2-0, hugging-face, kaggle, agentic, function-calling, structured-output, gemini-3, gemini-nano-4]
---

# Google Blog — "Gemma 4" announcement (April 2, 2026)

## Citation

- **Title:** "Gemma 4"
- **URL:** https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
- **Publication date:** 2026-04-02
- **Authors:** **Clement Farabet** (VP of Research, Google DeepMind) + **Olivier Lacombe** (Group Product Manager, Google DeepMind)
- **Fetched:** 2026-05-03 via WebFetch

## TL;DR

**Distinct from the wiki's existing Apr 2 2026 Gemma 4 source.** The wiki's [Apr 2 Android Developers Blog post](2026-04-02-gemma-4-aicore-dev-preview.md) covered Gemma 4 in the AICore Developer Preview (Android-team, Android-specific scope). **This `blog.google` post on the same day is the broader Google DeepMind Gemma 4 announcement** — full 4-variant lineup, 400M downloads, Apache 2.0 license, hardware partners across all device tiers, customer use cases. **Coordinated same-day publication on two different Google blogs by two different teams.** First wiki sourcing of Google DeepMind as a publication org distinct from Google AI Edge / ML Kit / Android teams.

**Major editorial outcomes:**

1. **Full Gemma 4 lineup is 4 variants, not 2.** Wiki had only E2B/E4B. New: E2B + E4B + 26B MoE + 31B Dense. **First wiki sourcing of MoE (Mixture of Experts)** for Gemma family. **First wiki sourcing of "E" = Effective parameter semantics.**
2. **First sourced context window for any Google on-device LLM.** Edge (E2B/E4B) = **128K**; cloud (26B MoE / 31B Dense) = **up to 256K**. **Resolves long-standing wiki open question for Nano context length.**
3. **Gemini 3 → Gemma 4 → Gemini Nano 4 upstream lineage made explicit.** "Built from same world-class research and technology as Gemini 3."
4. **Function calling + structured JSON + system instructions are Gemma 4 BASE capabilities, not "upcoming."** Refines Apr 11 Android Authority framing.
5. **Multimodal expanded to video + native audio.** E2B/E4B feature "native audio input for speech recognition and understanding" — wiki had image-input-only previously; this adds video processing AND native speech.
6. **First sourced concrete Gemma family adoption: 400M downloads + 100,000+ Gemmaverse community variants + Arena AI rankings (31B = #3, 26B MoE = #6 open models).**
7. **First sourced Apache 2.0 license for Gemma family.**
8. **First sourced concrete Gemma customers:** INSAIT (Bulgaria, BgGPT) + Yale University (Cell2Sentence-Scale cancer therapy).
9. **Massive framework compatibility (~17 frameworks first sourced):** LiteRT-LM, vLLM, llama.cpp + 14 more (TRL, Transformers.js, Candle, MLX, NVIDIA NIM/NeMo, LM Studio, Unsloth, SGLang, Cactus, Baseten, Docker, MaxText, Tunix, Keras).
10. **Hardware vendor list expanded:** Apr 2 Android source had Google + MediaTek + Qualcomm. This adds **NVIDIA (Jetson Orin Nano + Blackwell GPUs + NIM)**, **AMD (ROCm)**, **Google Trillium + Ironwood TPUs** (datacenter TPUs first sourced).
11. **Android Studio Agent Mode** first sourced for Gemma 4.

## Key claims

### Full Gemma 4 lineup (FIRST WIKI SOURCING — wiki had only E2B/E4B)

| Variant | Parameters | Tier |
|---|---|---|
| **E2B** | 2B effective | Edge / on-device |
| **E4B** | 4B effective | Edge / on-device |
| **26B MoE** | 26B total, 3.8B activated during inference | Cloud / datacenter |
| **31B Dense** | 31B | Cloud / datacenter |

**"E" prefix = "Effective parameters."** First wiki sourcing of this naming semantic. Confirms the pattern from Apr 11 Android Authority (E2B = ~2B, E4B = ~4B) and clarifies the prefix meaning.

**26B MoE is wiki's first sourcing of a Mixture of Experts Gemma variant.** Sparse MoE: 26B total parameters, but only 3.8B activated per inference token. Lower compute cost than dense 26B, comparable performance.

### Context window (FIRST SOURCING for any Google on-device LLM)

- **Edge models (E2B/E4B): 128K context window**
- **Larger models (26B MoE / 31B Dense): up to 256K**

**This is the wiki's first sourced concrete context window for any Google on-device LLM.** Wiki had context length as a long-standing open question for Gemini Nano across all 39 prior sources. **Likely Nano 4 inherits 128K from Gemma 4 E2B/E4B base** (productization typically preserves architectural specs). Caveat: Gemma 4 E2B/E4B → Nano 4 Fast/Full mapping is wiki-inferred (per Apr 11 Android Authority + cross-source pattern); Google has not directly stated Nano 4 context length.

### Gemini 3 → Gemma 4 → Gemini Nano 4 upstream lineage (FIRST SOURCING)

> "Built from the same world-class research and technology as Gemini 3, Gemma 4 [...]"

**First explicit Gemma↔Gemini upstream lineage statement.** Wiki had:
- Gemma N → Gemini Nano N pattern (Apr 2 Android Developers Blog)
- Gemini Nano 1/2 parameter counts (Xiao et al. Feb 2026)
- Gemini Nano 4 Fast/Full → Gemma 4 E2B/E4B mapping (inferred, Apr 11 Android Authority)

This source adds the upstream link: **Gemini 3 (cloud flagship) → Gemma 4 (open weights) → Gemini Nano 4 (on-device productized)**. Three-tier model-family pipeline now sourced end-to-end.

### Capabilities: Reasoning + Agentic Workflows

> "Purpose-built for advanced reasoning and agentic workflows, Gemma 4 delivers an unprecedented level of intelligence-per-parameter."

**Reasoning:** "Multi-step planning and deep logic" with "significant improvements in math and instruction-following benchmarks."

**Agentic workflows:** "Native support for **function-calling**, **structured JSON output**, and **native system instructions**."

**Wiki implication:** **Refines Apr 11 Android Authority framing** that listed function calling / structured outputs / system prompts as Nano 4 "upcoming features." This source confirms they're Gemma 4 BASE CAPABILITIES — already shipped in the open Gemma 4 weights. Nano 4 Fast/Full inherit them by virtue of being Gemma 4 productizations. The "upcoming" framing in Android Authority likely referred to AICore Developer Preview rollout schedule for these features in the Android-developer API surface, not the model capabilities themselves.

### Multimodal: video + image + native audio

- **All models natively process video and images** — "supporting variable resolutions"
- Excellence in **OCR and chart understanding**
- **E2B and E4B feature "native audio input for speech recognition and understanding"**

**Wiki implications:**
- **Wiki had image input only.** Video processing is new.
- **Native audio for speech recognition** is a significant capability for the on-device variants. Wiki's existing Speech Recognition GenAI API was framed as a separate API surface; this implies Nano 4 (= Gemma 4 productized) has native speech baked into the base model — Speech Recognition API may now be a Nano-feature wrapper rather than a distinct model.
- Cross-corroborates Apr 2 Android source's "multimodal: text, image, audio" but adds video.

### Languages

> "Over 140 languages"

Same as Apr 2 Android source. No change.

### Performance and rankings (FIRST SOURCING)

- **31B Dense: "#3 open model in the world" on Arena AI text leaderboard**
- **26B MoE: "#6 spot" on Arena AI text leaderboard**
- "Gemma 4 outcompetes models 20× its size"

**First wiki sourcing of cross-model competitive rankings for Gemma family.** Arena AI (formerly LMSys Chatbot Arena) is the de-facto community-vote LLM benchmark.

### Adoption metrics (FIRST SOURCING)

- **400 million total Gemma downloads** across all generations
- **100,000+ "Gemmaverse" community variants**

**First sourced concrete adoption metrics for Gemma family.** Wiki had no quantitative Gemma adoption data before. The 400M downloads spans Gemma 1 / 2 / 3 / 4 etc.; the 100K+ Gemmaverse variants are community fine-tunes / derivatives.

### License (FIRST SOURCING)

**Apache 2.0** — commercially permissive open-source license. Wiki had implicit "Gemma is open" framing; this is the explicit license sourcing.

### Distribution channels

- **Hugging Face** — primary distribution
- **Kaggle** — competition + dataset platform with Gemma models
- **Ollama** — local LLM runner
- **Google AI Studio** — accessible for 31B and 26B MoE experimentation
- **AI Edge Gallery** — E4B and E2B available (cross-corroborates wiki's [AI Edge Gallery entity](../entities/ai-edge-gallery.md) Gemma 4 featured-model anchor)
- **Android Studio** — Agent Mode supports Gemma 4 (NEW; see Production deployment below)
- **AICore Developer Preview** — for Android developers to "prototype agentic flows" (cross-corroborates the [Apr 2 Android source](2026-04-02-gemma-4-aicore-dev-preview.md))
- **ML Kit GenAI Prompt API** — for production Android apps
- **Google Colab** — for training/adaptation
- **Vertex AI** — model-garden deployment
- **Cloud Run, GKE, Sovereign Cloud** — production deployment options (**Sovereign Cloud first sourcing**)

### Framework compatibility (~17 frameworks)

| Framework | Wiki status |
|---|---|
| **LiteRT-LM** | Already in wiki |
| **vLLM** | Already in wiki (via Yin et al. 2024) |
| **llama.cpp** | Already in wiki (via Xiao et al. 2026) |
| **Transformers** (HuggingFace) | First sourcing |
| **TRL** (HuggingFace RLHF library) | First sourcing |
| **Transformers.js** (HuggingFace browser/Node.js) | First sourcing |
| **Candle** (Rust ML framework, HuggingFace) | First sourcing |
| **MLX** (Apple's ML framework for Apple Silicon) | First sourcing |
| **NVIDIA NIM** | First sourcing |
| **NVIDIA NeMo** | First sourcing |
| **LM Studio** | First sourcing |
| **Unsloth** | First sourcing |
| **SGLang** | First sourcing |
| **Cactus** | First sourcing |
| **Baseten** | First sourcing |
| **Docker** | First sourcing |
| **MaxText** (Google JAX-based) | First sourcing |
| **Tunix** (Google JAX-based) | First sourcing |
| **Keras** | Already mentioned in wiki |

**~14 first wiki sourcings of LLM frameworks / runtimes** in a single source.

### Hardware partners (expanded beyond Apr 2 Android source)

| Vendor | Apr 2 Android source | This source |
|---|---|---|
| Qualcomm Technologies | ✓ | ✓ |
| MediaTek | ✓ | ✓ |
| Google Tensor (implied) | ✓ | ✓ (implied via Pixel team collaboration) |
| **NVIDIA Jetson Orin Nano** | — | ✓ (already mentioned in Yin et al. 2024 + Xiao et al. 2026 as test devices) |
| **NVIDIA Blackwell GPUs** | — | ✓ (first wiki sourcing of Blackwell) |
| **NVIDIA NIM** | — | ✓ |
| **AMD ROCm™ stack** | — | ✓ (first wiki sourcing of AMD AI compute path) |
| **Google Trillium TPU** | — | ✓ (first wiki sourcing of datacenter TPU SKU) |
| **Google Ironwood TPU** | — | ✓ (first wiki sourcing of datacenter TPU SKU) |
| Raspberry Pi | — | ✓ (already mentioned in wiki LiteRT as "coming-soon NPU vendor") |

**Wiki implication:** Gemma 4 has the broadest hardware support sourcing in the wiki. AMD path is new (wiki had no AMD before). Datacenter TPU SKUs (Trillium / Ironwood) first sourced — these are the cloud counterparts to Pixel's Tensor G-series TPU.

### Memory requirements

> Unquantized bfloat16 weights "fit efficiently on a single 80GB NVIDIA H100 GPU"

For the 26B MoE / 31B Dense variants. Edge variants (E2B/E4B) have memory footprints sourced in [Apr 11 Android Authority article](2026-04-11-android-authority-nano-4-benchmarks.md): E2B = 4.2GB, E4B = 5.9GB.

### Customer / partner use cases (FIRST SOURCING for Gemma)

- **INSAIT** (Bulgaria) — **BgGPT** Bulgarian-language model. First wiki sourcing of a Gemma-derived national-language LLM.
- **Yale University** — **Cell2Sentence-Scale** cancer therapy discovery research using Gemma. First wiki sourcing of a scientific-research Gemma application.

**First wiki sourcing of any concrete Gemma customer / production use case.** Wiki had on-device Gemma deployment via LiteRT-LM and AICore Dev Preview but no actual customers using Gemma in production for application-specific work.

### Community engagement

- **Gemma 4 Good Challenge** on Kaggle — for "products that create meaningful, positive change"

### Android Studio Agent Mode (FIRST SOURCING)

> "Android Studio: Supports Gemma 4 for Agent Mode"

**First wiki sourcing of Android Studio Agent Mode.** Wiki had [Gemini in Android Studio](../entities/gemini-in-android-studio.md) as the AI coding companion (cloud-backed). Agent Mode is presumably a more autonomous developer-assistance pattern. Gemma 4's function-calling + structured JSON + system instructions natively support agentic workflows. The Agent Mode framing connects to the broader "agentic on-device" theme that wiki has been tracking via FunctionGemma 270m + this source's "agentic workflows" emphasis.

### Headline quote

> "Purpose-built for advanced reasoning and agentic workflows, Gemma 4 delivers an unprecedented level of intelligence-per-parameter."

**"Intelligence-per-parameter"** framing — first sourced as Google's marketing positioning for Gemma. Captures the philosophy: smaller models that punch above their weight via architectural improvements (MoE, training data quality, etc.).

## Notable details

- **Two coordinated Apr 2 2026 launches** on different Google blogs by different teams:
  - **Android Developers Blog** ([Apr 2 source](2026-04-02-gemma-4-aicore-dev-preview.md)) — Android-team, AICore-specific scope, code samples for Prompt API
  - **Google Blog (this source)** — DeepMind-team, full Gemma 4 lineup, hardware/distribution/customer breadth
  
  Same date, different audiences, different framings. Coordinated launch.

- **Authors are Google DeepMind, not Google AI Edge / ML Kit / Android.** First wiki sourcing of Google DeepMind as a publication org. Wiki's prior Google org names sourced (per I/O 2024 transcript): "Google AI Edge platform" (Aaron Karp's team), "Core Machine Learning" (Cormac Brick's team), "Google Silicon team" (Pixel Nano deployment). DeepMind is the model-research org upstream of all of these.

- **Clement Farabet (VP Research, DeepMind)** — first wiki sourcing of Farabet, who is a well-known AI researcher (former NVIDIA, Twitter ML lead). Olivier Lacombe (Group PM) is also a DeepMind person.

- **Gemma 4 has a clear research → open-weights → productized pipeline:** Gemini 3 (closed cloud research) → Gemma 4 (open weights) → Gemini Nano 4 (closed productized on-device). Pattern suggests Google is using Gemma as a "research distillation" of cloud Gemini that then gets productized as Nano. Architectural family relationship now clearer than wiki had it.

- **Adoption scale (400M downloads)** suggests Gemma is a major open-source LLM in absolute terms — competitive with Llama family in download counts. Wiki had not previously appreciated the scale of Gemma's community footprint. The 100K+ Gemmaverse variants is also notable — bigger community fine-tune ecosystem than wiki implicitly assumed.

- **License consistency:** Apache 2.0 is the same license LiteRT main repo uses (per [LiteRT GitHub](2026-05-02-github-litert-repo.md)) and AI Edge Gallery uses. Google's open-source AI stack is consistently Apache 2.0.

## Contradictions / agreements with other sources

- **Strengthens [Gemini Nano entity](../entities/gemini-nano.md)** with first sourced 128K context window (likely inherited by Nano 4 E2B/E4B → Nano 4 Fast/Full); Gemini 3 → Gemma 4 → Nano 4 upstream lineage; full Gemma 4 lineup; clarifies function calling / structured JSON / system instructions as base capabilities (refines Apr 11 Android Authority "upcoming" framing).
- **Cross-corroborates [Apr 2 Android Developers Blog Gemma 4 source](2026-04-02-gemma-4-aicore-dev-preview.md)** for E2B/E4B + Google/MediaTek/Qualcomm vendors + 140+ languages + capabilities. **Same date, broader scope.**
- **Cross-corroborates [Apr 11 Android Authority article](2026-04-11-android-authority-nano-4-benchmarks.md)** for Gemma 4 E2B/E4B parameter framing + on-device variant focus.
- **Cross-corroborates [AI Edge Gallery entity](../entities/ai-edge-gallery.md)** for Gemma 4 as featured model.
- **No direct contradictions** with current wiki claims. Refines several open questions and adds depth.
- **Adjacent to [LLMaaS concept](../concepts/llmaas.md):** This source's emphasis on "agentic workflows" and "function calling" suggests Gemma 4 / Nano 4 push the LLMaaS paradigm beyond simple text generation toward agent execution. The LLMaaS paradigm becomes more powerful when the shared LLM has native tool-calling and structured-output support. Worth noting on LLMaaS page if more sources surface.

## Pages updated

- **NEW entity:** [Gemma](../entities/gemma.md) — Gemma family entity consolidating content scattered across 6+ sources. Apache 2.0 license; 400M downloads; 4-variant Gemma 4 lineup; Gemini 3 → Gemma 4 → Nano 4 lineage; Gemma 1/2/3/4 generation history; Gemmaverse community ecosystem; framework compatibility; customer use cases.
- [Gemini Nano](../entities/gemini-nano.md) — major: full Gemma 4 lineup (4 variants, MoE first sourcing); "Effective" parameter semantics; **128K context window first sourced** (resolves long-standing open question for Nano context length); Gemini 3 → Gemma 4 → Nano 4 upstream lineage; function calling / structured JSON / system instructions as base capabilities (refines Apr 11 framing); video processing + native audio in E2B/E4B; framework breadth implies Nano 4 framework-portability via Gemma 4 base.
- [AICore Developer Preview](../entities/aicore-developer-preview.md) — minor: Android Studio Agent Mode + base-capabilities clarification (function calling / structured JSON / system instructions are Gemma 4 base capabilities, not just Nano 4 upcoming).
- [LiteRT](../entities/litert.md) — minor: framework first sourcings (TRL / Transformers.js / Candle / MLX / NVIDIA NIM/NeMo / LM Studio / Unsloth / SGLang / Cactus / Baseten / MaxText / Tunix / Keras); hardware vendor first sourcings (NVIDIA Blackwell + Jetson Orin Nano explicit + AMD ROCm + Google Trillium/Ironwood TPUs).

## Inline mentions per no-stubs

- Clement Farabet (VP Research, Google DeepMind) — paper author
- Olivier Lacombe (Group PM, Google DeepMind) — paper author
- Google DeepMind (publication org)
- INSAIT / BgGPT (Bulgaria) — Gemma customer
- Yale University / Cell2Sentence-Scale — Gemma customer
- Arena AI text leaderboard — benchmark platform
- Gemmaverse — community fine-tune ecosystem
- "Intelligence-per-parameter" — Google marketing framing
- Gemini 3 (cloud flagship in lineage)
- 26B MoE / 31B Dense Gemma 4 variants (datacenter scope)
- Mixture of Experts (MoE) architecture
- Effective parameters ("E" = Effective)
- 128K / 256K context windows
- Function calling, structured JSON output, system instructions (base capabilities)
- Video processing capability
- Native audio input for speech recognition (E2B/E4B)
- Apache 2.0 license
- Hugging Face, Kaggle, Ollama distribution
- ~14 wiki-new frameworks (TRL, Transformers.js, Candle, MLX, NVIDIA NIM, NVIDIA NeMo, LM Studio, Unsloth, SGLang, Cactus, Baseten, MaxText, Tunix, Keras)
- NVIDIA Blackwell GPUs, NVIDIA Jetson Orin Nano, AMD ROCm, Google Trillium TPU, Google Ironwood TPU, Sovereign Cloud — hardware/cloud first sourcings
- Android Studio Agent Mode — first wiki sourcing
- Gemma 4 Good Challenge — Kaggle community engagement program

## Quotes (verbatim, short)

- **Headline:** "Purpose-built for advanced reasoning and agentic workflows, Gemma 4 delivers an unprecedented level of intelligence-per-parameter."
- **Lineage:** "Built from the same world-class research and technology as Gemini 3"
- **Capabilities:** "Multi-step planning and deep logic" with "significant improvements in math and instruction-following benchmarks"
- **Agentic:** "Native support for function-calling, structured JSON output, and native system instructions"
- **Multimodal:** "All models natively process video and images, supporting variable resolutions"
- **Audio:** E2B and E4B feature "native audio input for speech recognition and understanding"
- **Performance:** "Gemma 4 outcompetes models 20× its size"
