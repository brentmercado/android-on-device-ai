---
title: GenAI APIs (ML Kit)
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-android-developer-ai-landing.md, sources/2026-05-01-android-developer-gemini-nano.md, sources/2026-05-01-aicore-dev-preview.md, sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-30-ml-kit-genai-overview.md, sources/2026-04-30-ml-kit-genai-summarization-android.md, sources/2026-01-28-ml-kit-genai-prompt-android.md, sources/2026-05-02-ml-kit-release-notes.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2024-12-21-android-developer-ai-reference.md, sources/2026-05-02-googlesamples-mlkit-genai-android.md, sources/2025-05-io-google-gemini-nano-android-session.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md]
tags: [google, android, ml-kit, genai-apis, on-device, gemini-nano, gemma-4, lora]
---

# GenAI APIs (ML Kit)

The Android-developer-facing API for on-device generative AI. A family of **six task-oriented APIs** hosted inside [ML Kit](./ml-kit.md), all powered by [Gemini Nano](./gemini-nano.md) running inside [AICore](./aicore.md). The canonical Android-developer surface for on-device GenAI.

## Why this matters

The Android dev landing page does not surface AICore as a developer API; it surfaces GenAI APIs in ML Kit. AICore is the platform substrate that GenAI APIs sit on top of. (See [AICore](./aicore.md) for the substrate framing.)

```
App
  ↓ calls
ML Kit GenAI APIs        ← this page
  ↓
AICore                   ← Android system service, hosts the model
  ↓
Gemini Nano              ← the on-device model
```

## The six APIs

Per the [ML Kit GenAI hub](../sources/2026-04-30-ml-kit-genai-overview.md), the catalog is six APIs with explicit status labels — five **Beta** and one **Alpha**. None are GA.

| API | Status | Description (verbatim from hub) | Gradle artifact | Launch | Latest version | Per-API doc |
|---|---|---|---|---|---|---|
| **Prompt** | Beta | "Generate text content based on a custom text-only or multimodal prompt" → **own page: [Prompt API](./prompt-api.md)** | `com.google.mlkit:genai-prompt` | 2025-10-29 (alpha1) | 1.0.0-beta2 (2026-04-02) | `/ml-kit/genai/prompt/android` |
| **Summarization** | Beta | "Summarize articles or chat conversations as a bulleted list" → **own page: [Summarization API](./summarization-api.md)** | `com.google.mlkit:genai-summarization` | 2025-05-14 (beta1) | 1.0.0-beta1 | `/ml-kit/genai/summarization/android` |
| **Proofreading** | Beta | "Polish short content by refining grammar and fixing spelling errors" | `com.google.mlkit:genai-proofreading` | 2025-05-14 (beta1) | 1.0.0-beta1 | `/ml-kit/genai/proofreading/android` |
| **Rewriting** | Beta | "Rewrite short messages in different tones or styles" | `com.google.mlkit:genai-rewriting` | 2025-05-14 (beta1) | 1.0.0-beta1 | `/ml-kit/genai/rewriting/android` |
| **Image Description** | Beta | "Generate a short description of a given image" | `com.google.mlkit:genai-image-description` | 2025-05-14 (beta1) | 1.0.0-beta1 | `/ml-kit/genai/image-description/android` |
| **Speech Recognition** | Alpha | "Transcribe audio content to text" | `com.google.mlkit:genai-speech-recognition` | 2026-01-28 (alpha1) | 1.0.0-alpha1 | `/ml-kit/genai/speech-recognition/android` |

Artifact and launch dates from the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md).

### Per-API notes

#### Prompt
**Has its own page: [Prompt API](./prompt-api.md).** Modality: text or text + image input → text output (no audio — that's Speech Recognition). Has a [developer-preview channel](./aicore-developer-preview.md) for testing pre-release Nano builds — the only API with one. Entry-class pattern: `GenerativeModel.getClient(ModelConfig)` (per the [Apr 2026 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)). Deep-dive sub-pages: `/get-started`, `/prompt-design`, `/select-model` (not yet ingested).

#### Summarization
**Has its own page: [Summarization API](./summarization-api.md).** First per-API doc ingested in the wiki. Confirmed Gradle artifact `com.google.mlkit:genai-summarization:1.0.0-beta1`; entry-class pattern `Summarization.getClient()` returning a `Summarizer`; minimum API 26+; bootloader-locked devices only; languages EN / JA / KO; output formats `ONE_BULLET` / `TWO_BULLET` / `THREE_BULLET`; input cap 4,000 tokens.

#### Proofreading
Input limit: **<256 tokens** ([May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md)). Designed for "short content" — chat messages, short notes. No dedicated wiki page yet.

#### Rewriting
Input limit: **<256 tokens** ([May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md)). Designed for "short content" — same scale as Proofreading. **Output styles:** "**formally, casually, concisely, or even emojify**" per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — Taj Darra's verbatim launch-event description. **The "emojify" verb is sourced to the May 2025 launch event** (the wiki had previously sourced the "emoji" output style from the May 2026 sample README; the I/O 2025 transcript pushes the sourcing back ~12 months — emoji-style output was a launch capability, not a later addition). The Apr 2026 hub had described Rewriting only as "different tones or styles" without enumerating specific options. No dedicated wiki page yet.

#### Speech Recognition (two modes)
The [hub page](../sources/2026-04-30-ml-kit-genai-overview.md) defines two distinct execution modes:

- **Basic Mode:** "available on most Android devices with API level 31 and higher" (Android 12+). Implementation details (CPU? cloud?) not specified.
- **Advanced Mode:** "Supported by Pixel 10 devices, with more devices in development." This is the on-device-Nano-powered mode.

The other five APIs do not have a Basic / Advanced mode split per current sources.

> Per the [no-stubs rule](../../CLAUDE.md), each API will get its own page when its per-API ML Kit doc is ingested. Until then they live as sub-sections here. So far: [Prompt API](./prompt-api.md) and [Summarization API](./summarization-api.md) have their own pages.

### Prompt API vs feature-specific APIs

Per the [Prompt API hub](../sources/2026-01-28-ml-kit-genai-prompt-android.md), the family splits into two patterns:

| | Prompt API | Feature-specific APIs (Summarization, Proofreading, Rewriting, Image Description) |
|---|---|---|
| Integration effort | High (requires prompt engineering) | Low |
| Flexibility | More flexibility | Less (fixed fine-tuning, built-in prompt) |
| Constraints | Developer's choice | Yes — e.g., "Summarizations can only be in 1-3 bullet points" |
| Modality | text or text + image input → text | varies per API |
| Preview channel | Yes — [AICore Developer Preview](./aicore-developer-preview.md) | No |

**Recommendation (sourced):** "Use Prompt API when you need more customization and flexibility, and use the feature-specific APIs for standard tasks that don't require complex logic."

Speech Recognition fits neither pattern cleanly — it's task-specific (audio → text) but with a Basic / Advanced mode split that the others lack.

## Device support (Apr 2026 — canonical)

The [ML Kit GenAI hub](../sources/2026-04-30-ml-kit-genai-overview.md) is the canonical source for per-API device support, listed by manufacturer.

### Feature-Specific APIs (Summarization, Proofreading, Rewriting, Image Description)

13 manufacturers:

- **Google** — Pixel 9, Pixel 10 series.
- **Honor**
- **iQOO**
- **Motorola**
- **OnePlus**
- **OPPO**
- **POCO**
- **realme**
- **Samsung** — Galaxy S25, Galaxy S26, Galaxy Z Fold7.
- **vivo**
- **Xiaomi**

Specific device models within each non-Google brand are not all enumerated by the source.

### Prompt API (split by Nano version)

- **nano-v2 cohort** (older devices): Pixel 9, plus select OnePlus / OPPO / realme / Samsung / Xiaomi devices.
- **nano-v3 cohort** (newer devices): Pixel 10, Honor Magic 8 Pro, OnePlus 15, Samsung Galaxy S26, vivo X200 series.

The per-version split implies the Prompt API runtime checks the device's Nano version and adapts accordingly (or simply blocks unsupported devices) — see also [`getBaseModelName()`](#runtime-and-error-model) below.

### Speech Recognition

- **Basic Mode:** "most Android devices with API level 31 and higher" — first sourced minimum Android version in the wiki.
- **Advanced Mode:** Pixel 10 only; "more devices in development."

## Runtime and error model

The [hub page](../sources/2026-04-30-ml-kit-genai-overview.md) and the [Summarization API page](../sources/2026-04-30-ml-kit-genai-summarization-android.md) together enumerate the runtime constraints concretely.

### Runtime version detection

`getBaseModelName()` — returns "the version of Gemini Nano on a device." Lets an app branch on the runtime model version (e.g., to opt into capabilities only available on nano-v3+).

### Feature availability — `FeatureStatus` enum

Per the [Summarization API page](../sources/2026-04-30-ml-kit-genai-summarization-android.md), `FeatureStatus` has four values:

- `UNAVAILABLE` — not supported on this device.
- `DOWNLOADABLE` — feature can be downloaded; call `downloadFeature(callback)`.
- `DOWNLOADING` — download in progress.
- `AVAILABLE` — ready to call `runInference(...)`.

Apps check via `summarizer.checkFeatureStatus().await()` (Coroutine-based) before invoking the API. The pattern is presumably analogous on other APIs — `proofreader.checkFeatureStatus()` etc.

### Foreground-only execution

> "GenAI API inference is permitted only when the app is the top foreground application."

Background use returns `ErrorCode.BACKGROUND_USE_BLOCKED`. **No background-service exception.** This is a hard architectural constraint — apps cannot perform GenAI inference from a foreground service, an `AlarmManager` callback, a `WorkManager` job, etc. Real implication: features like background summarization of incoming messages, transcript processing of background recordings, or scheduled overnight rewrites are not supported via these APIs.

### Quotas and error codes

Quota-tier (from the [hub](../sources/2026-04-30-ml-kit-genai-overview.md)):

- `ErrorCode.BUSY` — short-period rate limit (too many requests in a short period). Recommendation: exponential backoff to retry.
- `ErrorCode.PER_APP_BATTERY_USE_QUOTA_EXCEEDED` — long-duration / daily battery quota exceeded.
- `ErrorCode.BACKGROUND_USE_BLOCKED` — see above.

Setup-tier (from the [Summarization API page](../sources/2026-04-30-ml-kit-genai-summarization-android.md), likely common across APIs):

- `CONNECTION_ERROR (601)` — AICore app not initialized. Recovery: "Updating AICore app then reinstalling your app should fix it." Implies the AICore app is independently updateable; relevant to the [AICore distribution-mechanism reconciliation](./aicore.md).
- `FEATURE_NOT_FOUND (606)` — the feature has not yet propagated to this device. "Device usually updates within a few minutes to a few hours." Implies progressive / staged rollout.
- `DOWNLOAD_ERROR` — retry after network stabilizes.

Exception type: `GenAiException`. Concrete numeric quotas are not published. Pixel-only developer bypass (for the BUSY rate limit) lives in the AICore Settings — see [AICore](./aicore.md).

## History — lineage from AI Edge SDK (resolved with precise dates)

The AI Edge SDK → ML Kit GenAI APIs rename was a **sequential migration**, not a single event. Per the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md):

| Date | Event |
|---|---|
| **2024-10-01** | AI Edge SDK launches at `com.google.ai.edge.aicore:aicore:0.0.1-exp01`. Single API: `generativeModel.generateContent(input)` (the precursor to today's Prompt API). |
| **2025-05-14** | **Four feature-specific APIs ship as `com.google.mlkit:genai-{image-description,proofreading,rewriting,summarization}:1.0.0-beta1`** per the [release notes](../sources/2026-05-02-ml-kit-release-notes.md). Artifact-release date. |
| **2025-05-20** | **Public launch announcement** via the [Android Developers Blog](../sources/2025-05-20-on-device-genai-apis-blog.md). Six-day gap between artifact ship and announcement. ML Kit GenAI APIs as a brand begins on this date. Authors: Caren Chang (DevRel), Chengji Yan (SWE), Taj Darra (PM). The Prompt API stays under the AI Edge SDK namespace. **Coordinated unveiling at Google I/O 2025** via the [technical session "Gemini Nano on Android: Building with on-device gen AI"](../sources/2025-05-io-google-gemini-nano-android-session.md) — Android track, Beginner level. Abstract names exactly the four feature APIs (summarize / proofread / rewrite / image descriptions); Prompt API and Speech Recognition correctly absent (hadn't migrated/launched yet). |
| **2025-08-22** | Aug 2025 update post highlights the four feature APIs. (Now clear why Prompt API wasn't in the highlight list — it hadn't migrated yet.) |
| **2025-10-29** | **Prompt API migrates** to `com.google.mlkit:genai-prompt:1.0.0-alpha1`. ~13 months after the AI Edge SDK launch. |
| **2026-01-28** | Speech Recognition launches as `com.google.mlkit:genai-speech-recognition:1.0.0-alpha1`. Prompt API graduates to `1.0.0-beta1` with explicit cache management. Prompt API hub doc page last updated this same date. |
| **2026-04-02** | Prompt API ships `1.0.0-beta2` with model-selection support (`ModelReleaseTrack` / `ModelPreference` enums in the [Apr 2026 Gemma 4](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) source). |

Key implications:

- **The rename's headline event was 2025-05-14** for the family-level brand introduction (four feature APIs launching simultaneously), but completion took until 2025-10-29 when the Prompt API also migrated.
- **The Aug 2025 four-API highlight list mystery resolves cleanly:** `genai-prompt` didn't exist yet on Aug 22, and `genai-speech-recognition` didn't exist until Jan 2026.
- **Whether `com.google.ai.edge.aicore:aicore` is still published is still not sourced.** Plausibly deprecated when `genai-prompt` migrated in Oct 2025, but no source addresses.
- **The Prompt API is the most actively evolving** of the GenAI APIs — three releases in five months (Oct 2025 alpha, Jan 2026 beta1 with cache management, Apr 2026 beta2 with model selection). The four feature APIs have not been version-bumped since 2025-05-14 launch.

Class-hierarchy observations from per-API sources:

- **Prompt API:** `GenerativeModel.getClient(ModelConfig)` returning a model client. `GenerativeModel` class name continuous with the Oct 2024 AI Edge SDK's `generativeModel.generateContent`. The [Dec 2024 AI Edge SDK reference page](../sources/2024-12-21-android-developer-ai-reference.md) documents the full launch-state class hierarchy (`GenerativeModel`, `Content` + `Content.Builder`, `GenerationConfig` + `Builder`, `GenerateContentResponse`, `Candidate`, `Part`, `TextPart`, `DownloadCallback`, `DownloadConfig`, plus seven exception classes); the Apr 2026 Gemma 4 source confirms `GenerativeModel`, `Content`, and `GenerationConfig` builders survive in the current `com.google.mlkit:genai-prompt`. The Prompt API's class hierarchy was inherited intact across the rename.
- **Summarization API:** `Summarization.getClient(SummarizerOptions)` returning a `Summarizer`. Per-task entry class. Single `GenAiException` with `ErrorCode` enum (vs the AI Edge SDK's seven exception classes — divergence between Prompt-API-style and per-task-API-style error models is plausible but not declaratively sourced).
- Other task-specific APIs presumably follow the same per-task entry-class pattern (`Proofreading.getClient()` → `Proofreader`, etc.). Not yet sourced for the others.

## Current API surface (Apr 2026)

The [Apr 2026 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) provides the wiki's first concrete current API code:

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

API surface elements:

- `GenerativeModel.getClient(config)` — entry point. Class-name continuity from Oct 2024.
- `generationConfig { ... }` — top-level Kotlin DSL builder.
- `ModelConfig { ... }` — nested builder for which model to invoke.
- `ModelReleaseTrack.PREVIEW` — enum for the preview vs stable channel split. Implies a `ModelReleaseTrack.STABLE` (or similar) sibling, not enumerated in the source.
- `ModelPreference.FULL` — second axis. Implies non-FULL alternative (lighter / faster), not enumerated.
- `previewModel.checkStatus()` returning `FeatureStatus.AVAILABLE` — availability/error model. Implies non-AVAILABLE values for unavailable/downloading states, not enumerated.
- `previewModel.generateContent(...)` — same method name as Oct 2024.

**Gradle artifact coordinates and package names are not given** in the Apr 2026 source. Still an open question.

## Architecture: per-API four components

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), Taj Darra enumerates **four components** that make up each ML Kit GenAI API:

1. **Base model** — Gemini Nano runs the inferences.
2. **Per-task LoRA block** — "low rank adaptation... developed... for each task... to further improve the quality of specific tasks." (Sourced earlier from May 2025 launch + Aug 2025 sources.)
3. **Evaluation metrics** — "before each API's release, we also run a set of evaluation metrics to standardize the quality of the output across different Android devices."
4. **Optimized prompts** — "each API is built on optimized prompts so that the model can return the best quality results." **First sourced "optimized prompts" as a per-API component** (per the I/O 2025 transcript). Implies Google does internal prompt engineering on top of the LoRA adapter — explains why the APIs return "quality results out of the box" with no developer prompt engineering required.

This refines the wiki's prior framing (which had base + LoRA only). Now: base + LoRA + evaluation harness + Google-internal prompt engineering.

## Per-API LoRA adapters (architecture detail)

The [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md) and [Aug 2025 source](../sources/2025-08-22-latest-gemini-nano-blog.md) together confirm that each GenAI API is backed by a **task-specific LoRA adapter deployed on top of the Gemini Nano base model**. Implication: Google-internal per-API task adaptation, not a developer-facing fine-tuning surface.

### Quality boost over base Nano (May 2025 benchmark)

Per the [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md), English-language out-of-box quality scores:

| Task | Base Nano | ML Kit GenAI API (with LoRA) | Δ |
|---|---|---|---|
| Summarization | 77.2 | 92.1 | +14.9 |
| Proofreading | 84.3 | 90.2 | +5.9 |
| Rewriting | 79.5 | 84.1 | +4.6 |
| Image Description | 86.9 | 92.3 | +5.4 |

> "Task-specific low-rank adapter models improve base Gemini Nano performance by 5–15 percentage points."

Caveat: the rubric/scale isn't explicitly defined in the source. Likely 0–100 quality grades; the methodology is described as multi-stakeholder ("LLM raters, statistical metrics, and human raters") but specific metrics aren't given.

### Safety-aware LoRA fine-tuning

> Safety mechanisms include "base model training, safety-aware LoRA fine-tuning, input/output classifiers, and safety evaluations across layers."

So safety is **layered**: baked into the base model, also baked into the per-API LoRA adapters during training, and additionally enforced at runtime via input and output classifiers.

## Sample code

Per the [official `googlesamples/mlkit` repo](../sources/2026-05-02-googlesamples-mlkit-genai-android.md) at `github.com/googlesamples/mlkit/tree/master/android/genai/`:

- **Architecture:** single monolithic `app/` Android module demonstrating all stable APIs together (not per-API submodules). Confirms the `com.google.mlkit:genai-*` Gradle artifacts coexist cleanly in one app's dependency tree.
- **API coverage in samples (5 of 6):** Image Description, Proofreading, Rewriting, Summarization, Prompt.
- **Speech Recognition is absent** from this samples repo. Possible reads: (a) sample not yet written (consistent with Speech Recognition being the only Alpha API while the others are Beta); (b) Speech Recognition has its own samples elsewhere.
- **Repo metrics at fetch (May 2026):** 4.2k⭐, 3.1k forks, Apache 2.0.
- **Per-API code mechanics** (Gradle declarations, `FeatureStatus` handling, AndroidManifest entries, consent flows) live one level deeper in `app/src/main/java/...` and have NOT been extracted yet.

## Legal surface

ML Kit GenAI APIs are governed by **separate Additional Terms of Service**: `developers.google.com/ml-kit/genai-terms`. Distinct from regular ML Kit ToS.

## Developer-responsibility stance

From the Gemini Nano dev page: "Developers are solely responsible for the safety of their API client and their app's user experience." Google ships safety filters within AICore (input and output safety-signal processing); the developer remains accountable for how the API is used and for the user-facing experience.

## Key facts

- **Six APIs:** Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition.
- **All powered by [Gemini Nano](./gemini-nano.md)** running inside [AICore](./aicore.md).
- **Labeled "New"** on the Android dev AI landing page (page fetched 2026-05-01).
- **First public shipped use cited:** Envision (May 2025) — summarization for low-vision users.
- **Per-API depth lives off-site** at `developers.google.com/ml-kit/genai/<api>/android`. The Android dev pages defer; the ML Kit per-API pages have integration mechanics.

## Open questions

- **Other APIs' Gradle artifacts** — Summarization is `com.google.mlkit:genai-summarization:1.0.0-beta1`. The other APIs presumably follow the same pattern (`com.google.mlkit:genai-prompt`, `:genai-proofreading`, `:genai-rewriting`, `:genai-image-description`, `:genai-speech-recognition`) but only Summarization is sourced.
- **`com.google.ai.edge.aicore:aicore` artifact status** — still published (deprecated)? Removed? Not addressed.
- **AndroidManifest declarations** — none specified on hub or Summarization page.
- **User-consent flows** — none specified.
- **Concrete numeric quotas** — error codes are documented but rate / battery thresholds are not.
- **Speech Recognition Basic mode implementation** — works on most Android devices with API 31+ without AICore. CPU? Cloud-fallback? Different model entirely? Not addressed.
- **Per-API API-level minimums** — Summarization is API 26+; Speech Recognition Basic is API 31+; others not yet sourced. Per-API differences exist.
- **Per-API language coverage** — Summarization is EN/JA/KO only. Other APIs not yet sourced.
- **Per-OEM device specifics** — manufacturer brand list is given for feature APIs; specific device models are sparse outside the Pixel and Samsung Galaxy lines.
- **GA timeline** — five Beta + one Alpha. No GA timeline.
- **Preview-channel coverage of other APIs** — the [AICore Developer Preview](./aicore-developer-preview.md) only enrolls the Prompt API. Are the other five APIs on a different preview cadence?
- **AICore on non-Pixel devices** — non-Google OEM availability raises the question of how Samsung/OnePlus/Xiaomi/etc. ship AICore. See the [AICore page](./aicore.md) — Apr 2026 Summarization page's "update AICore app" recovery advice points toward Mainline-style updatable distribution.

## See also
- [ML Kit](./ml-kit.md) — parent product.
- [Gemini Nano](./gemini-nano.md) — the underlying model.
- [AICore](./aicore.md) — service hosting Nano.
- [AICore Developer Preview](./aicore-developer-preview.md) — opt-in preview channel for the Prompt API.
- [AI Edge SDK](./ai-edge-sdk.md) — historical predecessor SDK; rename to ML Kit GenAI APIs is now resolved at the artifact level.
- [Prompt API](./prompt-api.md) — general-purpose, customizable on-device GenAI API.
- [Summarization API](./summarization-api.md) — first per-API page, with full Gradle artifact and code mechanics.
- [Gemma](./gemma.md) — open-weights model family upstream of Nano; Gemma 4 → Gemini Nano 4 → these GenAI APIs (function calling + structured JSON + system instructions are Gemma 4 base capabilities).

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md)
- [ML Kit GenAI — AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md) — Prompt API preview channel, runtime quota, first-inference latency.
- [Gemini Nano experimental access available on Android (blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — Oct 2024 launch as AI Edge SDK; the historical lineage of this page.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — partial resolution of the AI Edge SDK lineage; per-API LoRA adapter architecture detail.
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — first concrete current API code; class-name continuity rules out hypothesis (B).
- [Overview of the ML Kit GenAI APIs (developers.google.com hub, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-overview.md) — canonical source for status labels (5 Beta + 1 Alpha), 13-OEM device support, runtime constraints (foreground-only, error codes), Speech Recognition modes, `getBaseModelName()`.
- [GenAI Summarization API (developers.google.com / ML Kit, Android, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-summarization-android.md) — first per-API doc; declarative confirmation of the `com.google.mlkit:*` Gradle namespace; full `FeatureStatus` enum; per-API code mechanics.
- [GenAI Prompt API overview (developers.google.com / ML Kit, Android, 2026-01-28)](../sources/2026-01-28-ml-kit-genai-prompt-android.md) — Prompt API hub; modality boundary, use cases, comparison framework with feature-specific APIs.
- [ML Kit Release Notes (developers.google.com)](../sources/2026-05-02-ml-kit-release-notes.md) — full version history: precise rename dates, all six API Gradle artifacts, Prompt API alpha→beta→beta2 progression, Speech Recognition launch.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — public launch announcement; per-API quality scores (LoRA boost over base Nano); chip-vendor confirmation (MediaTek/Qualcomm/Google) at launch; per-API input limits (Proofreading/Rewriting <256 tokens); safety-aware LoRA fine-tuning.
- [Android developer AI Reference page (Dec 2024 reference, fetched May 2026)](../sources/2024-12-21-android-developer-ai-reference.md) — AI Edge SDK class hierarchy at launch endpoint; reference still live well past the rebrand; weak evidence the legacy artifact remains documented.
- [googlesamples/mlkit `android/genai/` directory (fetched 2026-05-02)](../sources/2026-05-02-googlesamples-mlkit-genai-android.md) — official sample app repo; 5-of-6 API coverage (Speech Recognition absent); single-app monolithic architecture; Rewriting "emoji" output style first sourced.
- [Google I/O 2025 session — "Gemini Nano on Android: Building with on-device gen AI" (May 2025)](../sources/2025-05-io-google-gemini-nano-android-session.md) — coordinated public unveiling event for the four feature-specific APIs; Android track, Beginner level; track/level shift vs I/O 2024 reflects API maturation arc.
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — high-yield: speakers confirmed (Caren Chang / Taj Darra / Sa-ryong Kang); Rewriting "emojify" pushed back ~12 months to May 2025; per-API four-components framework with "optimized prompts" first sourced; "10 lines of code" code-volume metric for Summarization; ~3,000 English words per 4,000 tokens equivalent; Sa-ryong's roadmap (German + Spanish, audio input forward-looking, Prompt API "later this year"); Prompt API I/O 2025 announcement event (5-month preview-to-ship arc).
