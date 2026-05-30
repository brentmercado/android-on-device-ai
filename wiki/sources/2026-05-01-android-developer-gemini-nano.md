---
title: "Android developer — Gemini Nano deep-dive page"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://developer.android.com/ai/gemini-nano
fetched: 2026-05-01
publisher: Google (Android developer site)
publication_date: undated overall (references blog posts dated Dec 2023 and Oct 2024)
raw: ../../raw/2026-05-01-android-developer-gemini-nano.md
tags: [google, android, gemini-nano, aicore, genai-apis, ml-kit, private-compute-core, private-compute-services, privacy, safety]
---

# Android developer — Gemini Nano deep-dive page

Official Android developer documentation for Gemini Nano. Substantially deeper than the Android AI landing page on the on-device generative path: enumerates the GenAI APIs catalog, characterizes AICore as a system service, and introduces the Private Compute Core / Private Compute Services privacy architecture.

## Citation

- **URL:** https://developer.android.com/ai/gemini-nano
- **Fetched:** 2026-05-01
- **Snapshot:** [raw/2026-05-01-android-developer-gemini-nano.md](../../raw/2026-05-01-android-developer-gemini-nano.md)
- The page itself is undated; outbound blog links date to Dec 2023 (the Nano/AICore launch post) and Oct 2024 (a privacy & safety deep-dive).

## TL;DR

The Android developer surface for on-device generative AI is six **ML Kit GenAI APIs** (Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition), all powered by [Gemini Nano](../entities/gemini-nano.md). Nano runs **inside** the [AICore](../entities/aicore.md) Android system service — not as an app-loadable model — and AICore is built on **[Private Compute Core](../entities/private-compute-core.md)** principles: restricted package binding (OTA-only modification) and indirect internet access via the open-source **[Private Compute Services](../entities/private-compute-services.md)** APK. Apps don't bundle Nano; AICore manages distribution and updates. The page enumerates capabilities and architecture but provides **no code samples, no device list, no Nano version numbers, no parameter counts, no performance numbers, and no cloud-vs-on-device decision guidance**. Per-API depth is deferred to ML Kit's per-API docs.

## Key claims

1. **GenAI APIs catalog (six APIs):** Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition. All exposed through [ML Kit](../entities/ml-kit.md), all powered by Nano.
2. **Gemini Nano modalities:** text in → text out, image in → text out, audio in → text out (speech recognition). Multimodal across input modalities.
3. **AICore is an Android system service** that "manages AI foundation models" (plural — implies a Nano-plus future). Hosts the model in a sandboxed system process; does not deliver it for apps to load themselves.
4. **AICore is built on Private Compute Core (PCC) principles:**
   - **Restricted Package Binding:** isolated from most packages; modifications only via full Android OTA.
   - **Indirect Internet Access:** no direct internet; all internet routes through Private Compute Services (PCS).
5. **Private Compute Services (PCS)** is an **open-source companion APK** (`github.com/google/private-compute-services`) that brokers AICore's internet access — including Nano model downloads and updates.
6. **Request isolation:** "AICore is built to isolate each request and doesn't store any record of the input data or the resulting outputs after processing them to protect user privacy."
7. **Nano distribution is platform-managed:** apps do **not** bundle the model; AICore handles distribution and updates via PCS. ("You don't need to worry about downloading or updating large models over the network.")
8. **Safety:** built-in safety features; "thorough evaluation against our safety filters." The architecture diagram shows input and output safety-signal processing. **Developers are explicitly told they remain "solely responsible for the safety of their API client and their app's user experience."**
9. **Legal surface:** ML Kit GenAI APIs are governed by a **separate Additional Terms of Service** (`developers.google.com/ml-kit/genai-terms`), distinct from regular ML Kit ToS.
10. **Per-API depth is deferred** to ML Kit's per-API documentation pages at `developers.google.com/ml-kit/genai/<api>/android`.
11. **LoRAs are referenced** in an architecture figure but not explained anywhere on the page. First mention of LoRA in the wiki sourcing.

## Notable details

- The page is **light on integration mechanics** — no Gradle dependencies, no manifest declarations, no code samples, no consent-flow guidance.
- **No mention of Pixel-only-ness** or specific chips. AICore is "rolled out via Android OTA," nothing more concrete.
- **No comparison to cloud Gemini** on this page — surprising given the Android AI landing page's three-path framing was on-device-vs-cloud.
- **PCC arxiv paper** (`arxiv.org/abs/2209.10317`, 2022) is the canonical academic reference for the privacy-architecture principles.

## Contradictions / agreements with other sources

vs. [Google AI Edge landing](./2026-05-01-google-ai-edge-landing.md):
- **AICore characterization deepens.** The AI Edge landing page named AICore as "the on-device GenAI primitive on Android" without further detail. This page makes it concrete: it's an Android system service, hosts the model in-process, manages distribution, sandboxed under PCC principles. **Agreement; significant added depth.**

vs. [Android developer AI landing](./2026-05-01-android-developer-ai-landing.md):
- **GenAI APIs catalog resolved.** The landing page only named summarization. This page lists all six APIs. **Agreement; resolves an open question.**
- **AICore now appears in the docs.** The landing page omitted AICore entirely; this Nano deep-dive treats AICore as central. The reframe of AICore as "platform substrate, not developer API" still holds — developers call ML Kit GenAI APIs, which sit on top of AICore. The landing page's omission of AICore is consistent with that framing (AICore isn't the developer API).
- **Confirms inference about Play for On-Device AI.** Nano is AICore-managed and not bundled by apps — so Play for On-Device AI is for app-specific custom models, not for Nano. **Agreement; confirms inference.**
- **Multimodality elaborated.** Landing page said "text + image understanding"; this page adds **audio understanding** (Speech Recognition API). **Agreement; extends.**
- **No cloud comparison here**, where the landing page had explicit three-path framing. Not a contradiction — the deep-dive page is on-device-only by design.

vs. prior wiki claims:
- **Open question on [Gemini Nano](../entities/gemini-nano.md)** ("Modalities — text-only or multimodal?") fully resolved: multimodal across input modalities (text, image, audio); text out.
- **Open question on [GenAI APIs](../entities/genai-apis.md)** ("What tasks are exposed?") fully resolved: six APIs catalog.
- **Open question on [AICore](../entities/aicore.md)** ("Is AICore part of the platform image, Play Services, or a separate updatable component?") partially resolved: it's an Android **system service**, modifiable only via full Android OTA. (Whether that means it ships in the Android image directly or as a Mainline module is still not pinned down.)
- **Open question on [AICore](../entities/aicore.md)** ("Privacy/permissions model?") substantially answered: PCC principles, request isolation, no input/output storage.
- **Open question on [Play for On-Device AI](../entities/play-for-on-device-ai.md)** ("For app-specific models or also platform models like Nano?") resolved: app-specific only; Nano is AICore-managed.

## Pages updated

New entity pages created:
- [Private Compute Core (PCC)](../entities/private-compute-core.md)
- [Private Compute Services (PCS)](../entities/private-compute-services.md)

Major updates to existing entity pages:
- [Gemini Nano](../entities/gemini-nano.md) — confirmed all three input modalities, characterization as hosted-inside-AICore, distribution via PCS, safety-responsibility statement.
- [AICore](../entities/aicore.md) — proper system-service characterization, PCC principles (Restricted Package Binding, Indirect Internet Access), request-isolation guarantees, foundation-models-plural framing.
- [GenAI APIs](../entities/genai-apis.md) — full six-API catalog with one-paragraph descriptions; ML Kit GenAI Additional ToS reference.

Minor updates:
- [Play for On-Device AI](../entities/play-for-on-device-ai.md) — confirms app-specific-models-only scope.
- [ML Kit](../entities/ml-kit.md) — references to GenAI Additional ToS.

Other:
- [Overview](../overview.md) — added on-device privacy-architecture section, refreshed open-questions list.
- [Index](../index.md) — added 2 new pages and this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule, no individual page was created for each of the six GenAI APIs (each had only a one-sentence description on this source); they live as sub-sections on the [GenAI APIs](../entities/genai-apis.md) catalog page until per-API ML Kit doc sources are ingested.

The two outbound blog posts (Dec 2023 launch post; Oct 2024 privacy & safety deep-dive) and the PCC arxiv paper are not yet ingested as their own sources — referenced only inline.
