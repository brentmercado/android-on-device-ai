---
title: "MediaPipe Solutions guide (ai.google.dev / Google AI Edge)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://ai.google.dev/edge/mediapipe/solutions/guide
fetched: 2026-05-02
publisher: Google (ai.google.dev / Google AI Edge)
publication_date: 2025-09-09 (page-reported "last updated")
raw: ../../raw/2025-09-09-mediapipe-solutions-guide.md
tags: [google, mediapipe, mediapipe-solutions, mediapipe-tasks, model-maker, mediapipe-studio, rag, function-calling]
---

# MediaPipe Solutions guide (ai.google.dev / Google AI Edge)

The umbrella overview for MediaPipe Solutions. Materially refines the wiki's understanding of MediaPipe's structure (Solutions is the umbrella; Tasks is one of four sub-products) and supplies the full 23-task catalog. First wiki sourcing of two MediaPipe GenAI tasks (RAG and Function Calling) and the legacy deprecation set (Box Tracking, Objectron, KNIFT, AutoFlip).

## Citation

- **Canonical URL:** https://ai.google.dev/edge/mediapipe/solutions/guide
- **Original URL (redirects 301):** https://developers.google.com/mediapipe/solutions/guide — same `developers.google.com/mediapipe/...` → `ai.google.dev/edge/mediapipe/...` canonicalization pattern.
- **Page-reported "last updated":** 2025-09-09 UTC.
- **Fetched:** 2026-05-02.
- **Snapshot:** [raw/2025-09-09-mediapipe-solutions-guide.md](../../raw/2025-09-09-mediapipe-solutions-guide.md)

## TL;DR

MediaPipe Solutions is a **four-component umbrella**: MediaPipe Tasks (cross-platform APIs), MediaPipe Models (pre-trained models), MediaPipe Model Maker (customization), MediaPipe Studio (browser-based visualization/benchmarking). The catalog is **23 tasks** spanning vision (12), text (3), audio (1), and GenAI (3 — LLM Inference, **RAG**, **Function Calling**). All 23 support Android, Web, Python; only **15 support iOS** (audio + GenAI tasks are iOS-excluded). Model Maker covers only **6 of the 23 tasks** — it's a minority customization tool. **No GA/Beta status labels** per task. Page last-updated 2025-09-09 (older than the GenAI docs, doc-cadence asymmetry continues).

## Key claims

1. **Four-component umbrella structure:**
   - MediaPipe Tasks — "Cross-platform APIs and libraries for deploying solutions."
   - MediaPipe Models — pre-trained, ready-to-run models per solution.
   - MediaPipe Model Maker — customize models with user data.
   - MediaPipe Studio — browser-based visualization and benchmarking.
2. **23-task catalog:**
   - Vision (12): Object detection, Image classification, Image segmentation, Interactive segmentation, Hand landmark detection, Gesture recognition, Image embedding, Face detection, Face landmark detection, Pose landmark detection, Holistic landmark detection, Image generation. *(Extraction said 13; one not individually listed.)*
   - Text (3): Text classification, Text embedding, Language detection.
   - Audio (1): Audio classification.
   - **GenAI (3): LLM Inference, RAG, Function Calling.**
3. **Cross-platform support:** All 23 tasks → Android + Web + Python. 15 tasks (12 vision + 3 text) → iOS. Audio + 3 GenAI tasks NOT iOS-supported. No C++ at this level.
4. **Model Maker scope:** 6 of 23 tasks. Refines the wiki's generic "customize MediaPipe Tasks" framing.
5. **No status labels** (GA/Beta/Preview) per task. Implies all-GA-except-where-deprecated.
6. **Legacy deprecations** (pre-2023, historical): Box Tracking, Objectron, KNIFT, AutoFlip.
7. **Solutions vs Tasks vs Framework:** Solutions = marketing umbrella; Tasks = deployable APIs (one of four components); Framework = separate lower-level tooling.
8. **NNAPI not mentioned** anywhere. Across now 21 wiki sources.

## Notable details

- Page last-updated **2025-09-09**, ~6 months older than the related LLM Inference docs (2026-03-31).
- No Gradle / Maven coordinates at the umbrella level.
- iOS gaps for audio classification and all three GenAI tasks (LLM Inference, RAG, Function Calling) are first-time wiki sourcing.

## Contradictions / agreements with other sources

vs. wiki's prior `mediapipe-tasks.md` framing:

- **Refines the umbrella story.** Wiki had been treating MediaPipe Tasks as the top-level entity. This source clarifies that **MediaPipe Solutions** is the umbrella; Tasks is one of four sub-products. The wiki's `mediapipe-tasks.md` page name stays (most content lives there), but the entity should be expanded to clarify Solutions vs Tasks.

vs. [MediaPipe LLM Inference parent page (2026-03-31)](./2026-03-31-mediapipe-llm-inference.md):

- **Catalog is broader than the GenAI subset.** That source documented LLM Inference (deprecated for Android/iOS). This source confirms two more GenAI tasks exist: **RAG and Function Calling**.
- **Status of RAG and Function Calling on Android — unresolved.** This source lists them as GenAI tasks; the LLM Inference page's deprecation notice is specific to LLM Inference. Whether RAG and Function Calling share the same Android/iOS deprecation is **not explicitly stated** in either source.

vs. [Google AI Edge landing page](./2026-05-01-google-ai-edge-landing.md):

- **Model Maker scope refinement.** The Google AI Edge landing said Model Maker customizes "models in our MediaPipe Tasks with your own data" generically. This source confirms Model Maker covers only 6 of 23 tasks.

## Resolved / partially resolved open questions

- **MediaPipe Solutions structure** — sourced as a four-component umbrella (Tasks + Models + Model Maker + Studio).
- **Full task catalog** — 23 tasks across vision/text/audio/GenAI.
- **Model Maker scope** — 6 of 23 tasks; minority customization tool.
- **Cross-platform iOS gap** — audio + GenAI tasks not iOS-supported.

## New / refined open questions

- **RAG and Function Calling deprecation status on Android/iOS** — unresolved. Three plausibilities:
  - (a) They share the LLM Inference Android/iOS deprecation (likely if deprecation is umbrella-wide for MediaPipe GenAI on mobile).
  - (b) Only LLM Inference is deprecated; RAG and Function Calling remain active on Android.
  - (c) RAG and Function Calling never had Android/iOS support to begin with (consistent with the cross-platform matrix's iOS exclusion).
  Future-source candidates: per-task docs at `/edge/mediapipe/solutions/genai/rag/...` and `/edge/mediapipe/solutions/genai/function_calling/...`.
- **Twenty-third vision task** — extraction said "13 vision" but only 12 individually named. One missing identification.
- **MediaPipe Studio** — first sourcing as a sub-product; specifics not detailed.

## Pages updated

No new entity pages.

Major update:
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — expanded with Solutions umbrella structure, full 23-task catalog, RAG and Function Calling first-mention with status uncertainty, Model Maker scope refinement (6 of 23 tasks), cross-platform matrix, legacy deprecations as historical footnote.

Minor update:
- [Google AI Edge](../entities/google-ai-edge.md) — refine the MediaPipe section under the brand to reflect the four-component Solutions structure (Tasks, Models, Model Maker, Studio).

Other:
- [Overview](../overview.md) — RAG / Function Calling deprecation-status open question added; MediaPipe Solutions umbrella framing refined.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new pages for MediaPipe Studio, MediaPipe Models, MediaPipe Model Maker, RAG, or Function Calling.** Each is a one-line description here. Future per-task or per-tool sources would justify pages.
- **No new pages for the legacy deprecations** (Box Tracking, Objectron, KNIFT, AutoFlip) — out of wiki scope (pre-2023, support ended).
