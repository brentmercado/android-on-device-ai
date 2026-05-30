---
title: Google I/O 2025 session — Gemini Nano on Android: Building with on-device gen AI
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-io-2025, gemini-nano, ml-kit, genai-apis, android, may-2025, session, historical]
---

# Google I/O 2025 session — Gemini Nano on Android: Building with on-device gen AI

## Citation

- **Title:** "Gemini Nano on Android: Building with on-device gen AI"
- **URL:** `https://io.google/2025/explore/technical-session-14/`
- **Event:** Google I/O 2025 (held May 2025). Exact session date/time not shown.
- **Track:** Android
- **Level:** Beginner
- **Session type:** Technical session
- **Speakers:** Not visible in extraction (Speakers section header present, names absent)
- **Fetched:** 2026-05-02 via WebFetch extraction (session card + abstract only; no transcript)
- **Raw snapshot:** [`raw/2025-05-io-google-gemini-nano-android-session.md`](../../raw/2025-05-io-google-gemini-nano-android-session.md)

## TL;DR

Thin session card from Google I/O 2025. **Confirms I/O 2025 was the public unveiling event for the four feature-specific ML Kit GenAI APIs** (summarization, proofreading, rewriting, image description) that the wiki has fully sourced from the May 14, 2025 artifact ship and the May 20, 2025 announcement blog. The abstract names exactly the four feature APIs — Prompt API and Speech Recognition are absent (they migrated/launched later: Oct 2025 and Jan 2026 respectively), consistent with the wiki's release-notes-sourced timeline.

**Track / level shifts vs the [I/O 2024 session](./2024-05-io-google-ai-edge-session-transcript.md) are notable inventory data:**
- I/O 2024: cross-platform / Intermediate / "Generative AI on mobile and web" framing
- I/O 2025: Android-specific / Beginner / "Gemini Nano on Android" framing

Reflects the API maturation arc — Google moved from "MediaPipe Tasks + bring-your-own-model" (2024) to "easy turnkey ML Kit GenAI APIs powered by Nano" (2025).

## Filed thin per low-yield-deep-dive precedent

Following the precedent established with the [I/O 2024 session card](./2024-05-io-google-ai-edge-session.md) and the [MediaPipe LLM Inference Android sub-page](./2026-03-31-mediapipe-llm-inference-android.md): when a session-card source has only abstract-level content, file what's there honestly without padding. The substantive technical depth would require the YouTube transcript (manual extraction; WebFetch can't reach YouTube content).

## Key claims

### Session positioning

- **Title:** "Gemini Nano on Android: Building with on-device gen AI"
- **Track:** Android. **First sourced track classification.**
- **Level:** Beginner. **First sourced level classification.** Notable shift from I/O 2024's Intermediate level — reflects API maturation toward easier developer onramp.
- **Type:** Technical session.

### Abstract (verbatim)

> "Learn to build on-device gen AI with Gemini Nano, with a priority on user privacy and offline functionality. We'll talk about how to think through on-device use-cases for your app, and introduce a new set of generative AI APIs that harness the power of Gemini Nano. These new APIs make it easy to implement use cases to summarize, proofread, and rewrite text, as well as to generate image descriptions."

### Four APIs named in abstract

- **Summarize** → maps to `com.google.mlkit:genai-summarization:1.0.0-beta1`
- **Proofread** → maps to `com.google.mlkit:genai-proofreading:1.0.0-beta1`
- **Rewrite** → maps to `com.google.mlkit:genai-rewriting:1.0.0-beta1`
- **Image descriptions** → maps to `com.google.mlkit:genai-image-description:1.0.0-beta1`

All four shipped together on **2025-05-14** per the wiki's existing release-notes sourcing — same week as Google I/O 2025. The May 20 blog post was the public-launch announcement six days later.

### APIs NOT mentioned (consistent with wiki timeline)

- **Prompt API** — didn't migrate to ML Kit namespace until 2025-10-29 (5 months after I/O 2025). The May 14 ship + May 20 announcement covered only the four feature APIs because Prompt was still under the AI Edge SDK namespace at that point.
- **Speech Recognition** — didn't launch until 2026-01-28 (8 months after I/O 2025).

This abstract-level confirmation aligns perfectly with the wiki's existing 13-month sequential migration timeline.

## Notable details

- **The "new set of generative AI APIs"** framing in the abstract is the **first sourced public-unveiling-event positioning** of the ML Kit GenAI APIs. The May 20 launch blog and ML Kit release notes confirm dates and artifacts; this confirms the I/O 2025 conference was the public stage for the unveiling.
- **The track shift from "Cross-platform" to "Android-specific"** is itself meaningful inventory data. I/O 2024's session covered MediaPipe Tasks across mobile/web; I/O 2025's session is Android-only. Possible read: ML Kit (which is Android-specific) became the new headline GenAI surface, while MediaPipe (cross-platform) faded in prominence — consistent with the wiki's separately-sourced Mar 2026 deprecation of MediaPipe LLM Inference for Android/iOS.
- **The level shift from Intermediate to Beginner** reflects the explicit ease-of-use pitch: the abstract's "These new APIs make it easy to implement use cases" framing matches the wiki's existing characterization of the feature-specific APIs as low-effort vs the Prompt API's high-effort/customizable framing.
- **Speakers section present but empty in extraction** — could be real (page not fully populated) or extraction artifact. Cannot claim definitive speaker-absence. Plausible but unsourced candidates: Caren Chang / Chengji Yan / Taj Darra (the May 20 launch-blog authors).
- **No mention of LiteRT GPU + NPU preview** in this session's abstract — the [Jan 2026 LiteRT production-graduation source](./2026-01-28-litert-universal-framework-blog.md) attributes the LiteRT GPU + NPU preview to "Google I/O '25" but presumably via a separate I/O 2025 session, not this Android-track Nano session.

## Contradictions / agreements with other sources

- **Agrees with the [May 2025 launch blog](./2025-05-20-on-device-genai-apis-blog.md) and [ML Kit release notes](./2026-05-02-ml-kit-release-notes.md)** on the four-API set unveiled in May 2025.
- **Strengthens the wiki's existing reading** of the May 2025 launch as a coordinated event: artifact ship (May 14) + I/O 2025 unveiling (May 20-22 timeframe; exact session date not on page) + blog announcement (May 20).
- **Refines the wiki's I/O 2024 → I/O 2025 narrative arc:** Google's GenAI session pitch shifted from cross-platform/lower-level (2024) to Android-specific/higher-level (2025) — consistent with the broader ML Kit GenAI APIs becoming the headline path on Android while MediaPipe LLM Inference began its eventual deprecation arc.

## Pages updated

- [GenAI APIs](../entities/genai-apis.md) — minor: I/O 2025 unveiling-event noted; track/level classification (Android / Beginner) sourced.

## Quotes

- **Session title (verbatim):** "Gemini Nano on Android: Building with on-device gen AI"
- **Abstract (verbatim):** "Learn to build on-device gen AI with Gemini Nano, with a priority on user privacy and offline functionality. We'll talk about how to think through on-device use-cases for your app, and introduce a new set of generative AI APIs that harness the power of Gemini Nano. These new APIs make it easy to implement use cases to summarize, proofread, and rewrite text, as well as to generate image descriptions."
