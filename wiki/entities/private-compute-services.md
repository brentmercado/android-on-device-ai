---
title: Private Compute Services (PCS)
type: entity
created: 2026-05-01
updated: 2026-05-01
sources: [sources/2026-05-01-android-developer-gemini-nano.md]
tags: [google, android, privacy, open-source, private-compute-services, aicore]
aliases: [PCS]
---

# Private Compute Services (PCS)

An **open-source companion APK** that brokers all internet access for [AICore](./aicore.md) on Android. The implementation half of [Private Compute Core (PCC)](./private-compute-core.md)'s "indirect internet access" principle. Source code lives at **[github.com/google/private-compute-services](https://github.com/google/private-compute-services)**.

## What it is

PCC requires that the privacy-sensitive runtime (AICore) cannot make direct network calls. Instead, anything network-bound — model downloads, model updates, telemetry, anything — must go through a separately reviewed broker. PCS is that broker.

By being **open source**, PCS allows public scrutiny of exactly what data leaves the device and where it goes, which is what gives the AICore privacy story its teeth.

## Role in the on-device GenAI stack

```
App
  ↓ calls
ML Kit GenAI APIs
  ↓
AICore (Android system service, sandboxed)
  ↓ for any internet (model downloads, updates) ↓
Private Compute Services (open-source APK)        ← this page
  ↓
Internet (Google servers, etc.)
```

App ↔ AICore is local IPC. AICore ↔ Internet is impossible directly; it has to go through PCS. Per the [Gemini Nano dev page](../sources/2026-05-01-android-developer-gemini-nano.md), Nano model downloads and updates are routed through PCS.

## Key facts

- **Open source** at `github.com/google/private-compute-services`.
- **Sole conduit for AICore's internet access.** Implements PCC's Indirect Internet Access principle.
- **Handles Gemini Nano's distribution and update traffic** on behalf of AICore.

## Open questions

- **What other Android subsystems use PCS?** PCS predates Gemini Nano. Likely also brokers Now Playing, Live Caption, Smart Reply, etc. — but not sourced.
- **What does the auditable surface look like?** Specific endpoints, payload formats, telemetry policies — would need the GitHub repo or PCS docs.
- **Update model:** how is PCS itself updated — Play Store APK update, Mainline, OTA? Not addressed.
- **Trust model:** if PCS is open source and AICore is closed-but-OTA-only, what about the trust path between them? Not addressed.

## See also
- [Private Compute Core (PCC)](./private-compute-core.md) — the principles framework PCS implements.
- [AICore](./aicore.md) — the runtime PCS brokers internet for.
- [Gemini Nano](./gemini-nano.md) — the model whose distribution traffic flows through PCS.

## Sources
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md)
