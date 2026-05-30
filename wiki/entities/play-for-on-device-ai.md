---
title: Play for On-Device AI
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-android-developer-ai-landing.md, sources/2026-05-01-android-developer-gemini-nano.md, sources/2026-04-29-android-developer-ai-custom.md]
tags: [google, android, google-play, model-distribution, app-bundles]
---

# Play for On-Device AI

A model-distribution mechanism that lets Android apps deliver **app-specific** ML and GenAI model assets through Google Play and App Bundles, instead of bundling them directly into the APK. Early-access program (form-gated) per the [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md).

> **Scope (resolved 2026-05-01):** Play for On-Device AI is **not** the distribution path for [Gemini Nano](./gemini-nano.md). Nano is platform-managed by [AICore](./aicore.md), with downloads routed through [Private Compute Services](./private-compute-services.md). Play for On-Device AI is for the app-specific custom models that an app developer ships themselves (typically [LiteRT](./litert.md) format).

> **Don't confuse with Play services LiteRT runtime distribution.** The wiki has **two distinct "Play distribution" mechanisms** for on-device AI:
>
> | Mechanism | Distributes | Source |
> |---|---|---|
> | **Play services LiteRT runtime** | The LiteRT runtime + hardware-accelerator delegates themselves (so apps don't statically link `.so` libraries) | [/ai/custom](../sources/2026-04-29-android-developer-ai-custom.md) |
> | **Play for On-Device AI** (this page) | App-specific *model assets* (`.tflite` files, etc.) via App Bundles | [Android dev landing](../sources/2026-05-01-android-developer-ai-landing.md) |
>
> Different scopes (runtime code vs model weights), different lifecycle, different developer-facing APIs. Easy to confuse because both involve Play and on-device ML.

## What it is

Per the landing page, Play for On-Device AI lets developers:

> "Improve ML model performance and simplify distribution using App Bundles and Google Play delivery."

The form-gated link is `forms.gle/udLiRgA6zFzpfxZy9`.

## Why this matters

On-device models are big — multi-hundred-MB to multi-GB. Shipping them inside the APK has real costs (download size, install time, update churn). Play for On-Device AI is the architectural answer: **the model is delivered as a Play asset, separately from the app code**, and presumably can be updated, shared across apps that use the same base model, or downloaded on demand.

This complements the on-device runtime story for custom models: [LiteRT](./litert.md) executes the model; Play for On-Device AI delivers it.

## Key facts

- **Status:** early-access program; signup is form-gated. Not generally available as of the page fetch (2026-05-01).
- **Distribution channel:** Google Play, via App Bundles.
- **Targets:** app-specific ML / GenAI models (custom models the app developer ships). **Not** for platform foundation models like Nano.

## Open questions

- **Sharing across apps:** can two apps that depend on the same base model share a single on-device copy? This would be the obvious win and may be the program's main thesis, but the landing page doesn't say.
- **Update model:** are model updates pushed automatically, or pulled on app update?
- **Model formats supported:** LiteRT (.tflite) only? PyTorch via ExecuTorch? Custom binaries?
- **Size limits / quotas:** none stated.
- **Geographic / device constraints** — not specified.

## See also
- [LiteRT](./litert.md) — the runtime that executes Play-delivered models.
- [Gemini Nano](./gemini-nano.md) and [AICore](./aicore.md) — the *other* on-device model path, which uses platform-managed distribution rather than Play.
- [ML Kit](./ml-kit.md) — bundles models for built-in tasks (separate from this mechanism).

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md) — clarifies that Nano is AICore-managed, leaving Play for On-Device AI scoped to app-specific custom models.
- [Use LiteRT on Android (developer.android.com, 2026-04-29)](../sources/2026-04-29-android-developer-ai-custom.md) — establishes Google Play services as the LiteRT runtime distribution mechanism (a separate "Play distribution" path; not this page's scope).
