---
title: "Google AI Edge — landing page"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://ai.google.dev/edge
fetched: 2026-05-01
publisher: Google
publication_date: unknown (page rev includes a 2024-09-04 dated note about LiteRT rename)
raw: ../../raw/2026-05-01-google-ai-edge-landing.md
tags: [google, google-ai-edge, litert, mediapipe, gemini-nano, aicore, landing-page]
---

# Google AI Edge — landing page

The marketing landing page for Google AI Edge. It is an inventory page: high-level descriptions of the products under the brand, with one-line value props and links into the deeper documentation. Substance per item is thin; depth lives on the linked sub-pages.

## Citation

- **URL:** https://ai.google.dev/edge
- **Fetched:** 2026-05-01
- **Snapshot:** [raw/2026-05-01-google-ai-edge-landing.md](../../raw/2026-05-01-google-ai-edge-landing.md)
- The page itself is undated overall; one in-page note carries the date **2024-09-04** announcing the LiteRT rename.

## TL;DR

"Google AI Edge" is the umbrella brand under which Google ships its on-device AI stack across mobile, web, and embedded. The brand bundles three runtime/API layers (MediaPipe Tasks → MediaPipe Framework → LiteRT), an LLM-focused offering (LiteRT-LM), tooling (Model Explorer, AI Edge Portal), and Gemini Nano as the flagship on-device model. The big structural fact: **TensorFlow Lite is now LiteRT** as of 2024-09-04. AICore is named on the page but lives outside the AI Edge brand on the Android developer site, and is the platform delivery vehicle for Gemini Nano on Android.

## Key claims

1. **Google AI Edge is positioned as a "full AI edge stack"** spanning "flexible frameworks, turnkey solutions, hardware accelerators." The brand groups MediaPipe Tasks, MediaPipe Framework, LiteRT, LiteRT-LM, Model Explorer, AI Edge Portal, and Gemini Nano.
2. **Three-layer runtime stack:** MediaPipe Tasks (low-code APIs) sits above MediaPipe Framework (lower-level pipeline construction), which in turn runs on LiteRT (the runtime). LiteRT accepts models authored in JAX, Keras, PyTorch, or TensorFlow.
3. **TensorFlow Lite is now LiteRT** — the page carries an explicit rename note dated **2024-09-04**.
4. **LiteRT runtime footprint is "only a few megabytes"** and supports CPU/GPU/NPU acceleration; "accelerated (GPU & NPU) pipelines [run] without blocking on the CPU."
5. **Gemini Nano is "Google's most powerful, on-device model,"** delivered to Android via AICore and to Chrome via the Chrome built-in AI APIs.
6. **AI Edge Portal** is a benchmarking surface ("Benchmark Edge AI at scale"), in private preview.
7. **Generative AI is treated as a first-class on-device category** alongside traditional vision/text/audio tasks — there is a distinct "Generative AI tasks" callout.
8. **Pitch is latency, offline, local privacy.** No concrete latency, throughput, or memory numbers are given on the landing page.

## Notable details

- Supported authoring frameworks for LiteRT input: **JAX, Keras, PyTorch, TensorFlow**.
- Supported deployment platforms: **Android, iOS, Web, embedded/microcontrollers**.
- No specific chips (Tensor, Snapdragon, Dimensity, Exynos) are named on this page.
- Tooling sidebar: **Model Explorer** (visualize/debug/benchmark), **Model Maker** (customize MediaPipe Tasks models), **MediaPipe Studio** (try demos), **AI Edge Gallery** (samples on GitHub), **AI Edge Portal** (benchmarking, private preview).
- Adjacent Google surfaces referenced: Android Studio, Chrome DevTools, Google AI Studio, Colab, Firebase Generative AI, JetBrains IDE plugins.

## Contradictions / agreements with other sources

- No prior sources in the wiki to compare against. This is the first ingest.
- **Open question to track:** the page does not mention NNAPI or ML Kit. Whether ML Kit is being subsumed under Google AI Edge or kept as a separate consumer-facing offering is unresolved. Whether NNAPI is formally deprecated (and on what timeline) is also unresolved here.

## Pages updated

New entity pages created from this source:
- [Google AI Edge](../entities/google-ai-edge.md)
- [LiteRT](../entities/litert.md)
- [MediaPipe Tasks](../entities/mediapipe-tasks.md)
- [MediaPipe Framework](../entities/mediapipe-framework.md)
- [Gemini Nano](../entities/gemini-nano.md)
- [AICore](../entities/aicore.md)

Other updates:
- [Overview](../overview.md) — replaced scaffold synthesis with first sourced narrative.
- [Index](../index.md) — added the new entity pages and this source page.
- [Log](../log.md) — appended ingest entry.

Mentioned by name on this source but **no dedicated wiki page** (per the no-stubs rule):
- LiteRT-LM, Model Explorer, AI Edge Portal, Model Maker, MediaPipe Studio, AI Edge Gallery, Google AI Studio, Firebase Generative AI.
