---
title: Android developer AI Reference page (Google AI Edge SDK Reference)
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, android, ai-edge-sdk, api-reference, historical, dec-2024]
---

# Android developer AI Reference page (Google AI Edge SDK Reference)

## Citation

- **Title on page:** "Google AI Edge SDK Reference"
- **URL:** `https://developer.android.com/ai/reference`
- **Page reported last-updated:** 2024-12-21 UTC
- **Fetched:** 2026-05-02 via WebFetch extraction (not full HTML)
- **Raw snapshot:** [`raw/2024-12-21-android-developer-ai-reference.md`](../../raw/2024-12-21-android-developer-ai-reference.md)

## TL;DR

A package-level API reference index for the **[AI Edge SDK](../entities/ai-edge-sdk.md)** — the Oct 2024 launch SDK at `com.google.ai.edge.aicore:aicore:0.0.1-exp01`, since superseded by the [ML Kit GenAI APIs](../entities/genai-apis.md) family. The page is dated Dec 2024 (predates the May 2025 ML Kit GenAI APIs rebrand by ~5 months) and is still live on `developer.android.com` as of fetch (May 2026), implying the legacy SDK docs are kept around. Documents the full class hierarchy of the AI Edge SDK package — useful for filling out the wiki's prior launch-era-only `ai-edge-sdk.md` content. Class continuity to current `com.google.mlkit:genai-prompt` is implied by name overlaps (`GenerativeModel`, `Content`, `GenerationConfig.Builder`) with the Apr 2026 Gemma 4 source.

## Important: WebFetch misinterpretation correction

> The WebFetch extraction characterized `com.google.ai.edge.aicore` as proof that the **[AICore](../entities/aicore.md) Android system service** has a public developer API. **This is wrong.** The package documented on this page is the **[AI Edge SDK](../entities/ai-edge-sdk.md) package namespace**, distinct from the [AICore](../entities/aicore.md) Android system service. These are two different entities that share "aicore" in their naming. The wiki has been correct to keep them separate.
>
> Recorded explicitly here as a precedent for future ingests where a tool extraction conflates entities the wiki has already disambiguated.

## Key claims

### What the page is

- A package-level API reference index titled "Google AI Edge SDK Reference."
- Documents two Kotlin/Java packages: `com.google.ai.edge.aicore` (main) and `com.google.ai.edge.aicore.java` (Java async wrapper).
- Page reported last-updated date is 2024-12-21 — predates the May 2025 ML Kit GenAI APIs migration. As of fetch (May 2026), the page is still live on `developer.android.com/ai/reference`.

### Package `com.google.ai.edge.aicore` (verbatim contents)

**Classes:** `Candidate`, `Content` (+ `Content.Builder`, `Content.Companion`), `ContentKt`, `DownloadConfig`, `GenerateContentResponse`, `GenerationConfig` (+ `Builder`, `Companion`), `GenerationConfigKt`, `GenerativeModel`, `PartKt`, `TextPart`.

**Interfaces:** `DownloadCallback`, `Part`.

**Exceptions:** `ConnectionException`, `DownloadException`, `GenerativeAIException`, `InferenceException`, `PreparationException`, `TokenizationException`, `UnknownException`.

**Annotations:** `Candidate.FinishReason`, `Content.Role`, `GenerativeAIException.ErrorCode`.

### Package `com.google.ai.edge.aicore.java`

- `GenerativeModelFutures` — Java Future-based async wrapper. Implies Java compatibility for non-Kotlin developers, alongside the primary Coroutine-based Kotlin surface.

### Sub-reference URL pattern

- Package overview at `/ai/reference/com/google/ai/edge/aicore/package-summary`.
- Per-class pages at `/ai/reference/com/google/ai/edge/aicore/[ClassName]`.

## Notable details

- **Page is still live despite Dec 2024 last-update.** The legacy AI Edge SDK reference docs have not been retired ~17 months after the May 2025 rebrand. Weak evidence that the legacy artifact (`com.google.ai.edge.aicore:aicore`) remains published, though the wiki cannot confirm this declaratively from the reference page alone.
- **Exception class set is more granular than current wiki sourcing.** The Apr 2026 [Summarization API](../entities/summarization-api.md) page has `GenAiException` as a single exception type with `ErrorCode` enum values. This Dec 2024 page enumerates seven distinct exception classes: `ConnectionException`, `DownloadException`, `GenerativeAIException`, `InferenceException`, `PreparationException`, `TokenizationException`, `UnknownException`. Whether the current `com.google.mlkit:genai-prompt` surface preserves these seven or collapsed them into a single `GenAiException` is not directly sourced.
- **`DownloadConfig` and `DownloadCallback` interfaces** are public on the AI Edge SDK — implying developer-side hooks into model download lifecycle, analogous to the `Summarizer.downloadFeature(DownloadCallback)` pattern from the Apr 2026 Summarization API page. The download-callback pattern survived the rename.
- **Class-name continuity to current Prompt API.** The Apr 2026 [Gemma 4 source](./2026-04-02-gemma-4-aicore-dev-preview.md) showed `GenerativeModel.getClient(...)` and `Content { text(...) }` builder usage; this Dec 2024 reference shows the same `GenerativeModel`, `Content`, `Content.Builder`, `GenerationConfig.Builder` class hierarchy. Strong evidence that the class hierarchy survived intact during the Gradle namespace migration (Oct 2024 `com.google.ai.edge.aicore:aicore` → Oct 2025 `com.google.mlkit:genai-prompt`).
- **Per-class method signatures NOT extracted.** Only class names were captured. Full method-level surface (parameters, return types, properties) lives on per-class sub-pages, which would require separate fetches and have not been ingested.

## Contradictions/agreements with other sources

- **Agrees with the [Oct 2024 launch announcement](./2024-10-01-gemini-nano-experimental-access-blog.md)** on the package namespace `com.google.ai.edge.aicore` and the `GenerativeModel` class.
- **Agrees with the [Apr 2026 Gemma 4](./2026-04-02-gemma-4-aicore-dev-preview.md) source** on the surviving class hierarchy (`GenerativeModel`, `Content`, `GenerationConfig.Builder`) — class-name continuity is now sourced from both endpoints of the rename.
- **Agrees indirectly with the [ML Kit release notes](./2026-05-02-ml-kit-release-notes.md)** on the AI Edge SDK lineage — this page documents the launch-state class hierarchy that the release notes timeline references.
- **No contradictions** with any current wiki source.

## Pages updated

- [AI Edge SDK](../entities/ai-edge-sdk.md) — major: full Class hierarchy section added, with classes/interfaces/exceptions/annotations enumerated; Dec 2024 reference page status as evidence of the legacy artifact's continued documentation.
- [Prompt API](../entities/prompt-api.md) — minor: cross-reference noting class-hierarchy continuity from the AI Edge SDK predecessor.
- [GenAI APIs](../entities/genai-apis.md) — minor: clarification that the current `com.google.mlkit:genai-prompt` likely inherits the same class hierarchy from the AI Edge SDK predecessor.

## Quotes

(WebFetch extraction did not surface verbatim page text beyond the package/class identifier listing. Direct quotes are not available; class names are extracted as identifiers.)
