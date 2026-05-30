---
title: ML Kit
type: entity
created: 2026-05-01
updated: 2026-05-01
sources: [sources/2026-05-01-android-developer-ai-landing.md, sources/2026-05-01-android-developer-gemini-nano.md]
tags: [google, android, ml-kit, on-device, high-level-api]
---

# ML Kit

Google's mobile-app-developer-facing on-device ML SDK. Hosted at `developers.google.com/ml-kit`. The Android-developer entry point for both traditional ML tasks and — newly — on-device generative AI via [GenAI APIs](./genai-apis.md).

## What it is

Per the [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md):

> "ML Kit provides production-ready solutions to common tasks and requires no ML expertise. Models are built-in and optimized for mobile."

ML Kit is presented as the turnkey on-device option: you call an API, you get a result; no model authoring, no runtime configuration. For developers who need more control, the page directs them down to [LiteRT](./litert.md) for custom models.

## Position in the Android AI stack

The Android developer landing page divides Android AI into three paths. ML Kit anchors the on-device turnkey path:

```
On-device, turnkey:   App → ML Kit → (GenAI APIs powered by Gemini Nano | classic ML tasks)
On-device, custom:    App → LiteRT (optionally distributed via Play for On-Device AI)
Cloud:                App → Firebase AI → Gemini Pro / Flash / Imagen
```

## Key facts

- **Primary developer surface for on-device AI on Android**, including the new generative-AI APIs.
- **Hosts [GenAI APIs](./genai-apis.md)** — six APIs (Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition) powered by [Gemini Nano](./gemini-nano.md), labeled "New" on the Android dev landing page.
- **GenAI APIs have a separate Additional ToS** — `developers.google.com/ml-kit/genai-terms` — distinct from the regular ML Kit terms.
- **Lives outside the [Google AI Edge](./google-ai-edge.md) brand surface** — ML Kit is at `developers.google.com/ml-kit`, AI Edge is at `ai.google.dev/edge`. Both are Google, but documented separately. This resolves an open question raised by the AI Edge page.
- **Underlying runtime confirmed:** GenAI APIs are "built on top of [AICore](./aicore.md)" per the Gemini Nano dev page. For classic ML APIs, the runtime is presumably LiteRT, but not stated explicitly.

## Open questions

- **What's in the classic-ML catalog?** The GenAI APIs catalog is now known (six APIs); the classic ML Kit catalog (vision, text, language ID, etc.) is referenced as "common tasks" but not enumerated by sources so far.
- **Which APIs are GA vs beta vs experimental?** Not specified.
- **Min Android version, device requirements?** Not specified.
- **How does ML Kit relate to MediaPipe Tasks?** Both are "high-level low-code APIs," both are Google, both target mobile. ML Kit lives on the Android dev site; MediaPipe Tasks lives under Google AI Edge and is cross-platform. The split appears to be: ML Kit = Android-app-developer convenience; MediaPipe Tasks = cross-platform, including iOS/web/embedded.
- **What does "ML Kit" mean post-AI-Edge-rebrand?** Whether ML Kit will eventually be folded into AI Edge or stay as an Android-specific surface is unclear.

## See also
- [GenAI APIs](./genai-apis.md) — the on-device generative-AI APIs hosted in ML Kit.
- [Gemini Nano](./gemini-nano.md) — the on-device model the GenAI APIs are powered by.
- [Gemma](./gemma.md) — open-weights model family upstream of Nano (Gemma N → Gemini Nano N pipeline).
- [LiteRT](./litert.md) — the lower-level tier for developers who need custom models.
- [Google AI Edge](./google-ai-edge.md) — the cross-platform brand sibling.
- [MediaPipe Tasks](./mediapipe-tasks.md) — the cross-platform analogue of ML Kit's high-level APIs.

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md) — confirms ML Kit GenAI APIs are built on AICore; introduces the GenAI Additional ToS.
