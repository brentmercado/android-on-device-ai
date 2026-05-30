---
title: Firebase AI
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-android-developer-ai-landing.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md]
tags: [google, firebase, cloud, gemini-pro, gemini-flash, imagen]
aliases: ["Firebase Vertex AI", "Vertex AI in Firebase"]
---

# Firebase AI

Firebase's mobile-app-developer surface for accessing Google's flagship cloud generative AI models (Gemini Pro, Gemini Flash, Imagen). The canonical cloud path on the [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) for accessing models that don't run on-device.

> **Naming:** "Firebase AI" appears to be the current branding for what was previously called "Firebase Vertex AI" or "Vertex AI in Firebase." The Android dev landing page uses "Firebase AI" only. (Naming continuity not yet sourced — flagged for verification.)

## What it is

Per the landing page:

> "Access the full power of flagship models such as Gemini Pro, Gemini Flash (including Nano Banana), and Imagen using Firebase AI."

Firebase AI is the cloud counterpart to the on-device path. For an Android app developer choosing between paths:

- **On-device** ([GenAI APIs](./genai-apis.md) → [Gemini Nano](./gemini-nano.md)) — offline, private, latency-friendly, capability-limited.
- **Cloud** (Firebase AI → Gemini Pro / Flash / Imagen) — full model power, network-dependent, billed.

## What it gates access to

- [Gemini Pro](./gemini-pro.md) — flagship cloud Gemini.
- [Gemini Flash](./gemini-flash.md) — advanced cloud Gemini, which includes the Nano Banana image-generation capability.
- [Imagen](./imagen.md) — cloud image generation.

## Key facts

- **Cloud-only** — Firebase AI brokers calls to Google's hosted models; not an on-device offering.
- **Mobile-developer-targeted** — alternative to calling the Gemini API directly with a server-side key. Firebase AI handles auth, billing, and rate-limiting on a per-app basis.
- **Showcase blog post:** Oct 2024 ("Innovative Android apps using Firebase AI"). Cited by the Android dev landing page.

## Hybrid AI patterns (cloud side of the on-device + cloud combo)

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), **Kakao Mobility built a hybrid AI architecture** combining on-device Nano (via the [Prompt API](./prompt-api.md)) with cloud Gemini Flash (via Firebase AI). Sa-ryong Kang's verbatim framing: "Kakao built a unified function leveraging Gemini Flash in the cloud when local inference couldn't ensure good quality. With this hybrid AI approach, they are able to provide consistent experiences to all of their users."

Pattern:

1. Try on-device inference via Prompt API ([Gemini Nano](./gemini-nano.md) on [AICore](./aicore.md)).
2. If local inference quality insufficient → fall back to cloud via Firebase AI calling [Gemini Flash](./gemini-flash.md).
3. Single unified function abstracts the routing.

**Hybrid orchestration is left to the app** — Firebase AI itself doesn't (per current sources) provide built-in "try on-device first" routing. Apps must implement the quality threshold, fallback decision, and unified call surface themselves. See the full case study on [Prompt API](./prompt-api.md).

This is the wiki's first sourced concrete pattern combining on-device GenAI with cloud GenAI in a single workflow. Could anchor a future "hybrid AI" concept page if more sources surface.

## Open questions

- **Exact rename history.** Is "Firebase AI" formally a renamed "Firebase Vertex AI," a sibling product, or a marketing umbrella? The landing page doesn't say. Needs the Firebase docs.
- **Pricing / quotas.** Not addressed on the landing page.
- **Model availability per region** — not addressed.
- **Streaming vs blocking calls, function-calling support, JSON mode** — not addressed.
- ~~**Hybrid patterns:** does Firebase AI support a "try on-device first, fall back to cloud" routing, or is hybrid orchestration left to the app?~~ **Partially resolved (May 2025):** orchestration is left to the app per the Kakao Mobility case study above. Whether Firebase AI offers any built-in hybrid routing primitive remains unsourced.

## See also
- [Gemini Pro](./gemini-pro.md), [Gemini Flash](./gemini-flash.md), [Imagen](./imagen.md) — the models surfaced through Firebase AI.
- [GenAI APIs](./genai-apis.md) — the on-device alternative.
- [Prompt API](./prompt-api.md) — the on-device counterpart in the Kakao hybrid AI case study; full case study lives there.
- [Gemini Nano](./gemini-nano.md) — the on-device model in the hybrid pattern.

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — Kakao Mobility hybrid AI case study; Firebase AI as the cloud-side anchor for "try on-device first, fall back to Gemini Flash" patterns; clarification that hybrid orchestration is app-side, not Firebase-AI-built-in.
