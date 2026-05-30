---
title: "ML Kit Release Notes (developers.google.com)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.google.com/ml-kit/release-notes
fetched: 2026-05-02
publisher: Google (developers.google.com / ML Kit)
publication_date: continuously updated; latest entry 2026-04-02 at fetch
raw: ../../raw/2026-05-02-ml-kit-release-notes.md
tags: [google, android, ml-kit, genai-apis, release-notes, version-history, lineage]
---

# ML Kit Release Notes (developers.google.com)

The ML Kit release-notes timeline. **Highest-yield single source for lineage timing** — gives the precise rename date (2025-05-14 for four feature APIs; 2025-10-29 for the Prompt API) and full version history for every `com.google.mlkit:genai-*` artifact. Reveals that the AI Edge SDK → ML Kit GenAI APIs rename was **sequential**, not a single event.

## Citation

- **URL:** https://developers.google.com/ml-kit/release-notes
- **Type:** Continuously-updated chronological release-notes page.
- **Fetched:** 2026-05-02. Latest entry at fetch: 2026-04-02. Earliest extracted: 2022-01-25.
- **Snapshot:** [raw/2026-05-02-ml-kit-release-notes.md](../../raw/2026-05-02-ml-kit-release-notes.md)

## TL;DR

The four feature-specific GenAI APIs (Image Description, Proofreading, Rewriting, Summarization) launched **2025-05-14** as `com.google.mlkit:genai-*:1.0.0-beta1`. The Prompt API stayed under the original AI Edge SDK namespace until **2025-10-29** when it migrated as `com.google.mlkit:genai-prompt:1.0.0-alpha1`. Speech Recognition launched **2026-01-28** as Alpha. Prompt API has the most active evolution (3 versions in 5 months); the feature APIs haven't had a published version bump since launch. **No "previously known as AI Edge SDK" language anywhere** — the rename was silent at the release-notes level. **No deprecation notices** for any AI-related artifact.

## Key claims

1. **2025-05-14: four feature-specific APIs launch as `1.0.0-beta1`** — Image Description, Proofreading, Rewriting, Summarization. All four under the `com.google.mlkit:genai-*` namespace.
2. **2025-10-29: Prompt API migrates** as `com.google.mlkit:genai-prompt:1.0.0-alpha1`. ~13 months after the original Oct 2024 AI Edge SDK launch.
3. **2026-01-28: Speech Recognition launches** as `com.google.mlkit:genai-speech-recognition:1.0.0-alpha1`. **Same day, Prompt API graduates** to `1.0.0-beta1` with explicit cache management.
4. **2026-04-02: Prompt API model selection** in `genai-prompt:1.0.0-beta2` — adds `ModelReleaseTrack` / `ModelPreference` API surface (matches the [Gemma 4 announcement](./2026-04-02-gemma-4-aicore-dev-preview.md) of the same date).
5. **The four feature APIs haven't been version-bumped** since 2025-05-14 per this source. Stable in production.
6. **No AI Edge SDK migration language** in release notes.
7. **No deprecation notices** for any AI-related artifact.
8. **AICore is referenced as a program**, not an artifact — consistent with substrate framing.

## Refined lineage (sourced timeline)

| Date | Event | Artifact / Source |
|---|---|---|
| 2024-10-01 | AI Edge SDK launches | `com.google.ai.edge.aicore:aicore:0.0.1-exp01` |
| 2025-05-14 | **Four feature-specific GenAI APIs launch** under ML Kit namespace | `com.google.mlkit:genai-{image-description,proofreading,rewriting,summarization}:1.0.0-beta1` |
| 2025-08-22 | nano-v3 + Pixel 10 launch | (Aug 2025 blog; per-API state matches the four-API set above) |
| 2025-10-29 | **Prompt API migrates** to ML Kit namespace | `com.google.mlkit:genai-prompt:1.0.0-alpha1` |
| 2026-01-28 | Speech Recognition launches; Prompt API → Beta | `genai-speech-recognition:1.0.0-alpha1`, `genai-prompt:1.0.0-beta1` |
| 2026-04-02 | Gemma 4 in AICore Developer Preview; Prompt API adds model selection | `genai-prompt:1.0.0-beta2` |

**The rename was a 17-month sequential migration**, not a single event. The Aug 2025 blog post highlighted only four APIs (the May 2025 launch set) because the Prompt API hadn't yet migrated to ML Kit at that point.

## Contradictions / agreements with other sources

vs. wiki's prior reading of the lineage:

- **Refines (A) rename + reposition** from "single event sometime in 2025" to "sequential migration starting 2025-05-14 (four feature APIs) and finishing 2025-10-29 (Prompt API)."
- **Resolves the Aug 2025 highlight-list mystery.** Aug 2025 blog post mentioned only four APIs (Summarization, Proofreading, Rewriting, Image Description) and not Prompt. Wiki had attributed this to "highlight choice." Actual reason: the Prompt API didn't yet have a `com.google.mlkit:genai-prompt` artifact at that time (it launched ~2 months later).
- **Agrees with Apr 2026 Gemma 4 source** on the model-selection feature shipping 2026-04-02 — same date for the blog post and the artifact bump.
- **Agrees with Jan 2026 Prompt API hub source** on the page-update date — same date as the `genai-prompt:1.0.0-beta1` release.

vs. wiki's prior next-source priorities:

- **The "May 2025 blog post"** was the wiki's #1 next-source for declarative confirmation of the rename. The release notes give the rename date precisely (2025-05-14) and the artifact coordinates. The blog post would still add narrative context (why the rename, who decided, etc.) but is no longer load-bearing.

## Resolved / partially resolved open questions

- **Exact rename date(s)** — sequential migration: 2025-05-14 (four feature APIs), 2025-10-29 (Prompt API).
- **All six API Gradle coordinates** — fully sourced.
- **Prompt API version history** — alpha1 (Oct 2025), beta1 (Jan 2026), beta2 (Apr 2026).
- **Speech Recognition launch date and status** — 2026-01-28 as Alpha.
- **Why Aug 2025 blog highlighted four APIs not all six** — Prompt API hadn't yet migrated; Speech Recognition didn't exist.
- **AI Edge SDK rename was silent** — confirmed by absence of migration language.

## New / refined open questions

- **`com.google.ai.edge.aicore:aicore` artifact status** — still no source addresses whether it was deprecated, removed, or is still published. Release notes don't cover it (different namespace).
- **Prompt API "explicit cache management" feature** — added Jan 2026; no other source describes it. New open area.
- **Why feature APIs haven't been version-bumped since May 2025** — ~12 months of stability (good) vs lack of feature evolution (less clear). Not addressed.
- **Other Prompt API beta2 changes** beyond model selection — release-notes entry is brief.

## Pages updated

No new entity pages.

Major updates:
- [Prompt API](../entities/prompt-api.md) — full version history (alpha1 → beta1 → beta2 with cache management and model selection); confirmed Gradle artifact `com.google.mlkit:genai-prompt`.
- [GenAI APIs](../entities/genai-apis.md) — new Release timeline section with all dates and version progressions; per-API table updated with launch dates and current versions for all six APIs.
- [AI Edge SDK](../entities/ai-edge-sdk.md) — refined lineage: rename was sequential, with Prompt API persisting under AI Edge SDK namespace until Oct 2025 (~13 months after launch).
- [Summarization API](../entities/summarization-api.md) — minor: launch date (2025-05-14) and that it shipped alongside three sibling APIs as a single launch event.
- [Gemini Nano](../entities/gemini-nano.md) — minor: timeline anchor (rename dates), cache-management feature flagged.

Other:
- [Overview](../overview.md) — Historical timeline gets precise rename dates; "May 2025 blog post" priority closes (no longer needed for rename confirmation); next-source priorities refreshed.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: no new entity pages for the four feature APIs without their own pages yet (Proofreading, Rewriting, Image Description, Speech Recognition). They each now have launch date + Gradle coord + status, but the per-API ML Kit doc pages will have full code, limits, etc. — that's the right moment to split.
