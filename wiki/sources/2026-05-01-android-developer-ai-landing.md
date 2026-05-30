---
title: "Android developer AI landing page"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://developer.android.com/ai
fetched: 2026-05-01
publisher: Google (Android developer site)
publication_date: undated overall (latest dated case-study link is May 2025)
raw: ../../raw/2026-05-01-android-developer-ai-landing.md
tags: [google, android, ml-kit, genai-apis, firebase-ai, gemini-nano, gemini-pro, gemini-flash, imagen, play-for-on-device-ai, landing-page]
---

# Android developer AI landing page

Official Android developer landing page for AI. The Android-developer-facing counterpart to the [Google AI Edge landing page](./2026-05-01-google-ai-edge-landing.md). Materially shifts the picture: where the Google AI Edge page presented an inventory of runtimes and frameworks, this page presents an **app-developer-facing portfolio** divided into on-device and cloud, with **ML Kit GenAI APIs** (not AICore) as the headline on-device GenAI surface.

## Citation

- **URL:** https://developer.android.com/ai
- **Fetched:** 2026-05-01
- **Snapshot:** [raw/2026-05-01-android-developer-ai-landing.md](../../raw/2026-05-01-android-developer-ai-landing.md)
- The page itself is undated; the most recent dated link is a **May 2025** case-study blog post.

## TL;DR

Android AI is presented as three paths: (1) on-device turnkey via [GenAI APIs](../entities/genai-apis.md) in [ML Kit](../entities/ml-kit.md), powered by [Gemini Nano](../entities/gemini-nano.md); (2) on-device custom via [LiteRT](../entities/litert.md), optionally distributed by [Play for On-Device AI](../entities/play-for-on-device-ai.md); (3) cloud via [Firebase AI](../entities/firebase-ai.md), which gates access to Gemini Pro, Gemini Flash (incl. Nano Banana), and Imagen. AICore is **not mentioned** on the page — strongly implying it is the platform substrate underneath ML Kit GenAI APIs, not a developer-facing API at this layer. ML Kit is alive and central, contradicting any inference from the Google AI Edge landing page that it was being subsumed.

## Key claims

1. **Three-path Android AI portfolio**, on-device vs cloud:
   - **On-device, turnkey:** ML Kit + GenAI APIs → Gemini Nano.
   - **On-device, custom:** LiteRT (optionally + Play for On-Device AI for delivery).
   - **Cloud:** Firebase AI → Gemini Pro / Flash (incl. Nano Banana) / Imagen.
2. **GenAI APIs are "ML Kit APIs powered by Gemini Nano,"** for "common tasks" (the landing page specifically references summarization). Labeled "New" on the page.
3. **AICore is unmentioned on this page.** The developer-facing API for on-device generative AI is presented as GenAI APIs in ML Kit, not AICore.
4. **Gemini Nano is multimodal** ("text + image understanding") per the landing page.
5. **Firebase AI is the canonical cloud path** for Gemini Pro/Flash/Imagen on Android. (Note: this is the rebrand of "Firebase Vertex AI" / "Vertex AI in Firebase" — page uses "Firebase AI" only.)
6. **Nano Banana is a Gemini Flash image-generation capability** — *not* a variant of Gemini Nano. Easily confused.
7. **ML Kit is alive and prominently featured.** Hosted at `developers.google.com/ml-kit` (separate from `ai.google.dev/edge`). Tagline: "production-ready solutions to common tasks and requires no ML expertise. Models are built-in and optimized for mobile."
8. **LiteRT is positioned as the "more control / your own ML models" tier** beneath ML Kit on Android. The page links to `/ai/custom` ("Custom models with LiteRT").
9. **MediaPipe is treated as alive**, scoped to "live and streaming media." Linked out to `ai.google.dev/edge/mediapipe/solutions/guide` (i.e. the AI Edge brand surface).
10. **Play for On-Device AI** is a model-distribution mechanism via App Bundles + Google Play. Early-access, form-gated.
11. **Four shipped uses of Gemini Nano** are cited via blog posts:
    - Recorder (Pixel) — Aug 2024 — voice summarization.
    - TalkBack — Sep 2024 — accessibility, image descriptions for low-vision users.
    - Firebase AI showcase — Oct 2024 — apps using cloud Gemini through Firebase.
    - Envision — May 2025 — summarization with GenAI APIs.
12. **Spec silence:** the page states no device requirements, no minimum Android version, no chip support, no perf numbers, no pricing.

## Notable details

- The hero presents three pathways prominently: on-device with Nano, advanced cloud Gemini, and a "choose the right AI solution" overview.
- **NNAPI is unmentioned.** Across two ingested sources now, neither has named NNAPI — open question whether it is formally deprecated and on what timeline remains unanswered.
- "Gemini in Android Studio" and "Google AI Studio" are dev-productivity tools, not in-app AI. Both cloud-backed.
- The page contains **zero policy/safety/privacy language**, despite emphasizing "on-device" privacy benefits in the framing.

## Contradictions / agreements with other sources

vs. [Google AI Edge landing page](./2026-05-01-google-ai-edge-landing.md):

- **ML Kit:** Edge page omitted it entirely; this page treats it as central. **Reconciliation:** ML Kit is the Android app-developer surface for on-device GenAI; Google AI Edge is the lower-level/cross-platform brand. ML Kit's GenAI APIs are presumably implemented atop AI Edge runtimes (LiteRT) and the AICore platform primitive. They live on different documentation surfaces (`developers.google.com/ml-kit` vs `ai.google.dev/edge`).
- **AICore:** Edge page named AICore as the Android delivery vehicle for Gemini Nano; this page does not mention AICore at all. **Reconciliation:** AICore likely is the platform substrate but not the developer-facing API; the developer-facing API is GenAI APIs in ML Kit. The previous wiki claim that "an Android developer might call AICore directly" is overstated and corrected on the [AICore page](../entities/aicore.md).
- **MediaPipe:** Edge page treated MediaPipe Tasks/Framework as core to AI Edge; this page presents MediaPipe as a third on-device option scoped to live/streaming media, linking to the AI Edge surface for it. Consistent with MediaPipe being part of AI Edge but a less prominent path for typical Android app developers than ML Kit + GenAI APIs.

vs. prior wiki claims:

- **Open question on Google AI Edge page** ("how does Google AI Edge relate to ML Kit?") is partially resolved: ML Kit is the Android app-developer surface; AI Edge is the cross-platform runtime brand. They co-exist, hosted on different sites.
- **Open question on Gemini Nano page** ("API surface — through MediaPipe Tasks, AICore, or GenAI APIs in Play Services?") is mostly resolved: the canonical Android dev path is **GenAI APIs in ML Kit**. AICore is presumably the substrate, not the call site.

## Pages updated

New entity pages created from this source:
- [ML Kit](../entities/ml-kit.md)
- [GenAI APIs](../entities/genai-apis.md)
- [Firebase AI](../entities/firebase-ai.md)
- [Gemini Pro](../entities/gemini-pro.md)
- [Gemini Flash](../entities/gemini-flash.md)
- [Imagen](../entities/imagen.md)
- [Play for On-Device AI](../entities/play-for-on-device-ai.md)
- [Gemini in Android Studio](../entities/gemini-in-android-studio.md)

Existing entity pages updated:
- [Gemini Nano](../entities/gemini-nano.md) — added multimodality, four shipped use cases, corrected the API-path open question.
- [AICore](../entities/aicore.md) — reframed as platform substrate; flagged absence from Android dev landing page.
- [LiteRT](../entities/litert.md) — added the "Custom models with LiteRT" framing as the lower-level tier beneath ML Kit on Android.
- [Google AI Edge](../entities/google-ai-edge.md) — resolved the ML Kit open question; added cross-link.

Other updates:
- [Overview](../overview.md) — replaced Google-only synthesis with the three-path Android AI portfolio framing.
- [Index](../index.md) — added 8 new pages and this source.
- [Log](../log.md) — appended ingest entry.

Mentioned by name on this source but **no dedicated wiki page** (per the no-stubs rule):
- Nano Banana (one-phrase mention; lives as inline mention on [Gemini Flash](../entities/gemini-flash.md)).
- Google AI Studio (briefly described; inline on [Gemini in Android Studio](../entities/gemini-in-android-studio.md)).
- The four case-study blog posts are referenced but not ingested as sources; they could be filed individually if Brent ingests them later.
