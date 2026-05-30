---
title: Summarization API (ML Kit GenAI)
type: entity
created: 2026-05-02
updated: 2026-05-02
sources: [sources/2026-04-30-ml-kit-genai-summarization-android.md, sources/2026-05-02-ml-kit-release-notes.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2026-05-02-googlesamples-mlkit-genai-android.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md]
tags: [google, android, ml-kit, genai-apis, summarization, beta, lora, gemini-nano, gemma-4]
---

# Summarization API (ML Kit GenAI)

The on-device summarization API in the [ML Kit GenAI APIs](./genai-apis.md) family. Powered by [Gemini Nano](./gemini-nano.md) plus a per-API LoRA adapter, runs through [AICore](./aicore.md). **Beta** as of Apr 2026.

## Status

**Beta.** "This API is offered in beta, and is not subject to any SLA or deprecation policy."

## Launch and version history

Per the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md) and the [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md):

- **2025-05-14:** **artifact ships** as `com.google.mlkit:genai-summarization:1.0.0-beta1`. Part of the simultaneous launch of four feature-specific APIs (Image Description, Proofreading, Rewriting, Summarization).
- **2025-05-20:** **public launch announcement** via the Android Developers Blog. Six-day gap between artifact ship and announcement.
- **No subsequent version bumps** as of fetch (2026-05-02). The four feature-specific APIs have been stable in `1.0.0-beta1` for ~12 months.

## Quality benchmark (May 2025 launch)

Per the [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md), Summarization with the per-API LoRA adapter scored:

| Score | Base Gemini Nano | Summarization API (with LoRA) |
|---|---|---|
| English out-of-box quality | 77.2 | 92.1 (+14.9 pp) |

The largest LoRA quality boost across the four launch APIs. Caveat: the rubric/scale isn't explicitly defined; methodology is multi-stakeholder ("LLM raters, statistical metrics, and human raters").

## Gradle dependency

```gradle
implementation("com.google.mlkit:genai-summarization:1.0.0-beta1")
```

- **Artifact:** `com.google.mlkit:genai-summarization`
- **Version:** `1.0.0-beta1`

This is the first **current** Gradle coordinate sourced in the wiki for the ML Kit GenAI APIs. The namespace `com.google.mlkit:*` is **distinct from** the [Oct 2024 launch](./ai-edge-sdk.md) artifact `com.google.ai.edge.aicore:aicore:0.0.1-exp01`. Used as the declarative evidence that the AI Edge SDK ↔ ML Kit GenAI APIs lineage was a real artifact-level rename — see [AI Edge SDK](./ai-edge-sdk.md).

## Device & platform requirements

- **Min Android API level: 26** (Android 8.0 Oreo).
- **Bootloader must be locked** — "Not supported on devices with unlocked bootloader." Runtime-enforced.
- **Devices** — see [GenAI APIs → Device support](./genai-apis.md#device-support-apr-2026--canonical) for the full per-API breakdown. Summarization is in the "Feature-Specific APIs" group (13 OEMs).
- **Underlying:** the [AICore](./aicore.md) Android service.

## API surface

### Entry point

```kotlin
val summarizer = Summarization.getClient(summarizerOptions)
```

`Summarization.getClient(SummarizerOptions)` is the static factory; returns a `Summarizer`.

### Configuration (`SummarizerOptions`)

Fluent builder:

```kotlin
val summarizerOptions = SummarizerOptions.builder(context)
    .setInputType(InputType.ARTICLE)
    .setOutputType(OutputType.ONE_BULLET)
    .setLanguage(Language.ENGLISH)
    .build()
```

- `setInputType(InputType)` — `ARTICLE` is the only documented type so far.
- `setOutputType(OutputType)` — `ONE_BULLET`, `TWO_BULLET`, `THREE_BULLET`.
- `setLanguage(Language)` — `ENGLISH`, `JAPANESE`, `KOREAN` only.
- `setLongInputAutoTruncationEnabled(boolean)` — toggles auto-truncation for long inputs.

### Feature-status check + on-demand download

```kotlin
val featureStatus = summarizer.checkFeatureStatus().await()
if (featureStatus == FeatureStatus.DOWNLOADABLE) {
    summarizer.downloadFeature(object : DownloadCallback {
        override fun onDownloadCompleted() { /* ... */ }
        // ... other callbacks
    })
} else if (featureStatus == FeatureStatus.AVAILABLE) {
    /* run inference */
}
```

`FeatureStatus` enum: `UNAVAILABLE`, `DOWNLOADABLE`, `DOWNLOADING`, `AVAILABLE`.

`downloadFeature(DownloadCallback)` triggers download of the model + per-API LoRA adapter. Per the source: "If Gemini Nano is already downloaded on the device, the feature-specific LoRA adapter model will be downloaded quickly."

### Inference

**Streaming (callback receives incremental text):**

```kotlin
val summarizationRequest = SummarizationRequest.builder(text).build()
summarizer.runInference(summarizationRequest) { newText ->
    // Show new text in UI
}
```

**Non-streaming (blocking future):**

```kotlin
val result = summarizer.runInference(summarizationRequest).get()
val summary = result.summary
```

### Resource cleanup

```kotlin
summarizer.close()
```

Manual cleanup is required.

### Async patterns

- **Coroutine-based:** `await()` on the return value of `checkFeatureStatus()` etc.
- **Callback-based:** `DownloadCallback` for download progress.

### Exception type

`GenAiException` — thrown on download failure and (presumably) other runtime errors.

## Limits

| Constraint | Value |
|---|---|
| Input length | < 4,000 tokens (~3,000 English words) |
| Auto-truncation | Optional via `setLongInputAutoTruncationEnabled()` |
| ARTICLE input | > 400 characters; ≥ 300 words recommended for best accuracy |
| Output formats | `ONE_BULLET`, `TWO_BULLET`, `THREE_BULLET` |
| Languages | English, Japanese, Korean only |
| Conversation format | `<name>: <message>` per line |

The base [Gemini Nano](./gemini-nano.md) model claims 140+ language support (per the Apr 2026 Gemma 4 source); the Summarization API exposes only three. Per-API rollout is narrower than base-model capability.

## Error codes

- **`CONNECTION_ERROR (601)`** — AICore app not initialized. Recovery: "Updating AICore app then reinstalling your app should fix it." This recovery advice itself is evidence that the AICore app is independently updateable — see [AICore](./aicore.md) for the distribution-mechanism discussion.
- **`FEATURE_NOT_FOUND (606)`** — device usually updates within "a few minutes to a few hours." Implies progressive / staged rollout.
- **`DOWNLOAD_ERROR`** — retry after network stabilizes.
- All catchable via `checkFeatureStatus()` / `checkStatus()`.

## Privacy framing

- "Summarization benefits from on-device generative AI because it addresses concerns about data privacy and cost efficiency."
- "Apps that summarize personal chats, emails, notes, and reminders often handle sensitive information, making on-device processing important for user privacy."

## Open questions

- **Streaming chunking semantics** — `runInference(request) { newText -> ... }` receives "new text" — token by token? Word? Bullet by bullet? Not specified.
- **Other input types** — `InputType.ARTICLE` is shown; the enum implies others (e.g., `CONVERSATION`) but the source only enumerates `ARTICLE`. Conversation format is described but not tied to a specific InputType value.
- **Output non-determinism** — same input on different devices ("variations in hardware") may give different outputs per the LoRA-mitigation note. How much variance? Not quantified.
- **Concurrency** — can a single app hold multiple `Summarizer` instances? Multiple in-flight `runInference` calls? Not specified.
- **Privacy guarantees relative to AICore** — page says on-device but doesn't repeat AICore's request-isolation guarantees. Inheritance from AICore is implied.

## Sample code

Official Google sample at `github.com/googlesamples/mlkit/tree/master/android/genai/` — bundled with the four other stable GenAI APIs (Image Description, Proofreading, Rewriting, Prompt) in a single monolithic Android `app/` module. Per the [May 2026 sample repo fetch](../sources/2026-05-02-googlesamples-mlkit-genai-android.md). Per-API source-file paths (e.g., a hypothetical `SummarizationActivity.kt`) not yet extracted — would require follow-up fetches into `app/src/main/java/...`.

## Code-volume metric

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), Taj Darra: "If we put it all together, not including the code to download the feature, it took just **10 lines of code** to implement the summarization feature with Nano." First sourced concrete code-volume metric for any of the GenAI APIs.

## Production case study — Envision (May 2025)

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), Sa-ryong Kang: Envision is a visually-impaired-assistance app ("speaks out the visual world to help visually impaired people lead more independent lives"). Common workflow: take picture of document, have it read aloud. Envision integrated the GenAI summarization API to summarize captured documents, allowing users to "quickly grasp the main points of the document and determine if more detailed reading is desired."

> "During the API integration process, Envision engineers found that the gen AI summarization API was easy to use, and they were able to build out this new gen AI powered feature in **just a couple of hours**."

**First sourced developer-effort metric** for any GenAI API integration.

## Token cap clarification (sourced English-word equivalent)

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), Taj clarifies the wiki's existing 4,000-token input cap: "**less than 4,000 tokens long, or about 3,000 English words**." First sourced English-word equivalent for the token cap (rough conversion ratio: 4 tokens ≈ 3 English words).

## See also
- [GenAI APIs](./genai-apis.md) — parent catalog.
- [Prompt API](./prompt-api.md) — the general-purpose alternative; use for cases that don't fit the `ONE_BULLET` / `TWO_BULLET` / `THREE_BULLET` constraint or need finer control.
- [Gemini Nano](./gemini-nano.md) — the underlying base model.
- [Gemma](./gemma.md) — open-weights upstream of Nano (Gemma N → Gemini Nano N pipeline); Gemma 4 is the foundation for Nano 4.
- [AICore](./aicore.md) — the system service hosting Nano.
- [AI Edge SDK](./ai-edge-sdk.md) — historical predecessor; this page's `com.google.mlkit:*` artifact establishes the rename at the Gradle level.

## Sources
- [GenAI Summarization API (developers.google.com / ML Kit, Android)](../sources/2026-04-30-ml-kit-genai-summarization-android.md) — primary; full API surface and limits.
- [ML Kit Release Notes (developers.google.com)](../sources/2026-05-02-ml-kit-release-notes.md) — confirms launch date 2025-05-14 alongside three sibling APIs; no subsequent version bumps.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — public launch announcement; +14.9 pp LoRA quality boost over base Nano (largest of the four launch APIs).
- [googlesamples/mlkit `android/genai/` directory (fetched 2026-05-02)](../sources/2026-05-02-googlesamples-mlkit-genai-android.md) — official sample app location; bundled monolithic architecture.
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — "10 lines of code" implementation metric; Envision "couple of hours" integration time; ~3,000 English words per 4,000 tokens equivalent.
