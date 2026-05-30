---
title: MediaPipe Framework
type: entity
created: 2026-05-01
updated: 2026-05-02
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-05-02-github-google-ai-edge-org.md]
tags: [google, google-ai-edge, mediapipe, pipeline, low-level]
---

# MediaPipe Framework

The lower-level pipeline-construction layer of [Google AI Edge](./google-ai-edge.md). Used when developers need to combine multiple models with custom pre/post-processing into a single accelerated graph, rather than calling a turnkey [MediaPipe Tasks](./mediapipe-tasks.md) API.

## What it is

Per the [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md), MediaPipe Framework is a "low level framework" for "high performance accelerated ML pipelines" combining multiple models with pre/post processing. It is the substrate on which MediaPipe Tasks is built — a developer who needs more control than Tasks offers drops down to Framework.

## Position in the stack

```
MediaPipe Tasks         ← high-level, turnkey APIs
MediaPipe Framework     ← pipeline construction (this page)
LiteRT                  ← runtime executing the underlying models
```

## Key facts

- Designed for **multi-model pipelines** — chains of models with pre- and post-processing stages, rather than a single inference call.
- **Accelerated execution** is asserted at the framework level; per the landing page, GPU/NPU pipelines run "without blocking on the CPU." Implementation detail not given here.
- **Canonical GitHub repo:** `github.com/google-ai-edge/mediapipe` per the [Google AI Edge GitHub org page](../sources/2026-05-02-github-google-ai-edge-org.md). 35,038⭐ at fetch (2026-05-02) — the AI Edge org's most popular repo by a wide margin. Description: "Cross-platform, customizable ML solutions for live and streaming media." C++ primary language. Star count is consistent with this being the primary MediaPipe repo (rather than a fork or mirror), which strengthens the wiki's framing of MediaPipe as part of the AI Edge brand.

## Open questions

- What is the actual graph format / authoring syntax (proto-based graph definitions, code-as-config, both)? Landing page doesn't say.
- Cross-platform parity: how much of a Framework graph authored on Android is portable to iOS/web/embedded targets without rework?
- Does Framework expose hooks for vendor NPU SDKs (Qualcomm QNN, MediaTek NeuroPilot, etc.) or is acceleration purely via [LiteRT](./litert.md) underneath?

## See also
- [Google AI Edge](./google-ai-edge.md)
- [MediaPipe Tasks](./mediapipe-tasks.md)
- [LiteRT](./litert.md)

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — confirms `github.com/google-ai-edge/mediapipe` as the AI Edge org's primary MediaPipe repo (35k⭐).
