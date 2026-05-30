---
title: Private Compute Core (PCC)
type: entity
created: 2026-05-01
updated: 2026-05-01
sources: [sources/2026-05-01-android-developer-gemini-nano.md]
tags: [google, android, privacy, architecture, private-compute-core, aicore]
aliases: [PCC]
---

# Private Compute Core (PCC)

Google's architectural-principles framework for sandboxed, privacy-preserving on-device machine learning on Android. The framework that [AICore](./aicore.md) implements. Documented academically in the **2022 arxiv paper at `arxiv.org/abs/2209.10317`** ("Private Compute Core").

## What it is

PCC is a set of architectural principles for running ML inference on a user's device with strong privacy guarantees by construction — not by promise, but by enforced isolation. The [Gemini Nano dev page](../sources/2026-05-01-android-developer-gemini-nano.md) names two principles AICore inherits from PCC:

- **Restricted Package Binding** — the runtime is isolated from most packages on the device. Modifications can only be delivered via a full Android OTA. This means no app, no Play Services update, no developer tooling can change the runtime out from under the user.
- **Indirect Internet Access** — the runtime has no direct internet access. All outbound network requests (model downloads, telemetry, updates) must go through a separately reviewed broker. On Android that broker is [Private Compute Services (PCS)](./private-compute-services.md), an open-source companion APK.

## Why it matters

PCC reframes the on-device-ML privacy story from a marketing claim into an architectural property:

- An app calling Gemini Nano via [GenAI APIs](./genai-apis.md) can't exfiltrate the user's prompt to its own backend through Nano, because the runtime hosting Nano (AICore) cannot reach the app's network — and PCS, which can, only does very specific things.
- Google itself can't quietly modify AICore's behavior: any change ships in the Android OTA, which is auditable.

This is the basis for the page-level claim that "AICore is built to isolate each request and doesn't store any record of the input data or the resulting outputs."

## Key facts

- **Documented in:** [arxiv.org/abs/2209.10317](https://arxiv.org/abs/2209.10317) (Google, 2022).
- **Implemented on Android by:** AICore (the model-hosting system service) + Private Compute Services (the internet broker).
- **Two named principles** from the Gemini Nano dev page: Restricted Package Binding, Indirect Internet Access.

## Open questions

- **Full principle catalog:** the dev page names two principles but PCC may have more. The arxiv paper would have the complete framing.
- **Predecessor systems on Android:** PCC predates Gemini Nano (paper is 2022, Nano launched late 2023). What Android subsystems were earlier consumers of PCC — Now Playing? Live Caption? Smart Reply? Not yet sourced.
- **Equivalent on iOS / other platforms:** PCC is Android-specific framing; Apple's Private Cloud Compute is a related but distinct concept. No source touches the comparison yet.
- **What enforces these principles** — SELinux policy, Android kernel features, Mainline modules? Not addressed in the dev page; the arxiv paper would have it.

## See also
- [AICore](./aicore.md) — the system service that implements PCC principles for hosting Gemini Nano.
- [Private Compute Services (PCS)](./private-compute-services.md) — the open-source internet broker.
- [Gemini Nano](./gemini-nano.md) — the on-device model whose privacy story rests on PCC.

## Sources
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md)
