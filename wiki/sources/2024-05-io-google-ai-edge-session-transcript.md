---
title: Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-ai-edge, mediapipe, tensorflow-lite, pytorch, jax, lora, gemma, gemini-nano, qualcomm, model-explorer, may-2024, transcript, historical, high-yield]
---

# Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge

## Citation

- **Source type:** Verbatim transcript of Google I/O 2024 session
- **Video URL:** `https://www.youtube.com/watch?v=uWCX1h9YamI`
- **Companion session card:** [`2024-05-io-google-ai-edge-session.md`](./2024-05-io-google-ai-edge-session.md)
- **Event:** Google I/O 2024 (held May 2024)
- **Speakers:** Sachin Kotwani (Group PM, central AI/ML team — tooling, runtimes, infrastructure); Cormac Brick (Principal SWE, **Core Machine Learning**); Aaron Karp (Google AI Edge platform)
- **Transcript provided by:** Brent (manually pasted from YouTube transcript panel; WebFetch could not extract YouTube content)
- **Filed:** 2026-05-02
- **Raw snapshot:** [`raw/2024-05-io-google-ai-edge-session-transcript.md`](../../raw/2024-05-io-google-ai-edge-session-transcript.md)

## TL;DR

**The wiki's highest-yield ingest by content volume.** Verbatim transcript of the Google I/O 2024 session — pre-LiteRT-rename, pre-AI-Edge-SDK-launch — that dramatically extends the wiki's earliest-sourced timeline. **Major findings:**

1. **MediaPipe LLM Inference API launch anchored to "March 2024"** (Cormac: "in March, we released the MediaPipe LLM Inference API"). Wiki had no launch date before this.
2. **Developer-facing LoRA pushed back to May 2024 (~22 months)** — the wiki's prior anchor was Mar 2026 (MediaPipe LLM Inference deprecation page). LoRA support for MediaPipe LLM Inference was announced as a new I/O 2024 feature, with concrete file-size scale ("few megabytes vs base models that are often several gigabytes") and the multi-LoRAs-shared-base-model pattern.
3. **AI Edge Torch Generative API launched as alpha at I/O 2024** (May 2024). 10% of handwritten C++ performance benchmark; CPU-only at launch with GPU/quantization/MPU/Jax roadmap.
4. **PyTorch beta support for TFLite launched at I/O 2024** with full support promised "later this year" (2024). 70+ tested PyTorch models. Built on Torch Export, PT to E (quantization), Core A10 (operator expression).
5. **Qualcomm QNN TFLite delegate co-announced at I/O 2024** — openly available May 2024. Compatible with Qualcomm silicon from the prior 5 years. Plus Qualcomm AI Hub cloud service.
6. **Three early-access partners named:** Shopify, Niantic, Adobe. Shopify's specific use case (on-device background removal for product images) sourced; Mustafa as partner contact.
7. **Model Explorer made publicly available at I/O 2024** with substantive content — graph visualization tool, Python package (Colab + standalone via pip), tested up to 50,000 nodes, used internally by Waymo and Google Silicon team (specifically for Pixel Nano deployment).
8. **Gemini Nano available with limited Android developer access by May 2024** — predates Oct 2024 broad-developer experimental access via AI Edge SDK.
9. **Tensor G3 + Pixel 8 + Pixel 8 Pro** running Nano (Pixel 8 first sourced; wiki had Pixel 8 Pro only).
10. **TFLite original launch year: 2017** (first sourced).
11. **Stack scale numbers (May 2024):** 100k+ Android apps, 2.7B devices, 1T+ daily interpreter invocations.

Plus first wiki sourcings of: Gemma 7B (web execution), TinyLlama (used in AI Edge Torch demo), Google Photos photo unblur and YouTube Shorts effects (production use cases of MediaPipe + TFLite), MPU terminology variant (vs NPU), and three companion I/O 2024 talks ("Android On-Device AI Under The Hood", "Practical On-Device AI", Gus's Gemma talk).

## Key claims

### Speakers

- **Sachin Kotwani** — "leader in our central AI and ML team thinking about machine learning, running on the edge. And that includes tooling, runtimes, and infrastructure." Group PM (per session card). Personal note: "build mobile apps, backends for those apps, scripts that run on my multiple Raspberry Pis at homes."
- **Cormac Brick** — "engineer working on core machine learning." Principal SWE per session card.
- **Aaron Karp** — "I work on Google's AI Edge platform." Senior PM per session card. **First explicit "Google AI Edge platform" team naming.**

### Stack scale (May 2024, TFLite-era)

- **100,000+ Android apps** using "our stack."
- **2.7 billion devices** running them.
- **1 trillion+ daily interpreter invocations per day.**

These are TFLite-era numbers, sourced before the LiteRT rename. Useful as a pre-rename baseline.

### Hardware

- **Tensor G3** — "third generation Google Tensor G3 chip on the Pixel 8 and Pixel 8 Pro, which is powerful enough to run Gemini Nano fully on the device." First wiki sourcing of:
  - Tensor G3 chip name.
  - **Pixel 8** running Nano (wiki had only Pixel 8 Pro previously for internal Google use).
- **MPU terminology** — Sachin uses "dedicated MPUs" as an alternative term to NPU. Cormac later: "specialized hardware accelerators, sometimes called MPUs." Wiki should note the MPU/NPU naming variation.

### Two trends enabling on-device ML

Per Sachin:
1. ML research advances: distillation and quantization → smaller, more efficient models.
2. More powerful devices with GPUs and dedicated MPUs.

### Production use cases (first sourced for May 2024)

- **Google Photos photo unblur** — "uses MediaPipe and TensorFlow Lite for the popular photo unblur feature, which adds sharpness and brightness to picture imperfect moments with just a tap. The entire feature runs on device, taking advantage of GPU and TPU accelerators where available."
- **YouTube Shorts effects** — "running on device."

### "Google AI Edge" brand framing at May 2024

> "And now, we are bringing all of these technologies under a single umbrella called Google AI Edge, where you'll find all the runtimes, tools, trainings, samples, support, and documentation all in one place to make your life easier. This is now the primary destination where you will find a set of tools that will enable you to bring on device AI to your applications across mobile, web, and embedded devices."

Sachin's "now, we are bringing all of these technologies under a single umbrella" framing suggests **the brand itself was new-ish at I/O 2024** — possibly debuted at I/O 2024 or shortly before. The session is its public unveiling as a unified destination, even though the constituent runtimes (TFLite, MediaPipe) predate this consolidation.

### MediaPipe LLM Inference API — sourced launch timing

- **"In March [2024], we released the MediaPipe LLM Inference API."** — Cormac. **First sourced launch date.**
- "Runs language models entirely on the device... covers web, iOS, and Android."
- "We're calling this an experimental release."
- Pre-optimized models + bring-your-own-weights (Hugging Face ecosystem or own fine-tuned variants).
- **Demos at I/O 2024:** Gemma 2B running fully locally in Chrome (via WebGPU) and on Android. iOS sample also exists.

### LoRA — announced for MediaPipe LLM Inference at I/O 2024

> "Today, we're also excited to announce LoRA support... LoRA is a fine tuning method that's really easy to use, because firstly, compared to full fine tuning, it uses way less compute, which makes it more affordable. And you can also get great results fine tuning with a relatively small data set. And the resulting LoRA fine tuned files are also pretty small. They're only a few megabytes compared to the base models that are often several gigabytes. So now today, LLM Inference API now supports LoRA. So this means you can use several small LoRAs on top of the same larger base model which can make it easy to ship multiple compelling features in a single application, all sharing the same base model."

**Significance:** Wiki had developer-facing LoRA anchored at Mar 2026 (MediaPipe LLM Inference deprecation page). This pushes it back to **May 2024** — ~22 months earlier. **Major timeline correction.**

**First sourced data points:**
- LoRA file size scale: few megabytes vs gigabytes for base models.
- Multi-LoRAs-shared-base-model pattern: "ship multiple compelling features in a single application, all sharing the same base model."
- Reference to "Gus's Gemma talk" earlier at I/O 2024 covering LoRA fine-tuning of Gemma in Keras.

### Gemma 7B + TinyLlama — first wiki sourcings

- **Gemma 7B** announced as "larger model support on the web" — released between MediaPipe LLM Inference's March 2024 launch and I/O 2024.
- **TinyLlama** used as an AI Edge Torch Generative API demo for paraphrasing.

### AI Edge Torch Generative API — alpha launch May 2024

> "Today, we're releasing an initial alpha version of this... So today with our initial launch, we support CPU and PyTorch. And you can expect GPU quantization, MPU support coming along later this year, as well as an equivalent API for Jax."

**Performance benchmark:** "We found it gets within 10% of a handwritten C++ implementation."

Architecture: combines native PyTorch layers with optimized Torch Generative AI library layers. Output models compatible with both MediaPipe LLM Inference API (high-level) and TFLite runtime (low-level).

### Built-in Gemini Nano on Android (May 2024 framing)

- Available with **"limited access on Android"** at I/O 2024.
- "On Android, you may have heard yesterday that this is already available on the most capable Android phones."
- Cross-reference: companion talk **"Android On-Device AI Under The Hood"** for AICore/Nano details.
- Gemini Nano coming to Chrome: "starting on desktop." Companion talk: **"Practical On-Device AI."**

**Significance:** Refines wiki narrative. Limited Android developer access existed by May 2024 — predates the Oct 2024 broad-developer experimental access via AI Edge SDK by ~5 months.

### PyTorch support for TFLite — public beta May 2024

> "PyTorch support for TFLite is publicly available today in beta."

- Full support "coming later this year" (2024).
- **70+ popular PyTorch models tested.**
- Built on PyTorch native features:
  - **Torch Export** — "consistent way to export models."
  - **PT to E** — "for quantization." First wiki sourcing of this name.
  - **Core A10** — "for operator expression in PyTorch." First wiki sourcing.
- Replaces "PyTorch → ONNX → TensorFlow → TFLite" multi-step community paths.
- Repo: `github.com/google-ai-edge/ai-edge-torch` (per Cormac's URL reference).

### Jax support for TFLite — re-anchored at I/O 2024

> "We've updated support and documentation to make this path easier for the wider community to bring Jax models on device."

Internal use already heavy: "All of the generative models that you've heard about today and yesterday, like Gemini and Gemma, are trained in Jax. And we also use Jax for lots and lots of on-device use cases internally."

### Early-access partners (first sourced for I/O 2024)

- **Shopify** — Mustafa named as the contact ("partners like Mustafa and the team at Shopify"). Concrete use case: **"on-device background removal for product images"** in the Shopify app, "available in upcoming release of the Shopify app." First wiki sourcing of a shipping production use of PyTorch via TFLite.
- **Niantic.**
- **Adobe.**

### Qualcomm partnerships (May 2024)

- **QNN TFLite delegate co-announced at I/O 2024** — "openly available today." Compatible with **Qualcomm silicon products from the last 5 years**. Supports "most models in our PyTorch test set and most TensorFlow and Jax models as well." First wiki sourcing of QNN delegate launch.
- **Qualcomm AI Hub** — "cloud service that lets you upload a model and then test it against a wide pool of Android devices." First wiki sourcing.

### Model Explorer — substantive launch at I/O 2024

> "We're excited to announce a new tool under our AI Edge umbrella called Model Explorer."

- Public release at I/O 2024. Previously Google-internal.
- **Use cases:** validate post-conversion architecture, identify quantization candidates (computationally expensive nodes), debug benchmarking/quality tool output.
- **Tested with graphs up to 50,000 nodes.** Gemma 2B has "almost 2,000 nodes."
- **Distribution:** Python package, two modes — Colab (interactive in notebook) or standalone (pip install + browser-based UI).
- **Supports cross-framework input:** TensorFlow, PyTorch, Jax (and others — "as long as you can export your model into one of the formats").
- **Production users (sourced):**
  - **Waymo** — "Model Explorer is a daily essential for Waymo's ML infra team and model building teams."
  - **Google Silicon team** — "Model Explorer's accelerated workflow allows us to swiftly address bottlenecks, leading to the successful launch of multiple image speech and LLM use cases, especially Gemini Nano on Pixel devices." First wiki sourcing of "Google Silicon team" by name.
- **Demo features:** node-by-node benchmarking overlay, sort by execution time, visual highlighting of slow nodes, bookmark views, PNG export, layer flattening, tensor shape overlay on edges, node search.
- **XNNPACK demo data point:** "Without XNNPACK on the left, it takes about 20 milliseconds to run inference on this model. With XNNPACK, it takes barely over 2 milliseconds." Concrete CPU-acceleration speedup figure for MobileNetV3 inference. **First wiki sourcing of XNNPACK by name.**

### TFLite history

> "We launched TensorFlow Lite in 2017."

First sourced launch year for TFLite. Wiki had the TFLite→LiteRT rename (Sep 2024) anchored but no original-launch year.

### Sachin's vision quote

> "Our vision for the future is one where every app you interact with has a fully fluid UI controlled by natural language and completely personalized to you."

Worth preserving as a Google AI Edge team positioning statement at the brand's public unveiling.

### Cross-references to companion I/O 2024 talks

Three sessions referenced as deeper-dives:
- **"Android On-Device AI Under The Hood"** — AICore/Nano details for Android.
- **"Practical On-Device AI"** — Chrome AI APIs and on-device Gemini.
- **Gus's Gemma talk** — Gemma fine-tuning with LoRA in Keras.

These are candidate next-source URLs.

## Notable details

- **The "Google AI Edge" brand framing was a public unveiling.** Sachin's "now, we are bringing all of these technologies under a single umbrella" suggests this was the brand's debut as a unified destination, even though TFLite (2017) and MediaPipe predate it. This refines the wiki's prior framing — May 2024 I/O was likely the **brand's public debut**, not a moment when an already-established brand was being mentioned.
- **MediaPipe LLM Inference's March 2024 launch** is now anchored. The wiki tracked the deprecation event (Mar 2026) but never had the launch date — turns out it's a clean 24-month lifecycle from launch to Android/iOS deprecation.
- **LoRA developer-facing timeline correction is significant.** The wiki's Aug 2025 source had positioned LoRA as Google-internal task adaptation; the Mar 2026 source confirmed developer-facing LoRA. This transcript pushes developer-facing LoRA back to May 2024 — i.e., **LoRA was developer-facing from MediaPipe LLM Inference's first major feature update, ~22 months before the wiki's prior anchor**.
- **Tensor G3 named explicitly** — Tensor was previously sourced in the wiki only as a generic chip family. G3 is the first specific SKU.
- **Pixel 8 (not just Pixel 8 Pro) running Nano** — the wiki had Pixel 8 Pro only for internal Google use. Tensor G3's specs make Pixel 8 also Nano-capable per Sachin.
- **Multi-LoRAs-shared-base-model pattern** is itself a wiki-significant architectural pattern. The Apr 2026 ML Kit GenAI APIs hub shows per-API LoRA adapters; the May 2024 MediaPipe LLM Inference framing of "several small LoRAs on top of the same larger base model" is the predecessor pattern.
- **70+ tested PyTorch models** is a concrete coverage number — useful for thinking about AI Edge Torch's maturity arc from May 2024 alpha → Mar 2026 "stable" framing.
- **Qualcomm QNN delegate's 5-year backward silicon compatibility** at launch is a notable engineering detail. Means most then-recent Snapdragon devices got accelerated TFLite via QNN at launch, not just newest models.
- **Shopify production use of PyTorch via TFLite** is the wiki's first sourced shipping production use of the PyTorch path. Concrete use case (image background removal) and named individual (Mustafa).
- **Model Explorer XNNPACK MobileNetV3 demo** gives concrete CPU-acceleration speedup numbers (20ms → 2ms with XNNPACK) — first wiki sourcing of any XNNPACK speedup metric.
- **Google Silicon team** — first sourced as the team responsible for Gemini Nano's Pixel deployment via Model Explorer for bottleneck identification. Different team from "Google AI Edge platform" (Aaron's team) and "Core Machine Learning" (Cormac's team) — three distinct Google org names sourced from this single transcript.
- **"Hundreds of thousands of apps using TFLite across Android, IoT, and iOS"** (Cormac, looser figure than Sachin's "100,000+") — hints at broader adoption beyond just Android. Suggests IoT and iOS adoption are sizeable too.

## Contradictions / agreements with other sources

- **Refines [companion session-card source](./2024-05-io-google-ai-edge-session.md)** — adds the substantive content the session card abstract didn't include.
- **Refines [Google AI Edge entity page](../entities/google-ai-edge.md)'s** brand history — the brand may have **debuted** at I/O 2024, not just been "active" by then. Sachin's "now, we are bringing all of these technologies under a single umbrella" reads as an unveiling.
- **Refines [MediaPipe Tasks entity page](../entities/mediapipe-tasks.md)'s** LLM Inference deprecation arc — pinpoints the launch at March 2024, making the deprecation lifecycle a clean 24-month arc.
- **Refines [Gemini Nano entity page](../entities/gemini-nano.md)** — limited Android developer access existed by May 2024 (predates Oct 2024 broad access). Tensor G3 + Pixel 8 named.
- **Refines [LiteRT entity page](../entities/litert.md)'s** PyTorch and Jax support history — both anchored at I/O 2024 with concrete launch framing. PT to E + Core A10 + Torch Export added as PyTorch-native dependencies.
- **Refines wiki's LoRA framing** — developer-facing LoRA pushed back from Mar 2026 to May 2024 (~22 months earlier).
- **Strengthens [LiteRT-LM entity page](../entities/litert-lm.md)'s** model inventory — TinyLlama added.

## Pages updated

- **NEW:** [Model Explorer](../entities/model-explorer.md) — graph visualization tool, public release at I/O 2024. **First wiki entity page graduated from inline mention via a single ingest.**
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — major: MediaPipe LLM Inference launch anchored to March 2024; LoRA support announced May 2024; Gemma 7B web execution; cross-platform launch (Android/iOS/web).
- [LiteRT](../entities/litert.md) — major: TFLite 2017 launch year; May 2024 PyTorch beta + Jax support refresh; AI Edge Torch generative API alpha; 70+ tested PyTorch models; 10% C++ benchmark; Tensor G3 named; Google Photos / YouTube Shorts use cases; Torch Export / PT to E / Core A10 PyTorch-native dependencies; XNNPACK first sourced; Qualcomm QNN delegate launch.
- [Gemini Nano](../entities/gemini-nano.md) — major: Tensor G3 + Pixel 8 + Pixel 8 Pro running Nano; limited Android developer access by May 2024 (~5 months before Oct 2024 broad access); Sachin's vision quote; Gemma 7B + TinyLlama added to family table.
- [Google AI Edge](../entities/google-ai-edge.md) — major: brand likely debuted at May 2024 I/O (not just "active by"); four I/O 2024 launches enumerated (AI Edge Torch Generative API alpha, PyTorch beta, Model Explorer public release, QNN delegate co-announcement); first explicit "Google AI Edge platform" team naming via Aaron Karp; "Google Silicon team" first sourced.
- [LiteRT-LM](../entities/litert-lm.md) — minor: TinyLlama added to runnable LLM family.

## Quotes (verbatim)

- **Sachin on stack scale:** "There are over 100,000 apps just on Android using our stack. Those are running on over 2.7 billion devices, which are generating over a trillion daily interpreter invocations per day."
- **Sachin on Tensor G3:** "Our third generation Google Tensor G3 chip on the Pixel 8 and Pixel 8 Pro, which is powerful enough to run Gemini Nano fully on the device."
- **Sachin's vision:** "Our vision for the future is one where every app you interact with has a fully fluid UI controlled by natural language and completely personalized to you."
- **Sachin on the brand:** "Now, we are bringing all of these technologies under a single umbrella called Google AI Edge, where you'll find all the runtimes, tools, trainings, samples, support, and documentation all in one place to make your life easier."
- **Cormac on MediaPipe LLM Inference launch:** "In March, we released the MediaPipe LLM Inference API."
- **Cormac on LoRA:** "Several small LoRAs on top of the same larger base model which can make it easy to ship multiple compelling features in a single application, all sharing the same base model."
- **Cormac on AI Edge Torch performance:** "We found it gets within 10% of a handwritten C++ implementation."
- **Cormac on PyTorch coverage:** "We've tested AI Edge Torch with over 70 popular PyTorch models."
- **Cormac on TFLite history:** "We launched TensorFlow Lite in 2017."
- **Aaron on Model Explorer scale:** "We've tested Model Explorer with graphs containing up to 50,000 nodes."
- **Waymo testimonial:** "Model Explorer is a daily essential for Waymo's ML infra team and model building teams."
- **Google Silicon team testimonial:** "Model Explorer's accelerated workflow allows us to swiftly address bottlenecks, leading to the successful launch of multiple image speech and LLM use cases, especially Gemini Nano on Pixel devices."
