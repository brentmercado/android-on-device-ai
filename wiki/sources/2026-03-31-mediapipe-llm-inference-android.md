---
title: "MediaPipe LLM Inference guide for Android (deep-dive sub-page; minimal review)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android
fetched: 2026-05-02
publisher: Google (ai.google.dev / Google AI Edge)
publication_date: 2026-03-31 (page-reported "last updated")
raw: ../../raw/2026-03-31-mediapipe-llm-inference-android.md
tags: [google, mediapipe, mediapipe-llm-inference, deprecation, android, gradle, minimal-review]
---

# MediaPipe LLM Inference guide for Android (deep-dive sub-page; minimal review)

**Low-yield deep-dive sub-page** of the already-filed [parent MediaPipe LLM Inference page](./2026-03-31-mediapipe-llm-inference.md). The parent ingest covered the deprecation event, LiteRT-LM successor positioning, developer-facing LoRA confirmation, and broader API context. This Android sub-page is mostly a deeper version of the parent with the same deprecation notice. The wiki captures three items that the parent didn't have, with explicit "minimal review" framing — see [editorial note](#editorial-note) below.

## Citation

- **Canonical URL:** https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android
- **Original URL (redirects 301):** https://developers.google.com/mediapipe/solutions/genai/llm_inference/android — same `developers.google.com/mediapipe/...` → `ai.google.dev/edge/mediapipe/...` pattern as the parent ingest.
- **Page-reported "last updated":** 2026-03-31 UTC.
- **Fetched:** 2026-05-02.
- **Snapshot:** [raw/2026-03-31-mediapipe-llm-inference-android.md](../../raw/2026-03-31-mediapipe-llm-inference-android.md)

## TL;DR

The Android-specific MediaPipe LLM Inference deep-dive page. Same deprecation notice and recommendation as parent ("migrate to LiteRT-LM"). Three items captured that the parent didn't:

1. **Gradle artifact for the deprecated path:** `com.google.mediapipe:tasks-genai:0.10.27`.
2. **Audio input format:** mono `.wav` for Gemma-3n audio input.
3. **Migration tooling gap confirmed:** the deeper Android-specific page provides **zero migration code, conversion utilities, or step-by-step migration path** — confirms the gap flagged in the prior log entry as an open question.

The deeply-deprecated-API surface (full code samples, configuration tables, multimodal mechanics) is **not extracted** here, consistent with the wiki's editorial principle for handling deprecated content.

## Key claims

1. **Gradle artifact (deprecated path):** `com.google.mediapipe:tasks-genai:0.10.27`.
2. **Audio input format requirement:** mono `.wav` (Gemma-3n audio path).
3. **No migration tooling documented** anywhere on the MediaPipe LLM Inference docs surface (parent or Android sub-page). Recommendation only ("migrate to LiteRT-LM") with no actionable mechanics.
4. **Same deprecation notice** as parent. Repeated identically on both pages.
5. **NNAPI not mentioned.** Across now 20 wiki sources.

## Notable details

- **No Android min SDK statement** on this page.
- **No latency / model-size / throughput numbers.**
- **No statement on whether developer LoRA carries over to LiteRT-LM directly** — the page documents LoRA for the deprecated MediaPipe API only.
- **Multimodal code examples** for Gemma-3n exist on this page but are not extracted (deprecated-API surface, deliberately not documented per wiki editorial principle).

## Contradictions / agreements with other sources

vs. [parent MediaPipe LLM Inference page](./2026-03-31-mediapipe-llm-inference.md):

- **Identical deprecation notice.** No deviation.
- **Adds Gradle artifact**, audio format, and confirms migration gap.
- **Otherwise no new substantive content.**

vs. wiki's "migration mechanics" open question (logged in the prior MediaPipe ingest):

- **Confirmed unresolved.** Even the deeper Android-specific page provides no migration tooling. The migration gap is real and persistent across the docs surface.

## Resolved / partially resolved open questions

- **Gradle artifact for the deprecated MediaPipe LLM Inference Android path** — sourced as `com.google.mediapipe:tasks-genai:0.10.27`.
- **Migration tooling gap from MediaPipe LLM Inference Android to LiteRT-LM** — confirmed as undocumented (negative result; previously a wiki open question).

## New / refined open questions

None new. The "migration mechanics" question previously flagged remains open after this ingest; this source confirms the gap rather than closing it.

## Pages updated

No new entity pages.

Minor update:
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — added Gradle artifact `com.google.mediapipe:tasks-genai:0.10.27` and migration-gap observation as a brief paragraph in the existing LLM Inference deprecation sub-section.

Other:
- [Overview](../overview.md) — minor: migration-gap observation noted; NNAPI absence count incremented.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry documenting the low-yield-deep-dive precedent.

## Editorial note

This is a **minimal-review filing**. Per the editorial principle established in the prior MediaPipe LLM Inference ingest — "**file when the source resolves wiki-current questions or records canonical lineage, even if its primary subject is deprecated**" — this source weakly satisfies both:

- **Resolves a question** (negative result: migration tooling not documented).
- **Records canonical lineage** (specific Gradle artifact for the deprecated path).

Sets a precedent for handling **deep-dive sub-pages of already-filed deprecated-parent sources**: file thin, capture the new data points, and explicitly note "low marginal value" on the source page so future ingests don't re-expand the source unnecessarily.

Per the no-stubs rule: no new entity pages. The three new data points fit on existing pages.
