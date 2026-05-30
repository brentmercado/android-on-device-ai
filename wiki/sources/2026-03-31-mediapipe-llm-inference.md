---
title: "MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference
fetched: 2026-05-02
publisher: Google (ai.google.dev / Google AI Edge)
publication_date: 2026-03-31 (page-reported "last updated")
raw: ../../raw/2026-03-31-mediapipe-llm-inference.md
tags: [google, mediapipe, mediapipe-llm-inference, deprecation, litert-lm, lora, gemma-3n, phi-2, blog-post]
---

# MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge)

The wiki's first source documenting an explicit deprecation event. **MediaPipe LLM Inference for Android/iOS is deprecated**; LiteRT-LM is the named successor for those platforms. Web remains GA. Beyond the deprecation, the source resolves several wiki-current open questions: developer-facing LoRA fine-tuning is real, the `.task` and `.litertlm` formats coexist, and `litert-torch` is "early development" (distinct from the stable `ai-edge-torch`).

## Citation

- **Canonical URL:** https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference
- **Original URL (redirects 301):** https://developers.google.com/mediapipe/solutions/genai/llm_inference — confirms the wiki's URL-canonicalization pattern (old `developers.google.com/...` → `ai.google.dev/edge/...`).
- **Page-reported "last updated":** 2026-03-31 UTC.
- **Fetched:** 2026-05-02.
- **Snapshot:** [raw/2026-03-31-mediapipe-llm-inference.md](../../raw/2026-03-31-mediapipe-llm-inference.md)

## TL;DR

MediaPipe's LLM Inference API has been **deprecated for Android and iOS** with explicit migration guidance to **[LiteRT-LM](../entities/litert-lm.md)**. **Web remains GA.** Supported models: Gemma-3n (E2B/E4B, multimodal), Gemma-3 1B, Gemma-2 2B, Phi-2 (LoRA only). Two model file formats supported: `.task` (traditional MediaPipe bundle) and `.litertlm` (LiteRT-LM format). **Developer-facing LoRA fine-tuning is sourced for the first time** — apps can ship their own attention-layer-fine-tuned models via `setLoraPath(...)`, GPU-only. PyTorch conversion requires Linux + ≥64 GB RAM, CPU-only. The `litert-torch` repo is described as "early development, unstable API" — distinct from the stable `ai-edge-torch` path.

## Key claims

1. **Deprecation event:** MediaPipe LLM Inference for Android and iOS is deprecated. "Migrate your mobile projects to LiteRT-LM to ensure continued support and performance." Web (`numResponses` must be 1) remains GA.
2. **Successor named:** [LiteRT-LM](../entities/litert-lm.md) is the explicit Android/iOS successor.
3. **Supported models** (Web GA path; same models historically supported for the deprecated mobile path): Gemma-3n E2B/E4B (multimodal: text + image + audio), Gemma-3 1B, Gemma-2 2B, Phi-2 (LoRA only).
4. **Model file formats:** `.task` (traditional MediaPipe bundle) AND `.litertlm` (LiteRT-LM format). Both supported.
5. **Developer-facing LoRA fine-tuning** — `setLoraPath(...)`, GPU backend only, attention layers only (q/k/v/o for Gemma; `dense` for Phi-2). Example community models cited: `monsterapi/gemma-2b-lora-maths-orca-200k`, `lole25/phi-2-sft-ultrachat-lora`.
6. **`litert-torch` characterization:** "early development, unstable API, known issues noted." Distinct from the stable `ai-edge-torch` PyTorch conversion path.
7. **PyTorch conversion hardware requirement:** Linux + ≥64 GB RAM, CPU-only. First sourced developer-side hardware requirement for any conversion step.
8. **URL redirect** from `developers.google.com/mediapipe/...` to `ai.google.dev/edge/mediapipe/...` confirms the AI-Edge-brand URL canonicalization pattern.
9. **NNAPI not mentioned.** Across now 19 sources.

## Notable details

- Class hierarchy (deprecated Android path): `LlmInference.createFromOptions(context, options)`, `LlmInferenceOptions.builder()` with `setModelPath` / `setMaxTokens` / `setTopK` / `setTemperature` / `setRandomSeed` / `setLoraPath`. **Wiki keeps this minimal**: a developer shouldn't be writing new code against the deprecated API; the brief class-name record is sufficient for migration context.
- Default values for the deprecated API: `maxTokens=512`, `topK=40`, `temperature=0.8`.
- `preferredBackend` option (CPU or GPU); LoRA requires GPU.
- SentencePiece tokenizer bundled with each model.
- Generative AI Prohibited Use Policy: `policies.google.com/terms/generative-ai/use-policy` — first wiki sourcing.
- Sample repos: `github.com/google-ai-edge/mediapipe-samples` (first wiki sourcing) plus the existing `github.com/google-ai-edge/gallery`.

## Contradictions / agreements with other sources

vs. wiki's prior LiteRT-LM framing:

- **Sharpens LiteRT-LM's positioning.** Wiki had LiteRT-LM as "specialized orchestration layer for LLM-specific complexities" (Jan 2026 production graduation source) and "Nano runtime on Chrome and Pixel Watch." This source adds: **explicit successor to MediaPipe LLM Inference on Android/iOS for developer-shipped LLMs.** The "two consumer populations" framing on `litert-lm.md` (developer-shipped + Google-internal Nano) gains a third dimension: it's also the migration target for existing MediaPipe LLM Inference apps.

vs. [Aug 2025 update post](./2025-08-22-latest-gemini-nano-blog.md):

- **LoRA story refined.** Aug 2025 source described LoRA as Google-internal "per-API task adaptation" deployed by Google for the GenAI APIs. **This source establishes that developer-facing LoRA fine-tuning also exists** (via `setLoraPath`). Both are true: Google does its own LoRA for the ML Kit GenAI APIs (Summarization etc.); developers can do their own LoRA for the MediaPipe LLM Inference / LiteRT-LM paths. Resolves the long-standing wiki open question.

vs. [LiteRT main repo ingest](./2026-05-02-github-litert-repo.md):

- **`litert-torch` vs `ai-edge-torch` ambiguity disambiguated.** That ingest flagged the cross-source ambiguity. This source describes `litert-torch` as "early development, unstable API" — confirming they are different repos with different maturity levels. `ai-edge-torch` is the stable production path; `litert-torch` is an early-development variant.

vs. [Apr 2026 LiteRT overview](./2026-04-21-litert-overview.md):

- **Authoring frameworks consistent** — PyTorch path via `ai-edge-torch`.
- **`.litertlm` format consistent** — both sources describe it; this source pairs it with the older `.task` format.

vs. [Jan 2026 LiteRT Universal Framework post](./2026-01-28-litert-universal-framework-blog.md):

- **Open-weight LLM ecosystem partially overlaps.** Jan 2026 source named Gemma 3, Qwen, Phi, FastVLM as Hugging Face-available models for LiteRT-LM. This source names Gemma-3n (E2B/E4B), Gemma-3 1B, Gemma-2 2B, Phi-2 — narrower because it covers MediaPipe LLM Inference's catalog specifically. The Gemma family is well-represented across both paths.

## Resolved / partially resolved open questions

- **Developer-facing LoRA on Nano-class on-device models** — confirmed (`setLoraPath(...)`). GPU-only, attention layers only.
- **`litert-torch` vs `ai-edge-torch`** — resolved as different repos. `ai-edge-torch` stable; `litert-torch` early development.
- **`.task` model format** — first sourced as a traditional MediaPipe bundle format coexisting with `.litertlm`.
- **URL redirect pattern** — `developers.google.com/mediapipe/...` redirects to `ai.google.dev/edge/mediapipe/...`, same canonicalization pattern as LiteRT.
- **First sourced deprecation event** in the wiki — sets the precedent for how the wiki records future deprecations.

## New / refined open questions

- **Web LLM Inference deprecation timing** — Web is exempt from deprecation. When (if ever) will Web also migrate? Not addressed.
- **Migration tooling** — what's the actual mechanics of moving an existing MediaPipe LLM Inference Android app to LiteRT-LM? Code-shape differences, model-format compatibility, perf differences? Not detailed here; would need the LiteRT-LM docs.
- **Developer LoRA on LiteRT-LM directly** — this source documents LoRA via the deprecated MediaPipe API. Whether the same LoRA fine-tuning surface exists in LiteRT-LM (the recommended successor) is implied but not directly sourced.
- **PyTorch-conversion compute resources** — Linux + ≥64 GB RAM is a real barrier; the wiki should record this as a constraint for app developers planning to ship LoRA-fine-tuned LLMs.

## Pages updated

No new entity pages.

Major update:
- [LiteRT-LM](../entities/litert-lm.md) — positioned as the **explicit successor** to MediaPipe LLM Inference for Android/iOS (first sourced declarative migration target). Developer-facing LoRA fine-tuning capability documented (resolves a wiki open question).

Minor updates:
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — brief LLM Inference deprecation sub-section noting the migration to LiteRT-LM. Deliberately narrow — no full configuration tables or code, since the API is deprecated for Android scope.
- [Gemini Nano](../entities/gemini-nano.md) — Gemma family expansion. Adds Gemma-3n (E2B/E4B multimodal) and Gemma-3 1B to the relationship-to-Gemma section.
- [LiteRT](../entities/litert.md) — `litert-torch` characterization sharpened ("early development, unstable API"); confirms `ai-edge-torch` is the stable production path; resolves the cross-source ambiguity flagged in the prior repo ingest.

Other:
- [Overview](../overview.md) — first sourced deprecation event noted in the Historical timeline (date "by 2026-03-31"); developer-facing LoRA resolution; URL redirect pattern extended.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

## Wiki editorial note

Brent and I discussed whether to file this source given its primary subject (MediaPipe LLM Inference for Android/iOS) is deprecated. The decision was to **file with narrower scope than originally proposed** — capturing the deprecation event itself, the LiteRT-LM successor positioning, and the wiki-current resolutions (developer-facing LoRA, `.task` format, `litert-torch` characterization), but skipping deep API-surface documentation that would give outsized weight to a deprecated Android path. The principle: **file when the source resolves wiki-current questions or records canonical lineage, even if its primary subject is deprecated.**

Per the no-stubs rule:
- **No new entity for `mediapipe-samples` GitHub repo** — one mention.
- **No new entity for the GenAI Prohibited Use Policy** — one URL reference.
- **No new entities for Gemma-3n, Gemma-3 1B, Gemma-2 2B** — folded into the [Gemini Nano](../entities/gemini-nano.md) Gemma family section.
