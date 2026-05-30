---
title: Gemini in Android Studio
type: entity
created: 2026-05-01
updated: 2026-05-01
sources: [sources/2026-05-01-android-developer-ai-landing.md]
tags: [google, android, android-studio, dev-tool, gemini, cloud-backed]
---

# Gemini in Android Studio

A cloud-backed AI coding companion integrated into Android Studio. Listed under "Accelerate development" on the [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md).

> **Scope note:** This is a developer-productivity tool, not an in-app AI surface. Included in the wiki because the Android dev landing page features it, and because it is part of the broader Android-AI portfolio Brent is mapping. It does not run on-device on the user's phone — it runs against cloud Gemini at developer time, in the IDE.

## What it is

The landing page describes Gemini in Android Studio as Google's AI coding companion for Android development. Documentation lives at `developer.android.com/gemini-in-android`. Android Studio is downloadable at `developer.android.com/studio`.

Adjacent tool mentioned on the landing page: **Google AI Studio** (`aistudio.google.com`) — a web-based prototyping tool for the Gemini API. Not a separate wiki page (per the no-stubs rule); mentioned here because the two are commonly confused.

## Position

- **Cloud-backed,** not on-device.
- **IDE-time,** not runtime — assists the developer writing Android code, not the app's users.
- Distinct from in-app AI (GenAI APIs, Firebase AI). A developer can ship an app with no AI features and still use Gemini in Android Studio while building it.

## Key facts

- Embedded in Android Studio; no separate install.
- Powered by Gemini (model version unspecified on the landing page).

## Open questions

- **Which Gemini model** powers it? Pro? Flash? A custom code-tuned variant?
- **Privacy / code-leakage policy** — what code from the open project is sent to Google? Not addressed on the landing page, which carries no policy language at all.
- **Pricing** — bundled with Studio, paywalled, quota-limited?
- **Capabilities** — chat, completion, refactor, test generation, build-error explain? Landing page describes it only as a "coding companion."

## See also
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) — where this surface is featured.

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
