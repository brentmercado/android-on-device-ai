---
title: AICore Developer Preview
type: entity
created: 2026-05-01
updated: 2026-05-03
sources: [sources/2026-05-01-aicore-dev-preview.md, sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-11-android-authority-nano-4-benchmarks.md, sources/2026-04-02-google-blog-gemma-4.md, sources/2026-04-02-android-developers-gemma-4-agentic.md]
tags: [google, android, aicore, gemini-nano, gemini-nano-4, gemma, gemma-4, prompt-api, developer-preview, beta]
---

# AICore Developer Preview

A Google preview program that lets Android developers opt into **pre-release Gemini Nano builds** via Play Store and test them through the [Prompt API](./genai-apis.md). Documented at [`developers.google.com/ml-kit/genai/aicore-dev-preview`](../sources/2026-05-01-aicore-dev-preview.md).

> **Not the same as the Oct 2024 broad-developer experimental-access launch.** The [Oct 2024 launch](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) opened Nano to all Android developers via [AI Edge SDK](./ai-edge-sdk.md) with no enrollment beyond adding a Gradle dep — that flow was for general developer access to the (then-new) stable Nano. The AICore Developer Preview program described on this page is for testing **pre-release Nano builds** specifically, and requires Google Group + Play Store opt-in. The two coexist: broad access (no enrollment) for the stable channel, opt-in for the preview channel.

## What it is

A **preview program** — not an SDK channel, not a build flavor. The mechanism is: opt into the Play Store testing track for the AICore app, then download and use a "preview" Gemini Nano build through the AICore in-app model picker. The point is to give developers a way to evaluate unreleased Nano models against the Prompt API and report feedback before those models reach the stable channel.

## Enrollment flow

1. Verify the device supports the [Prompt API](./genai-apis.md) — see Google's per-API device list at `/ml-kit/genai#prompt-device` (not yet ingested as a wiki source).
2. Join the **`aicore-experimental` Google Group** (`groups.google.com/g/aicore-experimental`) using the testing account.
3. Opt into the Play Store testing program for **`com.google.android.aicore`** at `play.google.com/apps/testing/com.google.android.aicore`.
4. Wait up to **one hour** for the listing to update.
5. Install or update the **"Android AICore (Beta)"** app from the Play Store.
6. Launch the app and accept terms.
7. Open the in-app **model picker**, select the preview Gemini Nano variant, and download it (Wi-Fi required; "a few minutes").
8. Issue prompts; receive streamed responses. Each response carries a `total inference time in milliseconds` field.
9. Optionally toggle **"Bypass quota limits"** in AICore Settings (Pixel devices only) to skip production rate limits during testing.

## Scope and status

- **API coverage:** Prompt API only at this preview stage. The other five GenAI APIs (Summarization, Proofreading, Rewriting, Image Description, Speech Recognition) are not enrolled in this preview channel as of the page-reported last-updated date of **2026-04-30**.
- **Model status:** "pre-production models might be slower and less accurate. Using these models might impact system stability, storage usage, and device performance."
- **No timeline, sunset, or GA date** is stated.

## Notable preview launches

### 2026-04-02 — Gemma 4 in the AICore Developer Preview

**Three coordinated same-day Apr 2 2026 launches** across two Google blogs by three teams:
- **Android Developers Blog #1** ([source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)) — Android-team, AICore-specific scope, code samples for Prompt API
- **Google Blog (DeepMind)** ([source](../sources/2026-04-02-google-blog-gemma-4.md)) — DeepMind-team, full Gemma 4 lineup (4 variants), Apache 2.0 license, hardware breadth, customer use cases
- **Android Developers Blog #2** ([source](../sources/2026-04-02-android-developers-gemma-4-agentic.md)) — Matthew McCullough (VP Product Management, Android Development), "local agentic intelligence" positioning framing; first sourced 140M+ Nano installed base; Nano 4 GA destination "new flagship Android devices later this year"

**Two distinct Android Developers Blog posts on the same day** suggests Android team partitioned messaging by audience: post #1 (technical onboarding via AICore Dev Preview + Prompt API code) + post #2 (positioning via "local agentic intelligence" framing).

The [Apr 2026 Android Developers Blog announcement](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) launched **Gemma 4 open models** in the preview as the foundation for the production **Gemini Nano 4** that ships "later this year" (2026). Forward-compatibility claim: code written against the Gemma 4 preview "will automatically work on Gemini Nano 4-enabled devices."

**Per the [Apr 2 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md):** Gemma 4's function-calling + structured JSON + native system instructions are **BASE CAPABILITIES** of the open Gemma 4 weights, not Nano 4 "upcoming features" — refines the [Apr 11 Android Authority](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) framing. Likely interpretation: the AICore Dev Preview rollout schedule progressively exposes these features in the Android-developer API surface, but the model capabilities themselves are already in the Gemma 4 base.

**Android Studio Agent Mode** also supports Gemma 4 (per Apr 2 Google Blog) — first wiki sourcing of an "agentic" developer-tooling pattern in Android Studio beyond the existing [Gemini in Android Studio](./gemini-in-android-studio.md) AI coding companion.

- **Variants:** E4B (higher reasoning) and E2B (3× faster than E4B). **Per [Android Authority Apr 11 2026](../sources/2026-04-11-android-authority-nano-4-benchmarks.md): E2B = ~2B parameters / 4.2 GB; E4B = ~4B parameters / 5.9 GB.** Resolves Apr 2 source's "B" suffix open question — confirms billion parameters.
- **Capabilities:** reasoning, math, time understanding, image understanding (OCR, charts, handwriting); multimodal (text, image, audio); 140+ languages.
- **Performance:** "up to 4× faster than previous versions" (Apr 2). **Refined Apr 11:** "up to 60% less battery" applies specifically **when running on the TPU** (not generic across CPU / GPU paths).
- **Hardware:** runs on accelerators from "Google, MediaTek, and Qualcomm Technologies" — Apr 11 article explicitly notes **no Samsung Exynos** in the supported vendor list. On non-AICore devices, models "will initially run on a CPU implementation… not representative of final production performance" — see [AI Edge Gallery](./ai-edge-gallery.md) for the fallback path.

### 2026-04-11 — Gemini Nano 4 benchmarkable in preview (per Android Authority)

Per [Android Authority's Apr 11 2026 benchmarks](../sources/2026-04-11-android-authority-nano-4-benchmarks.md), Gemini Nano 4 was real and benchmarkable in the AICore Developer Preview on Pixel 10 Pro XL **9 days after** the Apr 2 Gemma 4 announcement. Tightens the Apr 2 → Apr 11 launch arc significantly.

**Two-tier Nano 4 strategy first sourced:**

| Variant | Optimization | Throughput (Pixel 10 Pro XL Tensor G5 TPU) |
|---|---|---|
| **Nano 4 Fast** (likely = Gemma 4 E2B) | Throughput | 19.14 tok/s avg (~2× Nano 3) |
| **Nano 4 Full** (likely = Gemma 4 E4B) | Accuracy | 5.3 tok/s avg (lower than Nano 3 = 9.6 tok/s, but higher accuracy on logic/math) |

**Notable architectural shift:** Prior Nano generations followed single-line scaling (Nano 1 → 2 → 3); Nano 4 splits into a speed-vs-quality two-tier strategy. Article doesn't explicitly map Fast↔E2B / Full↔E4B but the natural reading aligns optimization profiles.

**Upcoming preview features:** tool calling, structured outputs, system prompts, **thinking mode** (chain-of-thought reasoning) — first wiki sourcing of "thinking mode" for Nano.

**Verbosity caveat:** Nano 4 Fast produces 50%+ more text for the same queries — wall-clock time-to-completion can be slower than Nano 3 despite 2× throughput. Throughput-as-metric is incomplete for user UX.
- **API surface (first concrete current code in the wiki):**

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

API surface elements introduced by this source: `GenerativeModel.getClient(config)`, `ModelConfig` builder, `ModelReleaseTrack.PREVIEW` (enum), `ModelPreference.FULL` (enum), `previewModel.checkStatus()` returning `FeatureStatus.AVAILABLE`, and `previewModel.generateContent(...)`. **Class-name continuity:** the `GenerativeModel` class and `generateContent` method match the [Oct 2024 launch SDK](./ai-edge-sdk.md)'s `generativeModel.generateContent(input)` — strong evidence the lineage was rename + code-level continuity rather than parallel SDKs.

## Operational details

- **First-inference latency: about a minute** (model initialization). Subsequent inferences faster.
- **Models are "relatively large"** and require Wi-Fi for download.
- **Production quota limits are runtime-real:** rapid concurrent requests get a "BUSY" error. Pixel-only developer bypass via Settings.
- **Privacy guarantee restated:** "AICore does not store any data after a request is processed... each prompt will be treated independently from previous interactions."

## What this changes about the wiki's understanding

This source's existence is itself the news: AICore is **publicly developer-testable through Play Store opt-in**, not a Google-internal-only system. Combined with the Play Store distribution mechanism for the Beta app, this introduces a [contradiction with the prior wiki claim](./aicore.md) that AICore is modifiable "only via a full Android OTA." See the AICore page for the reconciliation discussion.

## Open questions

- ~~**Specific Nano version numbers**~~ — **partially resolved.** Per [Android Authority Apr 11 2026](../sources/2026-04-11-android-authority-nano-4-benchmarks.md), the preview channel as of Apr 11 2026 = Gemini Nano 4 (Fast + Full variants). Stable channel mapping (presumably Nano 3 / nano-v3) still inferred, not directly sourced.
- **Concrete quota limits in production** — only the existence of the BUSY error and the bypass toggle are documented.
- **Other GenAI APIs preview status** — only Prompt API is covered. Are other APIs on a different schedule? Different program?
- **Production AICore distribution** — when not enrolled, is the production AICore an OS image component, a Mainline module, or a non-Beta version of the same Play Store package? Not clarified.
- **Developer feedback channel beyond the Google Group** — is there a structured bug-report path, or is the Google Group the only intake?

## See also
- [AICore](./aicore.md) — the underlying service; carries the unresolved distribution-mechanism contradiction.
- [Gemini Nano](./gemini-nano.md) — the on-device model whose preview builds are being tested.
- [Gemma](./gemma.md) — open-weights upstream of Nano; Gemma 4 (E2B/E4B) ships in this preview channel as the foundation for Gemini Nano 4 (Fast/Full).
- [GenAI APIs](./genai-apis.md) — the API family; only Prompt API is currently in this preview.
- [AI Edge SDK](./ai-edge-sdk.md) — the broad-developer SDK at the Oct 2024 launch (no enrollment); a separate program from this preview.

## Sources
- [ML Kit GenAI — AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md)
- [Gemini Nano experimental access available on Android (blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — clarifies that the Oct 2024 broad-developer launch had no enrollment, distinct from this preview program.
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — Gemma 4 launch in this preview; first concrete current API code; forward-compatibility claim for Gemini Nano 4.
- [Android Authority — Gemini Nano 4 benchmarks (April 11, 2026)](../sources/2026-04-11-android-authority-nano-4-benchmarks.md) — wiki's first tech-press source; Nano 4 in dev preview 9 days after Apr 2 announcement; Nano 4 Fast / Full variant naming; Gemma 4 parameter counts + memory; concrete throughput; Tensor G5 TPU; thinking mode upcoming.
- [Google Blog — "Gemma 4" announcement (April 2, 2026)](../sources/2026-04-02-google-blog-gemma-4.md) — Google DeepMind broader Gemma 4 launch (paired same-day with Android Developers Blog); confirms function calling / structured JSON / system instructions as Gemma 4 base capabilities (refines Apr 11 "upcoming" framing); Android Studio Agent Mode first sourced.
- [Android Developers Blog — "Gemma 4: A new standard for local agentic intelligence" (April 2, 2026)](../sources/2026-04-02-android-developers-gemma-4-agentic.md) — Matthew McCullough (VP Product Management, Android Development); third coordinated Apr 2 launch (second post on Android Developers Blog same day); "local agentic intelligence" positioning; first sourced 140M+ Nano installed base; Nano 4 GA destination "new flagship Android devices later this year."
