---
title: AI Edge SDK (Android, on-device)
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-30-ml-kit-genai-summarization-android.md, sources/2026-05-02-ml-kit-release-notes.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2024-12-21-android-developer-ai-reference.md]
tags: [google, android, ai-edge-sdk, on-device, gemini-nano, aicore, gemma-4, historical]
aliases: [AI Edge SDK]
---

# AI Edge SDK (Android, on-device)

The developer-facing SDK Google shipped on **2024-10-01** to give all Android developers access to [Gemini Nano](./gemini-nano.md) on-device. Sourced from the [Gemini Nano experimental access announcement](../sources/2024-10-01-gemini-nano-experimental-access-blog.md). Distinct package and Gradle coordinates from anything in the current ML Kit GenAI APIs documentation. **The relationship between AI Edge SDK and today's [GenAI APIs](./genai-apis.md) in [ML Kit](./ml-kit.md) is unresolved by current sources** — see the lineage discussion below.

> **Scope note:** "AI Edge SDK" is also the name of a broader cross-platform **[Google AI Edge](./google-ai-edge.md)** brand surface. This page describes the **on-device, Android-developer SDK** as documented at the Oct 2024 experimental-access launch, addressing Nano via AICore. If a future source reveals that the broader AI Edge brand and this SDK share a name by accident, the page will need disambiguation.

## At launch (2024-10-01)

- **Gradle dependency:** `implementation("com.google.ai.edge.aicore:aicore:0.0.1-exp01")`
- **Package:** `com.google.ai.edge.aicore`
- **Documentation URL:** `developer.android.com/ai/gemini-nano/experimental` (note the `/experimental` suffix; distinct from today's `/ai/gemini-nano`)
- **Devices:** Pixel 9 series only.
- **Modality:** text-to-text only.
- **Lifecycle status:** experimental, "for development purposes, not for production usage at this time."
- **Enrollment:** none — adding the Gradle dep was sufficient.

## Class hierarchy (sourced from Dec 2024 reference page)

The [Dec 2024 Android developer AI Reference page](../sources/2024-12-21-android-developer-ai-reference.md) (titled "Google AI Edge SDK Reference," at `developer.android.com/ai/reference`) documents the full package contents of `com.google.ai.edge.aicore` as of Dec 2024.

**Package `com.google.ai.edge.aicore`:**

| Kind | Members |
|---|---|
| Classes | `Candidate`, `Content` (+ `Content.Builder`, `Content.Companion`), `ContentKt`, `DownloadConfig`, `GenerateContentResponse`, `GenerationConfig` (+ `Builder`, `Companion`), `GenerationConfigKt`, `GenerativeModel`, `PartKt`, `TextPart` |
| Interfaces | `DownloadCallback`, `Part` |
| Exceptions | `ConnectionException`, `DownloadException`, `GenerativeAIException`, `InferenceException`, `PreparationException`, `TokenizationException`, `UnknownException` |
| Annotations | `Candidate.FinishReason`, `Content.Role`, `GenerativeAIException.ErrorCode` |

**Package `com.google.ai.edge.aicore.java`:**

- `GenerativeModelFutures` — Java Future-based async wrapper for non-Kotlin callers.

**Status of this reference page (May 2026):** Still live on `developer.android.com/ai/reference` despite a Dec 2024 last-update date — well past the May 2025 ML Kit GenAI APIs rebrand and the Oct 2025 Prompt API migration. **Weak evidence that the legacy artifact `com.google.ai.edge.aicore:aicore` remains published, since its docs have not been retired.** Not declarative confirmation.

**Class-hierarchy continuity to current `com.google.mlkit:genai-prompt`:** The [Apr 2026 Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) showed `GenerativeModel.getClient(...)` and `Content { text(...) }` builder usage. The Dec 2024 reference page documents the same `GenerativeModel`, `Content`, `Content.Builder`, `GenerationConfig.Builder` class names. Strong evidence the class hierarchy survived the Gradle namespace migration intact; only the package path changed (`com.google.ai.edge.aicore` → `com.google.mlkit.genai.prompt` or similar — current package path not directly sourced).

**Exception model:** Seven distinct exception classes here, vs the single `GenAiException` with an `ErrorCode` enum on the Apr 2026 Summarization API page. Whether the current Prompt API preserves these seven, collapsed them, or follows a different model is not directly sourced.

## API surface (Kotlin, Coroutine-based)

```kotlin
scope.launch {
    val input = "I want you to act as an English proofreader. I will provide you texts..."
    val response = generativeModel.generateContent(input)
    print(response.text)
}
```

Multi-string input via a `content { text(...) }` builder:

```kotlin
val response = generativeModel.generateContent(
    content {
        text("I want you to act as an English proofreader...")
        text("Once you have finished reviewing the text...")
        text("These arent the droids your looking for.")
    }
)
```

Customizable inference parameters: temperature, top K, candidate count, max output tokens.

## Lineage: AI Edge SDK → ML Kit GenAI APIs (sequential rename, sourced)

**Fully resolved by the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md).** The rename was a **sequential migration over ~13 months**, not a single event:

| Date | Event |
|---|---|
| **2024-10-01** | AI Edge SDK launches at `com.google.ai.edge.aicore:aicore:0.0.1-exp01`. Single API: `generativeModel.generateContent(input)`. |
| **2025-05-14** | Four feature-specific APIs launch under the new ML Kit namespace: `com.google.mlkit:genai-{image-description,proofreading,rewriting,summarization}:1.0.0-beta1`. **The AI Edge SDK Prompt API stays in place.** This is the brand-level ML Kit GenAI APIs introduction. |
| **2025-08-22** | Aug 2025 update post highlights only the four feature APIs (Prompt hadn't migrated yet; Speech Recognition didn't exist). |
| **2025-10-29** | **Prompt API migrates** to `com.google.mlkit:genai-prompt:1.0.0-alpha1`. The original AI Edge SDK call site (`com.google.ai.edge.aicore:aicore` with `generativeModel.generateContent`) is replaced by `com.google.mlkit:genai-prompt` with `GenerativeModel.getClient(...)`. |
| **2026-01-28** | Speech Recognition launches; Prompt API graduates to Beta with cache management. |
| **2026-04-02** | Prompt API beta2 with model selection. |

**Resolved reading:**

- **(A) Rename + reposition is real, confirmed at the artifact level, and dated.** Two-phase migration: brand-level introduction with four feature APIs (May 2025), then Prompt API migration (Oct 2025).
- **(C) Code-level continuity is partially real for the Prompt API.** The `GenerativeModel` class name and `generateContent` method survived from Oct 2024 to today (now under the new package path in `com.google.mlkit:genai-prompt`). Migrating from the Oct 2024 artifact to current `genai-prompt` likely requires a Gradle update + import-path changes; the API shape is roughly preserved.
- **(B) Two distinct parallel SDKs — ruled out.** The Gradle migration replaced the original artifact rather than living alongside it.
- **The 13-month gap (Oct 2024 to Oct 2025)** during which the Prompt API stayed in the AI Edge SDK namespace while the feature-specific APIs got the new namespace is itself notable — it means an Oct 2024 launch app using `generativeModel.generateContent` would have continued to work without changes through that whole period.

**Remaining open detail:** is `com.google.ai.edge.aicore:aicore` still published (deprecated but available) or removed? **Not addressed declaratively by any source.** Weak evidence toward "still published" comes from the [Dec 2024 reference page](../sources/2024-12-21-android-developer-ai-reference.md) being still live on `developer.android.com/ai/reference` as of May 2026 — Google has not retired the legacy SDK reference docs. Plausibly deprecated as of Oct 29 2025 (when `genai-prompt` migrated), but no source declares either status.

**Wiki stance:** keep this page as the historical record of the launch state and the lineage timeline. Current developer guidance lives on [GenAI APIs](./genai-apis.md), [Prompt API](./prompt-api.md), [Summarization API](./summarization-api.md), etc. The AI Edge SDK is not a current product; it is the predecessor.

## Resources cited at launch

- Sample app: `github.com/android/ai-samples`.
- Video walkthrough: `youtu.be/EpKghZYqVW4`.
- Integration guide: `developer.android.com/ai/gemini-nano/experimental`.
- Prompting strategies (cloud Gemini, but referenced for guidance): `ai.google.dev/gemini-api/docs/prompting-strategies`.

## Open questions

- **Is `com.google.ai.edge.aicore:aicore` still published?** Whether the original artifact is deprecated-but-available or fully removed is not addressed declaratively by any source. The [Dec 2024 reference page](../sources/2024-12-21-android-developer-ai-reference.md) being still live as of May 2026 is weak architectural-plausibility evidence for "still published."
- **Migration mechanics for existing Oct 2024 code.** A developer with a working app on `com.google.ai.edge.aicore:aicore:0.0.1-exp01` — does Google publish a migration guide? Just update Gradle and recompile? Class-package import path changes likely required given the namespace change.
- **Relationship to the "Android AICore (Beta)" Play Store app** documented in the [AICore Developer Preview](./aicore-developer-preview.md). The AI Edge SDK's app-side runtime was AICore; the rename presumably preserves that relationship.

## See also
- [Gemini Nano](./gemini-nano.md) — the model the SDK calls.
- [AICore](./aicore.md) — the system service hosting Nano.
- [GenAI APIs](./genai-apis.md) — the apparently successor / sibling SDK on the current docs.
- [ML Kit](./ml-kit.md) — current home of the GenAI APIs.
- [AICore Developer Preview](./aicore-developer-preview.md) — current opt-in channel for pre-release Nano (a separate program).

## Sources
- [Gemini Nano experimental access available on Android (Android Developers Blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — Oct 2024 launch with `com.google.ai.edge.aicore:aicore:0.0.1-exp01`.
- [Android developer AI Reference page (Dec 2024 reference, fetched May 2026)](../sources/2024-12-21-android-developer-ai-reference.md) — full class hierarchy of the AI Edge SDK package; reference page still live well past the rebrand; weak evidence the legacy artifact remains documented.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (Android Developers Blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — does **not** mention AI Edge SDK; silent terminology shift to "ML Kit GenAI APIs."
- [Announcing Gemma 4 in the AICore Developer Preview (Android Developers Blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — `GenerativeModel` class continuous from Oct 2024; rules out parallel-SDKs hypothesis.
- [GenAI Summarization API (developers.google.com / ML Kit, Android, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-summarization-android.md) — `com.google.mlkit:genai-summarization:1.0.0-beta1` artifact; declarative confirmation of namespace migration from `com.google.ai.edge.aicore:*` to `com.google.mlkit:genai-*`.
- [ML Kit Release Notes (developers.google.com)](../sources/2026-05-02-ml-kit-release-notes.md) — precise dates: 2025-05-14 four feature APIs launch; 2025-10-29 Prompt API migrates; full version history. Resolves the rename as a sequential 13-month migration.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — public launch announcement of the brand. **Reinforces the silent-rename pattern**: introduces the four feature APIs as new ML Kit APIs with no narrative connection to the AI Edge SDK or `com.google.ai.edge.aicore` artifact. Co-authored by Taj Darra (Oct 2024 launch author) — but no continuity is drawn.
