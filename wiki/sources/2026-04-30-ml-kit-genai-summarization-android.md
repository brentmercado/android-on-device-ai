---
title: "GenAI Summarization API (developers.google.com / ML Kit, Android)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.google.com/ml-kit/genai/summarization/android
fetched: 2026-05-02
publisher: Google (developers.google.com / ML Kit)
publication_date: 2026-04-30 (page-reported "last updated")
raw: ../../raw/2026-04-30-ml-kit-genai-summarization-android.md
tags: [google, android, ml-kit, genai-apis, summarization, gradle, api-reference, beta, lora]
---

# GenAI Summarization API (developers.google.com / ML Kit, Android)

The first per-API ML Kit GenAI doc page ingested. Highest-resolution source so far on integration mechanics — finally gives the **current Gradle artifact** (`com.google.mlkit:genai-summarization:1.0.0-beta1`), full `Summarizer` class hierarchy, the four-state `FeatureStatus` enum, and per-API limits. **Resolves the AI Edge SDK ↔ ML Kit GenAI APIs lineage at the artifact level** (different Gradle namespaces) and **partially resolves the AICore distribution contradiction** (the "update AICore app" recovery advice implies independent update mechanism).

## Citation

- **URL:** https://developers.google.com/ml-kit/genai/summarization/android
- **Page-reported "last updated":** 2026-04-30
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-04-30-ml-kit-genai-summarization-android.md](../../raw/2026-04-30-ml-kit-genai-summarization-android.md)

## TL;DR

The Summarization API is **Beta**, available via Gradle as `com.google.mlkit:genai-summarization:1.0.0-beta1`, requires **API level 26+** and a locked bootloader. Entry: `Summarization.getClient(SummarizerOptions...)` returning a `Summarizer`. Inference is streaming via `runInference(request) { newText -> ... }` or non-streaming via blocking `.get().summary`. Resource cleanup is manual via `summarizer.close()`. Model availability is checked via `checkFeatureStatus()` returning the four-state `FeatureStatus` enum (`UNAVAILABLE` / `DOWNLOADABLE` / `DOWNLOADING` / `AVAILABLE`); on-demand download via `downloadFeature(DownloadCallback)`. Per-API LoRA adapters are downloaded on first use. Languages: **English, Japanese, Korean** only (despite Gemma 4's 140+ base-model claim). Output formats: `ONE_BULLET` / `TWO_BULLET` / `THREE_BULLET`. Input cap: 4,000 tokens. **The artifact namespace `com.google.mlkit:*`** (vs Oct 2024's `com.google.ai.edge.aicore:*`) **declaratively confirms the rename**.

## Key claims

1. **Gradle artifact: `com.google.mlkit:genai-summarization:1.0.0-beta1`** — first sourced current artifact for the ML Kit GenAI APIs surface.
2. **Min Android API: 26** (Android 8.0).
3. **Bootloader must be locked.** "Not supported on devices with unlocked bootloader."
4. **Status: Beta**, "not subject to any SLA or deprecation policy."
5. **Entry point: `Summarization.getClient(options)`** returning a `Summarizer`. Per-task entry classes (Summarization here; `GenerativeModel` for the Prompt API per the Apr 2026 source).
6. **`FeatureStatus` enum (full set):** `UNAVAILABLE`, `DOWNLOADABLE`, `DOWNLOADING`, `AVAILABLE`.
7. **Download flow:** `checkFeatureStatus()` → if `DOWNLOADABLE`, call `downloadFeature(DownloadCallback)` → `onDownloadCompleted()` → run inference. Per-API LoRA adapter is downloaded; "if Gemini Nano is already downloaded on the device, the feature-specific LoRA adapter model will be downloaded quickly."
8. **Inference patterns:** streaming via `runInference(request) { newText -> ... }`; non-streaming via `.get().summary` blocking future.
9. **Exception type:** `GenAiException`.
10. **Resource cleanup:** manual `summarizer.close()`.
11. **Per-API limits:** input < 4,000 tokens (~3,000 English words); ARTICLE recommended ≥ 300 words; output `ONE_BULLET` / `TWO_BULLET` / `THREE_BULLET`; languages EN / JA / KO; conversation format `<name>: <message>` per line; auto-truncation toggle.
12. **Error codes:** `CONNECTION_ERROR (601)` (AICore not initialized — fix by "updating AICore app then reinstalling your app"), `FEATURE_NOT_FOUND (606)` ("device usually updates within a few minutes to a few hours"), `DOWNLOAD_ERROR` (retry after network).
13. **LoRA quality story confirmed:** "Variations in hardware across different device types may lead to differences in Gemini Nano base model versions… LoRA adapters are applied to mitigate the differences." Aligns with Aug 2025 source.

## Notable details

- **Sample repo:** `github.com/googlesamples/mlkit/tree/master/android/genai`.
- **Coroutine-based async (`await()`)** plus callback-based download progress.
- **No AndroidManifest declarations** documented on this page.

## Contradictions / agreements with other sources

### AI Edge SDK ↔ ML Kit GenAI APIs lineage — fully resolved at artifact level

vs. [Oct 2024 launch post](./2024-10-01-gemini-nano-experimental-access-blog.md):

- Oct 2024 Gradle: `com.google.ai.edge.aicore:aicore:0.0.1-exp01`. Package: `com.google.ai.edge.aicore`.
- Apr 2026 Gradle (this page): `com.google.mlkit:genai-summarization:1.0.0-beta1`. Namespace: `com.google.mlkit:*`.

**Different namespaces, different artifact names, different versioning schemes.** This is declarative evidence the rename was a **real artifact-level migration**, not just a docs surface change. Hypothesis (A) **rename + reposition** is fully confirmed at the Gradle level.

The class-name continuity story (Apr 2026 source: `GenerativeModel.getClient` continuous from Oct 2024's `generativeModel.generateContent`) still stands for the Prompt API. The Summarization API has its own entry class (`Summarization` factory + `Summarizer` runtime), which makes sense as a per-task convenience wrapper added to the SDK after the Prompt API.

**Reading:** the migration was likely (1) Gradle-namespace shift `com.google.ai.edge.aicore` → `com.google.mlkit:genai-*`, (2) addition of task-specific entry-point classes (`Summarization`, `Proofreading`, etc.) for the new task-specific APIs, (3) the original `GenerativeModel.generateContent` API surface preserved for the Prompt API.

### AICore distribution contradiction — partial resolution

The `CONNECTION_ERROR (601)` recovery advice — "Updating AICore app then reinstalling your app should fix it" — implies AICore is **independently updateable**. This is incompatible with strict "OTA-only" framing of the Restricted Package Binding principle and is consistent with **hypothesis (B) Mainline-style updatable system component**.

The `FEATURE_NOT_FOUND (606)` recovery — "device usually updates within a few minutes to a few hours" — also implies progressive rollout, consistent with Play-Services-style staged delivery rather than per-Android-OTA delivery.

**Doesn't fully resolve** (no source explicitly says "AICore is a Mainline module" or gives the canonical update channel). But (B) is now the most-supported hypothesis on the current evidence.

### Per-API differences (refinement)

- **Min Android API levels differ per API:** Summarization is **API 26+**; Speech Recognition Basic (per the [Apr 30 hub](./2026-04-30-ml-kit-genai-overview.md)) is **API 31+**. The hub didn't say API 26+ generically — it's per-API.
- **Languages differ per API:** Summarization supports **EN / JA / KO** only. The Apr 2026 Gemma 4 source's "140+ languages" claim was about base Gemma 4 / Nano 4 capability — per-API rollout is much narrower.

### Class-naming pattern

- **Prompt API** (Apr 2026 preview source): `GenerativeModel.getClient(config)` — class is the entry point.
- **Summarization API** (this source): `Summarization.getClient(options)` returning `Summarizer` — factory/runtime split, with the factory class named for the task.

Not a contradiction — different APIs in the same SDK family use different naming conventions. Probably the same pattern across the other task-specific APIs (Proofreading → `Proofreading.getClient()` returning a `Proofreader`, etc.); not yet sourced for the others.

## Resolved / partially resolved open questions

- **Current Gradle artifact coordinates** — fully sourced: `com.google.mlkit:genai-summarization:1.0.0-beta1`.
- **AI Edge SDK rename** — declaratively confirmed at the artifact level.
- **AICore distribution mechanism** — partially resolved toward (B) Mainline-style updatable system component.
- **`FeatureStatus` enum** — fully enumerated.
- **`GenAiException`** — confirmed as the exception type.
- **Per-API LoRA download flow** — sourced.
- **Per-API API level minimums** — confirmed to differ (Summarization API 26+; Speech Recognition Basic API 31+).
- **Bootloader lock requirement** — first-sourced. Hard runtime constraint.

## New / refined open questions

- **Other APIs' Gradle artifacts** — likely `com.google.mlkit:genai-prompt`, `com.google.mlkit:genai-proofreading`, etc. Not yet sourced; per-API ingests will confirm.
- **Other APIs' min API levels** — Summarization is API 26+, Speech Recognition Basic API 31+, others not specified.
- **Other APIs' language coverage** — Summarization is EN/JA/KO; per-API coverage will likely vary.
- **Other APIs' entry-class pattern** — `Proofreading`, `Rewriting`, `ImageDescription`? Or different names? Not yet sourced.
- **Definitive AICore distribution-mechanism declaration** — still no source explicitly says Mainline. Hypothesis (B) is now best-supported but not declaratively confirmed.
- **`com.google.ai.edge.aicore:aicore` artifact status** — is the old artifact still published (deprecated but available), or removed? No source addresses.

## Pages updated

New entity page:
- [Summarization API](../entities/summarization-api.md) — Gradle artifact, class hierarchy, code, limits, error codes, LoRA download.

Major updates:
- [AI Edge SDK](../entities/ai-edge-sdk.md) — lineage analysis closes; (A) rename confirmed at the Gradle level.
- [GenAI APIs](../entities/genai-apis.md) — Summarization sub-section becomes cross-link to the new page; full `FeatureStatus` enum documented; per-API differences documented at catalog level.
- [AICore](../entities/aicore.md) — partial resolution of the distribution contradiction; (B) Mainline-style updatable system component is now best-supported hypothesis.
- [Gemini Nano](../entities/gemini-nano.md) — per-API language coverage refinement (Summarization EN/JA/KO, despite base-model 140+); Summarization minimum is API 26+.

Other:
- [Overview](../overview.md) — lineage open question closes; partial distribution resolution; Summarization API entity in state-of-wiki.
- [Index](../index.md) — added Summarization API and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **Per-API entity pages for Prompt, Proofreading, Rewriting, Image Description, Speech Recognition** are not created yet. They get pages when their per-API ML Kit doc is ingested (analogous to this Summarization ingest).
- **No new chip / OEM / device pages.**
