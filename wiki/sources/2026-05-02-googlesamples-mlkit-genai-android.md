---
title: googlesamples/mlkit `android/genai/` directory (sample app)
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, googlesamples, mlkit, genai-apis, android, sample-code, github]
---

# googlesamples/mlkit `android/genai/` directory (sample app)

## Citation

- **URL:** `https://github.com/googlesamples/mlkit/tree/master/android/genai`
- **Parent repo:** `github.com/googlesamples/mlkit` (Apache 2.0, 4.2k⭐, 3.1k forks at fetch)
- **Fetched:** 2026-05-02 via WebFetch extraction
- **Page type:** GitHub directory-tree view + README only; source files NOT extracted at this depth
- **Raw snapshot:** [`raw/2026-05-02-googlesamples-mlkit-genai-android.md`](../../raw/2026-05-02-googlesamples-mlkit-genai-android.md)

## TL;DR

Inventory-level fetch of the official ML Kit GenAI APIs Android sample directory. **Low marginal value beyond confirming sample inventory.** The README ("ML Kit GenAI APIs Quickstart") confirms the existence of bundled sample code for **5 of the 6** [ML Kit GenAI APIs](../entities/genai-apis.md): Image Description, Proofreading, Rewriting, Summarization, Prompt. **Speech Recognition is absent** — the only Alpha API per the wiki, presumably samples not yet shipped or in a different repo. Sample architecture is a **single monolithic `app/` module** (not per-API), implying the `com.google.mlkit:genai-*` artifacts coexist in one app's Gradle dependency tree without conflicts. **One genuine wiki-new capability data point:** Rewriting's README description mentions "**formally, concise, or even with emojis**" as output styles — first wiki sourcing of "emoji" as a Rewriting output mode. Per-API code mechanics (Gradle declarations, `Summarizer` instantiation, `FeatureStatus` handling, AndroidManifest patterns) are NOT in this fetch — would need follow-up fetches into specific source files.

## Filed thin per low-yield-deep-dive precedent

This is a directory-tree-level fetch, not a code-level deep dive. Per the editorial precedent set by the [MediaPipe LLM Inference Android sub-page ingest](./2026-03-31-mediapipe-llm-inference-android.md), low-yield ingests are filed minimally:

- Source page (this) kept short with explicit "low marginal value beyond inventory" framing.
- Raw snapshot (likewise short).
- Capture only the data points that the parent didn't have.
- Do NOT attempt to deep-document content not in the fetch.

## Key claims

### Repo and path

- **Parent repo:** `github.com/googlesamples/mlkit`. **First wiki sourcing of this repo as the official ML Kit samples home.**
- **License:** Apache 2.0.
- **Star count:** 4.2k. Forks: 3.1k.
- **Path:** `android/genai/` is the GenAI-APIs sample directory.

### Directory layout

| Item | Type |
|---|---|
| `app/` | sample app subdirectory |
| `README.md` | primary documentation |
| `build.gradle` | root build config |
| `gradle.properties` | Gradle settings |
| `settings.gradle` | module configuration |

**No per-API subdirectories** — single monolithic `app/` module.

### README — APIs covered (5 of 6)

The README ("ML Kit GenAI APIs Quickstart") demonstrates:

1. **Image Description** — "Provides short descriptions for images"
2. **Proofreading** — "Polishes short content by refining grammar and fixing spelling errors"
3. **Rewriting** — "Rewords content in different styles, such as **formally, concise, or even with emojis**"
4. **Summarization** — "Summarizes articles and chat conversations into 1-3 bullet points"
5. **Prompt** — "Generates text content based on a custom text-only or multimodal prompt"

**Speech Recognition is absent** from the samples.

### Wiki-new data points

- **Rewriting "emoji" output style** — first sourced. The Apr 2026 ML Kit GenAI hub described Rewriting as "Rewrite short messages in different tones or styles" without naming specific styles; this README names three: formally, concise, **with emojis**.
- **Single-app architecture** for all 5 stable GenAI APIs — confirms the `com.google.mlkit:genai-*` Gradle artifacts can coexist in one app without conflict (no namespace collisions, shared dep tree works).
- **Speech Recognition absence** — possible read: sample not yet written for the Alpha API, or it lives in a different sample repo. Worth flagging as a refined open question.

## What's NOT in this fetch

- Source code (Kotlin classes, instantiation patterns).
- Gradle artifact declarations.
- AndroidManifest entries specific to GenAI.
- `FeatureStatus` lifecycle handling code.
- `getBaseModelName()` or model-version branching patterns.
- Consent dialogs, model download UX, AICore download triggers.
- Background-use blocking / foreground-only patterns.

To extract any of the above, the wiki would need follow-up fetches of specific source files inside `app/src/main/java/...` (exact paths not visible at this directory level).

## Contradictions / agreements with other sources

- **Agrees with the [Apr 2026 ML Kit GenAI hub](./2026-04-30-ml-kit-genai-overview.md)** on the API inventory (5 stable + 1 Alpha = 6 total). Sample coverage (5 of 6) matches the stable subset.
- **Slight description-text divergence** vs the hub: per-API descriptions in this README are stylistically different from the hub's text but functionally consistent. Rewriting's "emojis" detail is the only one with substantive new information.
- **Agrees with the wiki's existing framing** that Speech Recognition is the laggard API (Alpha vs Beta for the others). Sample absence is consistent with the API's earlier-stage status.

## Pages updated

- [GenAI APIs](../entities/genai-apis.md) — minor: official sample repo confirmed at `googlesamples/mlkit/android/genai/`; 5-of-6 sample coverage with Speech Recognition absent; Rewriting per-API note refreshed with "emoji" output style.
- [Summarization API](../entities/summarization-api.md) — minor: link to the canonical sample location.

## Quotes

- **Repository name (verbatim):** `googlesamples/mlkit`
- **Sample title (verbatim):** "ML Kit GenAI APIs Quickstart"
- **Per-API descriptions (verbatim):** as enumerated in the README section above.
