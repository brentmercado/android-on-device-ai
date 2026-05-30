---
title: "Announcing Gemma 4 in the AICore Developer Preview (Android Developers Blog)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://android-developers.googleblog.com/2026/04/AI-Core-Developer-Preview.html
fetched: 2026-05-02
publisher: Google (Android Developers Blog)
publication_date: 2026-04-02
authors: ["David Chou (Product Manager)", "Caren Chang (Developer Relations Engineer)"]
raw: ../../raw/2026-04-02-gemma-4-aicore-dev-preview.md
tags: [google, android, gemma, gemma-4, gemini-nano, gemini-nano-4, aicore, aicore-developer-preview, ai-edge-gallery, mediatek, qualcomm, blog-post]
---

# Announcing Gemma 4 in the AICore Developer Preview (Android Developers Blog)

The most recent dated source in the wiki (2026-04-02). Substantive on **three open questions**: (a) introduces concrete current API code (`GenerativeModel.getClient` etc.), (b) confirms the Gemma → Gemini Nano lineage with a forward-compatibility claim, (c) names MediaTek and Qualcomm as AICore accelerator vendors — first non-Google chip vendors in the wiki. Does **not** resolve the AICore distribution-mechanism contradiction.

## Citation

- **URL:** https://android-developers.googleblog.com/2026/04/AI-Core-Developer-Preview.html
- **Publication date:** 2026-04-02
- **Authors:** David Chou (PM), Caren Chang (DevRel)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-04-02-gemma-4-aicore-dev-preview.md](../../raw/2026-04-02-gemma-4-aicore-dev-preview.md)

## TL;DR

Gemma 4 — Google's open-weights model family — is now available to AICore Developer Preview enrollees and **will become "Gemini Nano 4" in production later in 2026**. Two variants: **E4B** (higher reasoning) and **E2B** (3× faster than E4B). Capabilities focus on reasoning, math, time understanding, and image understanding (OCR, charts, handwriting) across 140+ languages. Performance claims: up to 4× faster, up to 60% less battery vs. predecessors. Hardware support is "Google, MediaTek, and Qualcomm" AI accelerators — **first sourced confirmation of non-Google chip vendors** in the AICore stack. The post supplies the wiki's first concrete current API code: `GenerativeModel.getClient(config)` with `ModelReleaseTrack.PREVIEW`, `ModelPreference.FULL`, `checkStatus()`, `FeatureStatus.AVAILABLE`. The class name `GenerativeModel` is **continuous** with the Oct 2024 launch post's `generativeModel.generateContent()`, which is **strong evidence against hypothesis (B)** (two distinct SDKs) for the AI Edge SDK ↔ ML Kit GenAI APIs lineage and supports the rename-with-code-continuity reading.

## Key claims

1. **Gemma 4 is in the AICore Developer Preview** as of 2026-04-02.
2. **Gemma 4 will become Gemini Nano 4** in production "later this year" (2026). Forward-compatibility claim: "code written now will automatically work on Gemini Nano 4-enabled devices."
3. **Two variants**: E4B (higher reasoning), E2B (3× faster than E4B).
4. **Capabilities highlighted**: reasoning (chain-of-thought, conditionals), math, time understanding (calendars, reminders, alarms), image understanding (OCR, charts, handwriting).
5. **Modalities**: multimodal — text, image, audio.
6. **Languages**: 140+.
7. **Performance**: up to 4× faster than previous; up to 60% less battery. No baselines.
8. **Hardware vendors named**: Google, MediaTek, Qualcomm Technologies. First sourced non-Google chip vendor names in the wiki.
9. **CPU fallback exists** for non-AICore devices: "models will initially run on a CPU implementation… not representative of final production performance."
10. **AI Edge Gallery is a Play Store app** at `com.google.ai.edge.gallery`, used as a fallback testing surface for non-AICore devices.
11. **API surface (Kotlin)**:
    ```kotlin
    val previewFullConfig = generationConfig {
        modelConfig = ModelConfig {
            releaseTrack = ModelReleaseTrack.PREVIEW
            preference = ModelPreference.FULL
        }
    }
    val previewModel = GenerativeModel.getClient(previewFullConfig)
    val previewModelStatus = previewModel.checkStatus()
    if (previewModelStatus == FeatureStatus.AVAILABLE) {
        val response = previewModel.generateContent(...)
    }
    ```
12. **No Gradle artifact coordinates, no package names** in the post.
13. **No specific device list** beyond "AICore-enabled devices."

## Notable details

- **Class-name continuity.** Oct 2024: `generativeModel.generateContent(input)`. Apr 2026: `GenerativeModel.getClient(config)` then `previewModel.generateContent(...)`. Same `GenerativeModel` class, same `generateContent` method, same Kotlin Coroutine flavor — across the apparent AI Edge SDK → ML Kit GenAI APIs rename. **Strong evidence the lineage was rename + code-level continuity, not parallel SDKs.**
- **The signup URL is the same as the prior preview source**: `developers.google.com/ml-kit/genai/aicore-dev-preview`. The preview-program enrollment flow appears unchanged.
- **Caren Chang** is named on both this source and the Aug 2025 source. First repeat author in the wiki.
- **No mention of "AI Edge SDK"** or `com.google.ai.edge.aicore` in this post. Consistent with the Aug 2025 source's silent omission.

## Contradictions / agreements with other sources

### Lineage question — partial resolution toward (A) + (C)

The class-name continuity (`GenerativeModel`, `generateContent`) across Oct 2024 and Apr 2026 is **strong evidence against hypothesis (B)** ("two distinct SDKs coexist"). Hypotheses (A) ("rename + reposition") and (C) ("same SDK, different framings") are now both compatible with the evidence — possibly both are true: the Gradle artifact / verbal name changed (rename) but the class hierarchy survived (code-level continuity).

The most economical reading: **(A) rename + (C) code continuity** — Google moved the developer-facing surface from "AI Edge SDK" to "ML Kit GenAI APIs" branding, possibly with new Gradle coordinates, while keeping the underlying class lineage intact. (B) is essentially ruled out.

### Gemma ↔ Nano relationship — first sourced

Prior wiki state: open question on the [Gemini Nano page](../entities/gemini-nano.md): "Relationship to Gemma — Nano is presumably distinct from open-weights Gemma. Where does each fit?" **Now sourced.** Gemma 4 is the open-weights / preview lineage; Gemini Nano is the productized closed/on-device variant. **Gemma 4 → Gemini Nano 4** is the explicit pipeline.

### Hardware vendor scope — first non-Google chips

Prior wiki state: zero non-Google chip vendor mentions. **This source names MediaTek and Qualcomm Technologies** as accelerator vendors AICore can target. No specific chip names yet (no Snapdragon 8 Elite, no Dimensity 9400, no Tensor G6) — but the vendor scope is finally in the wiki. This unblocks future ingests of vendor SDK pages.

### AICore distribution contradiction — unresolved

The post's hardware language is consistent with both readings (system-image-OTA AND Mainline/Play). It doesn't address the OTA-vs-Play-Store question directly. Reconciliation callout on the [AICore page](../entities/aicore.md) stays in force.

### Device list — still vague

"AICore-enabled devices" is the only language. No Pixel 9, Pixel 10, Pixel 11, Samsung, or other names in this source. Sourced device list remains the previous state (Pixel 8 Pro Google-internal, Pixel 9 series developer launch Oct 2024, Pixel 10 series with nano-v3 Aug 2025).

## Resolved / partially resolved open questions

- **Gemma ↔ Gemini Nano lineage** — resolved: Gemma is open-weights/preview; Nano is productized closed/on-device. Gemma N → Nano N is the productization pipeline.
- **AI Edge SDK ↔ GenAI APIs in ML Kit lineage** — strengthened resolution: hypothesis (B) ruled out by class-name continuity; (A) + (C) is the current best reading.
- **Non-Google chip vendor scope** — first sourced (MediaTek, Qualcomm).
- **Current API surface** — first concrete code samples for `GenerativeModel.getClient`, `ModelConfig`, release-track and preference enums, `checkStatus`/`FeatureStatus`.
- **Forward path: Gemini Nano 4** — forecast for "later in 2026" with forward-compatibility for AI-Core-Developer-Preview-tested code.

## New / refined open questions

- **What is Gemma E2B vs E4B beyond "B" suffix and 3× speed delta?** No parameter counts.
- **What is the Gemma 4 → Nano 4 productization actually doing?** Does Nano 4 = Gemma 4 weights packaged for AICore, or is there additional adaptation (more LoRA adapters, distillation, quantization)?
- **`ModelPreference.FULL`** — implies a non-FULL alternative. Lighter / smaller / faster variant? Not enumerated in the post.
- **Specific chips per vendor** — MediaTek and Qualcomm named, but no Dimensity / Snapdragon SKUs.
- **AICore distribution mechanism** — still unresolved.
- **Gradle artifact coordinates for the current API** — not given.
- **Device list expansion** — still unaddressed.
- **Pixel 11 / Tensor G6** — not named, but the "later this year" Nano 4 ship date roughly aligns with a fall 2026 Pixel cycle.

## Pages updated

New entity page:
- [AI Edge Gallery](../entities/ai-edge-gallery.md) — Play Store app at `com.google.ai.edge.gallery`; CPU-fallback testing surface for non-AICore devices.

Major updates to existing entity pages:
- [Gemini Nano](../entities/gemini-nano.md) — added forward-looking Gemini Nano 4 sub-section with Gemma 4 lineage; added Relationship to Gemma sub-section (resolves the open question); added E2B / E4B variants; added 4× / 60% / 3× performance claims; added 140+ languages; added Google/MediaTek/Qualcomm hardware confirmation; added image-understanding capability list (OCR/charts/handwriting).
- [AICore](../entities/aicore.md) — first non-Google chip vendors named (MediaTek, Qualcomm); CPU-fallback path documented for non-AICore devices.
- [AICore Developer Preview](../entities/aicore-developer-preview.md) — added Apr 2026 Gemma 4 launch event; **first concrete code samples** for the current API surface; the new release-track and preference enums; forward-compatibility claim.
- [GenAI APIs](../entities/genai-apis.md) — added concrete API surface (`GenerativeModel.getClient`, `ModelConfig`, `ModelReleaseTrack.PREVIEW`, `ModelPreference.FULL`, `checkStatus()`, `FeatureStatus.AVAILABLE`); noted class-name continuity and partial resolution of the lineage question.
- [AI Edge SDK](../entities/ai-edge-sdk.md) — strengthened lineage analysis: hypothesis (B) ruled out; (A) + (C) is the current best reading.

Minor update:
- [Google AI Edge](../entities/google-ai-edge.md) — promoted AI Edge Gallery from inline mention to cross-link.

Other:
- [Overview](../overview.md) — extended Historical timeline with 2026-04-02; added Hardware section with first sourced non-Google vendors; refined lineage status; refreshed open questions.
- [Index](../index.md) — added AI Edge Gallery page and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No Gemma entity page yet.** Sourced material is about Gemma 4 specifically as a preview for Nano 4; lives as inline content on Gemini Nano. When a future source describes the broader Gemma family in an Android context, page is born.
- **No Qualcomm or MediaTek entity pages yet.** Each is named once. When a vendor SDK source is ingested, those pages get born.
- **No Gemini Nano 4 entity page yet.** Forecast model, not yet released; lives as forward-looking sub-section on Gemini Nano.
- **No Gemma 4 entity page yet.** Lives as a sub-section under Gemini Nano's Relationship to Gemma.
- **No David Chou entity page.** One byline, like Taj Darra.
