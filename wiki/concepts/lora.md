---
title: LoRA (Low-Rank Adaptation)
type: concept
created: 2026-05-02
updated: 2026-05-02
sources: [sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md]
tags: [concept, lora, fine-tuning, gemma, gemini-nano, on-device, parameter-efficient-fine-tuning]
---

# LoRA (Low-Rank Adaptation)

A parameter-efficient fine-tuning technique that adapts a large base model to a specific task or style using small "adapter" weight matrices, rather than fine-tuning the base model's full parameter set. **The wiki's first concept page** — LoRA recurs across the on-device GenAI stack and warrants consolidated documentation.

## What it is

Per the [Google I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Cormac Brick's verbatim framing:

> "LoRA is a fine tuning method that's really easy to use, because firstly, compared to full fine tuning, it uses way less compute, which makes it more affordable. And you can also get great results fine tuning with a relatively small data set. And the resulting LoRA fine tuned files are also pretty small. They're only a few megabytes compared to the base models that are often several gigabytes."

The acronym stands for **"Low-Rank Adaptation."** Mechanically, instead of updating the full weight matrices of the base model during fine-tuning, LoRA introduces small rank-decomposed matrices that approximate the weight delta. The base model stays frozen; only the LoRA matrices are trained.

## Why it matters on-device

Three concrete advantages on-device-AI deployments lean on:

1. **Tiny adapter file sizes.** "Few megabytes" vs base models that are "often several gigabytes" (Cormac, May 2024 I/O). On a constrained mobile device, shipping a few-MB LoRA alongside an existing base model is dramatically cheaper than shipping a fully fine-tuned model.

2. **Multi-LoRA-shared-base pattern.** Per Cormac, May 2024 I/O: "you can use **several small LoRAs on top of the same larger base model** which can make it easy to ship multiple compelling features in a single application, all sharing the same base model." A single Gemini Nano base model can be specialized for many tasks via per-task LoRAs without duplicating the multi-GB base.

3. **Affordable fine-tuning.** "Way less compute" than full fine-tuning + "great results fine tuning with a relatively small data set." Lowers the bar for app developers (and Google itself) to specialize models for narrow tasks.

These advantages make LoRA the wiki's most-cited adaptation technique across both Google-internal and developer-facing on-device GenAI work.

## Two distinct LoRA modes (Google-internal vs developer-facing)

The wiki tracks two separate LoRA roles in the on-device stack:

### Mode A: Google-internal per-API LoRA adapters (ML Kit GenAI APIs)

Google trains task-specific LoRA adapters on top of the [Gemini Nano](../entities/gemini-nano.md) base model and ships them as part of each [ML Kit GenAI API](../entities/genai-apis.md). Per Taj Darra in the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), this is one of the **"four components"** that make up each GenAI API:

1. Base model (Gemini Nano)
2. **Per-task LoRA block** ("low rank adaptation... developed... for each task")
3. Evaluation metrics (cross-device quality standardization)
4. Optimized prompts (Google-internal prompt engineering)

**Quality benchmark** per the [May 2025 launch blog](../sources/2025-05-20-on-device-genai-apis-blog.md):

| Task | Base Nano | + per-API LoRA | Δ |
|---|---|---|---|
| Summarization | 77.2 | 92.1 | **+14.9 pp** |
| Proofreading | 84.3 | 90.2 | +5.9 pp |
| Rewriting | 79.5 | 84.1 | +4.6 pp |
| Image Description | 86.9 | 92.3 | +5.4 pp |

> "Task-specific low-rank adapter models improve base Gemini Nano performance by **5–15 percentage points**."

**Safety-aware LoRA fine-tuning** (Google-internal): per the May 2025 blog, safety is layered — baked into the base model + baked into each per-API LoRA during training + enforced at runtime via input/output classifiers. The LoRA adapters carry safety constraints, not just task adaptation.

**Not developer-controllable** in this mode. App developers consume the LoRA-augmented APIs but don't control the adapter contents.

### Mode B: Developer-facing LoRA (MediaPipe LLM Inference → LiteRT-LM)

Per the [Mar 2026 MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md), apps **can ship their own LoRA-fine-tuned variants** of base models alongside the base. This is the developer-facing surface — apps choose what to specialize the model for and supply the adapter.

**Constraints (sourced via the deprecated MediaPipe LLM Inference API; presumed to carry over to [LiteRT-LM](../entities/litert-lm.md)):**

- **GPU backend only.** LoRA disabled on CPU.
- **Attention layers only:**
  - Gemma family: `q_proj`, `v_proj`, `k_proj`, `o_proj`
  - Phi-2: `dense`
  - Other layers can't be LoRA-fine-tuned.
- **Output:** developer ships base model `.tflite` + LoRA model `.tflite` as a pair.
- **Example community LoRA models cited:** `monsterapi/gemma-2b-lora-maths-orca-200k`, `lole25/phi-2-sft-ultrachat-lora`.

**Caveat on the LiteRT-LM mapping:** the constraints above were sourced from the deprecated MediaPipe LLM Inference API surface (`setLoraPath(...)`). Whether the LoRA surface in LiteRT-LM (the recommended successor) is identical, similar, or different is **not directly sourced** — needs the dedicated LiteRT-LM developer docs.

## Trade-offs

LoRA's trade-offs vs full fine-tuning vs prompt engineering:

| Approach | Quality ceiling | File size | Compute cost | Flexibility | Typical wiki use |
|---|---|---|---|---|---|
| Full fine-tuning | Highest | Same as base (GBs) | Highest | High | Not used on-device per current sources |
| LoRA | High (within ~1 pp of full fine-tune for many tasks) | Tiny (MBs) | Moderate | Per-task | Both Google-internal (per-API adapters) and developer-facing (custom adapters) |
| Prompt engineering | Lower | Zero | Zero (inference-time only) | Highest | Optimized prompts as the "fourth component" of ML Kit APIs (Google-internal); developer use via [Prompt API](../entities/prompt-api.md) |

LoRA sits in the middle of the trade-off space — not as flexible as prompt engineering, not as expensive as full fine-tuning. The "few megabytes" file size makes it uniquely well-suited to on-device deployment where storage and download constraints rule out shipping fully fine-tuned models.

## How Android frameworks expose it

Three sourced surfaces:

1. **[ML Kit GenAI APIs](../entities/genai-apis.md)** — Google-internal per-API LoRA. Developer doesn't see the adapter; just calls `Summarization.getClient()` and gets +14.9 pp quality boost over base Nano.

2. **[MediaPipe LLM Inference API](../entities/mediapipe-tasks.md#llm-inference-api---full-lifecycle-march-2024-launch--march-2026-deprecation)** (deprecated for Android/iOS as of Mar 2026; Web remains GA) — Developer-facing LoRA via `setLoraPath(...)`. Constraints documented above.

3. **[LiteRT-LM](../entities/litert-lm.md)** — named successor to MediaPipe LLM Inference for Android/iOS LLM use cases. Per the [Mar 2026 deprecation page](../sources/2026-03-31-mediapipe-llm-inference.md), apps with LoRA-fine-tuned variants should migrate from MediaPipe LLM Inference to LiteRT-LM. The exact LoRA API surface in LiteRT-LM is not directly sourced (open question).

## Historical timeline

- **2024-05 (Google I/O 2024):** **Developer-facing LoRA support added to MediaPipe LLM Inference API** (only ~2 months after the API's March 2024 launch). Per Cormac in the I/O 2024 transcript: "LLM Inference API now supports LoRA." Multi-LoRAs-shared-base-model pattern explicitly framed. File-size scale ("few megabytes vs gigabytes for base models") publicly stated.
- **2025-05-20 (ML Kit GenAI APIs launch):** Per-API Google-internal LoRA adapters become the architectural basis for the four feature-specific APIs (Summarization, Proofreading, Rewriting, Image Description). Quality boost benchmarks (+5 to +15 pp) published. Safety-aware LoRA fine-tuning framing introduced.
- **2025-05 (Google I/O 2025):** Per-API "four components" framework explicitly attributes LoRA + evaluation metrics + optimized prompts as Google's per-API value-add over base Nano.
- **2025-08-22:** Aug 2025 launch update post reaffirms per-API LoRA adapter architecture; positions LoRA as Google-internal task adaptation.
- **2026-03-31:** MediaPipe LLM Inference deprecated for Android/iOS; LiteRT-LM named as successor. LoRA developer-facing constraints documented (GPU-only, attention-layers-only). Two-mode framework (Google-internal vs developer-facing) becomes explicit.

## Related concepts and entities

- [Gemini Nano](../entities/gemini-nano.md) — the base model that LoRA adapts (in both Google-internal and developer-facing modes).
- [GenAI APIs](../entities/genai-apis.md) — Google-internal LoRA mode; per-API adapters live here.
- [LiteRT-LM](../entities/litert-lm.md) — recommended successor for developer-facing LoRA on Android/iOS.
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — historical home of developer-facing LoRA on mobile (now deprecated for Android/iOS).
- [Prompt API](../entities/prompt-api.md) — alternative adaptation path: prompt engineering instead of LoRA fine-tuning. The two are complementary, not mutually exclusive.

## Open questions

- **LoRA API surface in LiteRT-LM** — the developer-facing LoRA constraints (GPU-only, attention-layers-only) are sourced from the deprecated MediaPipe API. Whether LiteRT-LM preserves the same surface, extends it, or changes it is unsourced.
- **LoRA rank settings** — the actual rank values used in Google's per-API adapters (the "low" in "low-rank") are not sourced.
- **LoRA training data** — Google's per-API LoRA training corpora are not described publicly.
- **QLoRA, AWQ, GPTQ** — quantization-aware LoRA variants and other PEFT techniques are not sourced in any wiki source so far.
- **LoRA + multimodal** — Gemma-3n is multimodal (text+image+audio in); whether LoRA fine-tuning on Gemma-3n covers all modalities or only some is not sourced.

## Sources

- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — first sourced LoRA-on-device announcement (May 2024 add to MediaPipe LLM Inference); file-size scale; multi-LoRAs-shared-base pattern; affordability framing.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — per-API LoRA adapter architecture; quality benchmarks (+5 to +15 pp); safety-aware LoRA fine-tuning framing.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (Android Developers Blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — per-API LoRA architecture publicly described; positions LoRA as Google-internal task adaptation.
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — developer-facing LoRA constraints (GPU-only, attention-layers-only, base + LoRA file pair output); example community LoRA models; resolves the Google-internal-vs-developer-facing distinction.
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — per-API "four components" framework (base + LoRA + evaluation + optimized prompts); Taj Darra's verbatim per-task LoRA framing.
