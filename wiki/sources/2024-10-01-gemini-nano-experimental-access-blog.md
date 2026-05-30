---
title: "Gemini Nano experimental access available on Android (Android Developers Blog)"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://android-developers.googleblog.com/2024/10/gemini-nano-experimental-access-available-on-android.html
fetched: 2026-05-01
publisher: Google (Android Developers Blog)
publication_date: 2024-10-01
author: Taj Darra (Product Manager)
raw: ../../raw/2024-10-01-gemini-nano-experimental-access-blog.md
tags: [google, android, gemini-nano, ai-edge-sdk, aicore, pixel-9, launch-announcement, blog-post, historical]
---

# Gemini Nano experimental access available on Android (Android Developers Blog)

The October 2024 launch announcement opening Gemini Nano to all Android developers via the **AI Edge SDK** through AICore. Historically the **first source in the wiki that gives concrete numbers, code samples, devices, and named individuals**. As a 2024 launch post read in 2026, also the first source that lets the wiki distinguish **historical state** from **current state** — and surfaces a probable rename/repositioning of the developer-facing SDK between Oct 2024 and the current docs.

## Citation

- **URL:** https://android-developers.googleblog.com/2024/10/gemini-nano-experimental-access-available-on-android.html
- **Publication date:** 2024-10-01
- **Author:** Taj Darra (Product Manager)
- **Fetched:** 2026-05-01
- **Snapshot:** [raw/2024-10-01-gemini-nano-experimental-access-blog.md](../../raw/2024-10-01-gemini-nano-experimental-access-blog.md)

## TL;DR

On 2024-10-01 Google opened Nano to all Android developers via an **AI Edge SDK** (`com.google.ai.edge.aicore:aicore:0.0.1-exp01`) through AICore — text-to-text only, **Pixel 9 series only**, no enrollment process beyond adding the Gradle dep, and labeled as "for development purposes, not for production usage at this time." The post confirms **Nano 2** as the launch model with public benchmark numbers vs. Nano 1 (e.g., MMLU 56% vs 46%; paraphrasing 90% vs 44%; "nearly twice the size"). Multimodal Nano was already running in Google's own apps (Recorder, TalkBack) but withheld from developers at this stage. The AI Edge SDK name and docs URL (`developer.android.com/ai/gemini-nano/experimental`) differ from today's "ML Kit GenAI APIs" framing — naming evolution is unresolved by sources.

## Key claims

1. **Launch device list: Pixel 9 series only** at experimental-access launch (Oct 2024). Not Pixel 8 Pro for developers — that device had Nano for Google-internal system features (Recorder, TalkBack) but not for the developer SDK.
2. **Launch model: Nano 2.** Public benchmark improvements vs Nano 1:
   - MMLU 5-shot: 46% → 56%
   - MATH 4-shot: 14% → 23%
   - Paraphrasing: 44% → 90%
   - Smart Reply: 44% → 82%
   - "Nearly twice the size" of Nano 1.
   - Source paper: arxiv `2312.11805` (not yet ingested).
3. **The developer SDK at launch was named "AI Edge SDK"**, not "ML Kit GenAI APIs":
   - Gradle: `implementation("com.google.ai.edge.aicore:aicore:0.0.1-exp01")`
   - Package: `com.google.ai.edge.aicore`
   - Docs: `developer.android.com/ai/gemini-nano/experimental` (a `/experimental` URL distinct from today's `/ai/gemini-nano`)
4. **Code surface (Kotlin):** `generativeModel.generateContent(input)` returning a response with `.text` accessor. Coroutine-based (`scope.launch { }`). A `content { text(...); text(...) }` builder is also shown for multi-string input.
5. **Inference parameters:** temperature, top K, candidate count, max output tokens.
6. **Modality at launch:** text-to-text only for developers. Multimodal capability existed in Google apps (Recorder, TalkBack) but was sequenced for later developer release.
7. **No enrollment** at launch. Just add the Gradle dep. (Distinct from the current AICore Developer Preview, which requires Google Group + Play Store opt-in for **pre-release** Nano builds.)
8. **Lifecycle:** "Experimental access is for development purposes, and is not for production usage at this time."
9. **Cost framing:** "no additional monetary cost for each inference."
10. **AICore distribution:** the post is neutral on whether AICore ships via OTA or Play Store — does not help resolve the contradiction recorded on the [AICore page](../entities/aicore.md).

## Notable details

- **Sample app:** `github.com/android/ai-samples` — first GitHub repo named in any wiki source.
- **Video walkthrough:** `youtu.be/EpKghZYqVW4`.
- **No comparisons to ML Kit, NNAPI, MediaPipe, LiteRT, Firebase AI, or cloud Gemini.** The post stays in the on-device GenAI lane.
- **Author byline:** Taj Darra, Product Manager — the first named individual in any wiki source.

## Contradictions / agreements with other sources

### Naming evolution: AI Edge SDK → ML Kit GenAI APIs (apparent rename, unresolved)

Compared to the current sources, the developer-facing SDK is named, packaged, and documented differently:

| Aspect | Oct 2024 (this post) | Current (May 2026 sources) |
|---|---|---|
| SDK name | "AI Edge SDK" | "GenAI APIs" (in ML Kit) |
| Package | `com.google.ai.edge.aicore` | (not stated; presumably under `com.google.mlkit.*`) |
| Gradle artifact | `com.google.ai.edge.aicore:aicore:0.0.1-exp01` | (not stated in ingested sources) |
| Docs URL | `developer.android.com/ai/gemini-nano/experimental` | `developers.google.com/ml-kit/genai/...` and `developer.android.com/ai/gemini-nano` |
| Top-level method | `generativeModel.generateContent()` | (not stated in ingested sources) |

Three plausible reconciliations:

- **(A) Rename + reposition.** AI Edge SDK was the experimental name; once it stabilized, the developer surface was moved into ML Kit and renamed "GenAI APIs." The Gradle artifact may or may not have been preserved.
- **(B) Two distinct surfaces coexist.** AI Edge SDK is the lower-level / experimental track; ML Kit GenAI APIs is the higher-level / production track. Both call into AICore.
- **(C) Both names refer to the same SDK** with different framings on different doc surfaces (the name "GenAI APIs" being how ML Kit exposes the AI Edge SDK).

No source we have explicitly equates them. **(A) is the most natural reading** given the lifecycle progression from "experimental, not for production" (Oct 2024) to no-such-disclaimer in current docs, but (B) is plausible and consistent with Google's pattern of layered SDKs. Recorded as an open question on both [AI Edge SDK](../entities/ai-edge-sdk.md) and [GenAI APIs](../entities/genai-apis.md).

### Pixel 9 — first sourced device

Prior wiki state: no source pinned a specific device. Public rumor was Pixel 8 Pro. **This source confirms Pixel 9 series at the developer-experimental launch** (Oct 2024); doesn't address whether Pixel 8 Pro was added later.

### Nano versioning — first sourced version numbers

Prior wiki state: knew "preview vs stable" concurrency exists. **This source confirms Nano 1 and Nano 2 as named versions** (Oct 2024 launch was on Nano 2). Today's "stable" model is presumably Nano 2 or newer; today's "preview" presumably Nano 3 or a Nano 2 successor — but neither mapping is sourced.

### Enrollment

Prior wiki state: AICore Developer Preview requires Google Group + Play Store opt-in. **This source clarifies that the original developer-facing experimental-access launch (Oct 2024) had no enrollment** — just a Gradle dep. Reconciliation: today's AICore Developer Preview is specifically for **pre-release Nano builds**, not for developer access overall. The two flows coexist — broad developer access (no enrollment) for stable, opt-in for preview.

### Multimodal Nano

Prior wiki state: Gemini Nano dev page (current docs) describes Nano as multimodal across input modalities. **This source clarifies that multimodal was withheld from developers at the Oct 2024 launch** even though Google's own apps were already using it. Multimodal developer access came later — probably with the GenAI APIs (Image Description, Speech Recognition) in ML Kit. No source directly dates the multimodal-for-developers cutover.

### AICore distribution

This source doesn't take a side on the OTA-vs-Play-Store contradiction; it just says AICore relieves developers of having to "distribute runtimes, models and other components." Contradiction remains unresolved.

## Resolved open questions

- **Specific Nano version numbers** — Nano 1 and Nano 2 confirmed (with benchmarks).
- **First sourced developer-supported device** — Pixel 9 series (Oct 2024).
- **First concrete code samples in the wiki** — Kotlin Coroutine-based `generativeModel.generateContent()` API.

## New / refined open questions

- **Identity of AI Edge SDK vs current GenAI APIs in ML Kit** — see reconciliation table above.
- **Current Nano version number** — what's "stable" today? Nano 2 still? Nano 3?
- **Date of the multimodal-for-developers cutover** — Image Description and Speech Recognition APIs presumably mark it; no source dates the transition.
- **Pixel 8 Pro support timing** — added when? Or never made it for developers?
- **Per-device parity** — when "support for more devices" arrived, what was the rollout?

## Pages updated

New entity page:
- [AI Edge SDK](../entities/ai-edge-sdk.md) — the developer SDK as named at the Oct 2024 launch.

Major updates to existing entity pages:
- [Gemini Nano](../entities/gemini-nano.md) — added Nano 1 vs Nano 2 benchmarks, "nearly twice the size" claim, arxiv reference, **Pixel 9 series confirmed as first developer-supported device (Oct 2024)** with the Pixel 8 Pro context.
- [AICore](../entities/aicore.md) — added historical note: at Oct 2024 launch the developer-facing SDK was AI Edge SDK; Pixel 9 was launch device.
- [GenAI APIs](../entities/genai-apis.md) — added History sub-section with the AI Edge SDK lineage and the open question of identity.
- [AICore Developer Preview](../entities/aicore-developer-preview.md) — clarified that today's enrollment flow is for **pre-release Nano** builds, distinct from the Oct 2024 broad experimental-access launch (which had no enrollment).

Other:
- [Overview](../overview.md) — added Nano versioning history (Nano 1, Nano 2 with benchmarks) and the AI Edge SDK lineage open question.
- [Index](../index.md) — added the new AI Edge SDK page and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: Nano 1 and Nano 2 are not separate entity pages — they live as a "Versions" section on the [Gemini Nano](../entities/gemini-nano.md) page. The arxiv paper `2312.11805`, the GitHub samples repo `github.com/android/ai-samples`, and the integration-guide URL `developer.android.com/ai/gemini-nano/experimental` are referenced inline but not yet ingested as their own sources.
