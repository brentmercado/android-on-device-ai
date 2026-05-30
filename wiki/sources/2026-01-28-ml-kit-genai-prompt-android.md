---
title: "GenAI Prompt API overview (developers.google.com / ML Kit, Android)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.google.com/ml-kit/genai/prompt/android
fetched: 2026-05-02
publisher: Google (developers.google.com / ML Kit)
publication_date: 2026-01-28 (page-reported "last updated")
raw: ../../raw/2026-01-28-ml-kit-genai-prompt-android.md
tags: [google, android, ml-kit, genai-apis, prompt-api, beta, multimodal, partial-yield]
---

# GenAI Prompt API overview (developers.google.com / ML Kit, Android)

The Prompt API overview hub. **Partial-yield source** — gives status (Beta), modality boundary (text + image → text), use cases, and the comparison framework with feature-specific APIs, but explicitly defers integration mechanics (Gradle, code, limits) to sub-pages (`/get-started`, `/prompt-design`, `/select-model` — not yet ingested).

## Citation

- **URL:** https://developers.google.com/ml-kit/genai/prompt/android
- **Page-reported "last updated":** 2026-01-28 UTC (older than the Apr 30 dates on the GenAI hub and Summarization page)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-01-28-ml-kit-genai-prompt-android.md](../../raw/2026-01-28-ml-kit-genai-prompt-android.md)

## TL;DR

Prompt API is **Beta**, accepts **text input or text + image input**, emits **text output**. **No audio** — audio routes through the separate Speech Recognition API. Five sourced use cases: image understanding, translation, summarization, entity extraction, text classification. The page recommends pairing with ML Kit Text Recognition for OCR-style use cases (Prompt API is better at semantic understanding than at raw text extraction). Provides a sourced comparison framework: **Prompt API for flexibility/customization (high effort, prompt engineering required); feature-specific APIs for standard tasks (low effort, fixed fine-tuning)**. Hub page only — no Gradle, no code, no AI Edge SDK migration language; those live on the per-API sub-pages.

## Key claims

1. **Status: Beta**, no SLA, no deprecation policy. Same framing as Summarization.
2. **Modality boundary:** text input or text + image input → text output.
3. **Use cases (sourced):** image understanding, translation, summarization, entity extraction, text classification.
4. **OCR caveat:** "For best results, consider using the ML Kit Text Recognition API to first extract text from an image. Then, use Prompt API to further process the text with the context from the original image." Chained pattern is the recommended approach.
5. **Comparison framework: Prompt API vs feature-specific APIs:**
   - Prompt API: high integration effort (prompt engineering required), more flexibility.
   - Feature-specific APIs: low integration effort, less flexibility (fixed fine-tuning, built-in prompt).
   - Example constraint: "Summarizations can only be in 1-3 bullet points."
   - Recommendation: "Use Prompt API when you need more customization and flexibility; use feature-specific APIs for standard tasks that don't require complex logic."
6. **Sub-page structure:** overview hub + `/get-started` + `/prompt-design` + `/select-model`.
7. **No Gradle, no code, no AI Edge SDK migration language** on this overview hub.
8. **No AICore mention** on this page (consistent with substrate framing).

## Notable details

- **Sample repo:** `github.com/googlesamples/mlkit/tree/master/android/genai` — same repo as the other GenAI APIs.
- **Page-date asymmetry:** the Prompt API hub was last updated 2026-01-28 — about three months earlier than the GenAI hub and Summarization page (2026-04-30). Suggests the Prompt API docs have stabilized; the task-specific APIs got more recent doc attention.

## Contradictions / agreements with other sources

vs. [Summarization API page](./2026-04-30-ml-kit-genai-summarization-android.md):

- **Status:** both Beta, both with the same "no SLA, no deprecation policy" framing. Consistent.
- **Doc structure:** both have an overview + per-feature sub-pages structure. The Prompt API has more sub-pages (`/get-started`, `/prompt-design`, `/select-model`) reflecting its more complex configurability; Summarization had fewer (the doc page did the integration work directly).

vs. [Apr 2026 Gemma 4 announcement](./2026-04-02-gemma-4-aicore-dev-preview.md):

- **API surface:** the Apr 2026 source showed `GenerativeModel.getClient(ModelConfig)` for the Prompt API in the preview channel. This hub page doesn't reproduce that code or any API surface — but doesn't contradict it either.
- **Multimodal:** Apr 2026 source said Gemma 4 / Nano 4 supports text + image + audio. This hub source says the **Prompt API specifically** accepts only text + image input. Resolution: Nano supports audio as a base-model capability (used by the Speech Recognition API), but the Prompt API surface doesn't expose audio input. Per-API capability is narrower than base-model capability — same pattern as the per-API language coverage gap (base 140+; Summarization 3).

vs. [ML Kit GenAI hub](./2026-04-30-ml-kit-genai-overview.md):

- **API set is consistent:** Prompt API listed as Beta on both. Modality boundary (text + image input) confirmed by both — this page just states it more directly.

## Resolved / partially resolved open questions

- **Prompt API modality boundary** — explicit: text + image input only, text output. Audio input is the Speech Recognition API.
- **When to use Prompt API vs task-specific APIs** — sourced comparison framework.
- **Page-date pattern across the ML Kit GenAI docs** — the Prompt API hub is older (Jan 2026) than the task-specific docs (Apr 2026), suggesting differential doc-update cadence.

## New / refined open questions

- **Prompt API Gradle artifact** — presumably `com.google.mlkit:genai-prompt:?` following the Summarization pattern. Not on this hub; lives on `/get-started`.
- **Prompt API code mechanics** — the Apr 2026 Gemma 4 source showed `GenerativeModel.getClient(ModelConfig)`; whether the production (non-preview) API surface is the same or different is unclear.
- **Prompt API per-API limits** — input length, output length, language coverage, content moderation. Not on this hub; lives on `/get-started` or `/prompt-design`.
- **Why the page-date gap?** Prompt API hub is 2026-01-28; other docs are 2026-04-30. Possible signal that the Prompt API docs went into maintenance mode after the task-specific APIs added in Apr 2026.

## Pages updated

New entity page:
- [Prompt API](../entities/prompt-api.md) — first-cut page with sourced status, modality, use cases, comparison framework, doc-URL structure, and explicit gaps for the integration mechanics.

Major updates:
- [GenAI APIs](../entities/genai-apis.md) — Prompt sub-section becomes a one-line cross-link to the new page (parallel to Summarization). Comparison framework (Prompt API vs feature-specific APIs) added at the catalog level.
- [Gemini Nano](../entities/gemini-nano.md) — minor: Prompt API modality boundary (text + image input → text; no audio input).
- [Summarization API](../entities/summarization-api.md) — minor: Prompt API cross-link in See Also.

Other:
- [Overview](../overview.md) — Prompt API entity in state-of-wiki; Prompt-vs-feature-API comparison framework added; Historical timeline reflects 2026-01-28 page date.
- [Index](../index.md) — added Prompt API and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: the Prompt API page is **thinner than Summarization** intentionally. Sub-page ingests of `/get-started`, `/prompt-design`, `/select-model` will fill it out. The page meets the no-stubs bar (real sourced content; not just a stub) but explicitly flags the missing pieces.
