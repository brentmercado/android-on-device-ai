---
title: AI Edge Gallery
type: entity
created: 2026-05-02
updated: 2026-05-02
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2026-05-02-github-google-ai-edge-org.md, sources/2026-05-02-github-google-ai-edge-gallery.md]
tags: [google, android, ios, ai-edge-gallery, samples, play-store, testflight, fallback, cpu-inference, gemma-4]
---

# AI Edge Gallery

A Google sample-app distribution surface for AI Edge / GenAI experiences. Available on **Android (Play Store), iOS (App Store), and direct APK from GitHub Releases**. Android Play Store package: `com.google.ai.edge.gallery`. iOS App Store ID: `6749645337` (per the [May 2026 repo README](../sources/2026-05-02-github-google-ai-edge-gallery.md)).

Plays multiple roles per current sources: (1) a sample/demo showcase tied to the [Google AI Edge](./google-ai-edge.md) GitHub samples; (2) a **fallback testing surface** that runs on-device GenAI models on a CPU implementation when the host device doesn't have [AICore](./aicore.md) and a hardware accelerator; (3) more broadly per the May 2026 README, **a general showcase app for open-source LLMs on mobile** ("the premier destination for running the world's most powerful open-source LLMs on your mobile device") — a wider framing than the wiki's prior CPU-fallback-only reading.

> **iOS distribution evolved (Jan 2026 → May 2026).** The [Jan 2026 LiteRT Universal Framework post](../sources/2026-01-28-litert-universal-framework-blog.md) said iOS distribution was via TestFlight. The [May 2026 repo README](../sources/2026-05-02-github-google-ai-edge-gallery.md) shows iOS now distributed via the Apple App Store at `apps.apple.com/us/app/google-ai-edge-gallery/id6749645337`. Distribution graduated from TestFlight to App Store between the two sources. Exact transition date not pinpointed.

## Origins (Google AI Edge landing page)

The [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md) names AI Edge Gallery as a samples surface, hosted on GitHub at `github.com/google-ai-edge/gallery`. At that point the wiki tracked it as a source-code repo only; the Play Store role wasn't yet established.

## Play Store role (Apr 2026)

The [Apr 2026 Gemma 4 announcement](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) gives AI Edge Gallery a concrete operational role:

> "If your device is not AICore-enabled, you can also test these models via the AI Edge Gallery app."

Implications:

- AI Edge Gallery ships as an installable Android app on Play Store (`com.google.ai.edge.gallery`).
- It runs the same models that AICore-enabled devices run, but via a **CPU implementation** rather than the on-device accelerator pipeline.
- The Apr 2026 source explicitly warns that CPU-implementation performance is "not representative of final production performance."

## Position in the stack

```
Path A (production):  App → ML Kit GenAI APIs → AICore → Gemini Nano (on accelerator)
Path B (fallback):    AI Edge Gallery app → CPU implementation → Gemma/Nano weights
```

Path B is for evaluation only — to let developers without AICore-enabled hardware experiment with the models, knowing the timing and battery characteristics won't match production.

## Repo metadata (May 2026)

Per the [May 2026 repo README](../sources/2026-05-02-github-google-ai-edge-gallery.md):

| Field | Value |
|---|---|
| Full name | `google-ai-edge/gallery` |
| License | **Apache 2.0** |
| Primary language | Kotlin (91.3%) |
| Stars | 22.5k (second-most-popular repo in the [google-ai-edge](./google-ai-edge.md) org, after `mediapipe` at 35k⭐) |
| Forks | 2.2k |
| Default branch | `main` |
| Latest release | **1.0.12** (Apr 24, 2026) |
| Total releases | 20 documented |

**Active release cadence** — 1.0.x is a mature line with multiple point releases.

## Project status

> **"Experimental Beta release"** ([README, May 2026](../sources/2026-05-02-github-google-ai-edge-gallery.md)).

First sourced status label for Gallery.

## Platform support

- **Android 12 and up.**
- **iOS 17 and up.**

First sourced minimum OS versions (per [May 2026 README](../sources/2026-05-02-github-google-ai-edge-gallery.md)).

## Distribution channels (May 2026)

Three channels, per the [May 2026 README](../sources/2026-05-02-github-google-ai-edge-gallery.md):

1. **Google Play Store** — package `com.google.ai.edge.gallery`.
2. **Apple App Store** — App Store ID `6749645337`.
3. **Direct APK from GitHub Releases** — `github.com/google-ai-edge/gallery/releases/latest/`. Provided "for users without Play access." Notable: bypasses Play Store entirely.

## Featured model and use cases

**Featured model: Gemma 4** (per [May 2026 README](../sources/2026-05-02-github-google-ai-edge-gallery.md)). Consistent with the [Apr 2026 Gemma 4 announcement](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)'s framing of Gallery as the testing surface for Gemma 4.

App use cases enumerated:

- **Agent Skills** — tools integration (Wikipedia, maps); modular, URL-loadable skills.
- **AI Chat with Thinking Mode** — multi-turn + step-by-step reasoning visibility (Gemma 4-specific feature).
- **Ask Image** — multimodal object identification.
- **Audio Scribe** — real-time voice transcription and translation.
- **Prompt Lab** — single-turn testing with parameter tuning (temperature, top-k).
- **Mobile Actions** — offline device control via [FunctionGemma 270m](./gemini-nano.md#sourced-gemma-family-members-may-2026) fine-tune.
- **Tiny Garden** — NLP mini-game.
- **Model Management & Benchmark** — download models, load custom, run hardware-specific benchmarks.

## Model loading

Models are **downloaded on demand from Hugging Face**, not bundled with the app. The README's emphasis on Hugging Face deep integration means model discovery and pull happens at runtime via Hugging Face's catalog rather than via Play services, AICore, or any in-app bundling.

Custom model loading is supported.

This resolves the wiki's prior open question on bundled-vs-on-demand model distribution for Gallery.

## Hardware acceleration (May 2026)

The [May 2026 README](../sources/2026-05-02-github-google-ai-edge-gallery.md) names **LiteRT as the runtime** and Google AI Edge APIs as the core framework. **Explicit acceleration details (CPU vs GPU vs NPU support) are not in the README** — it just notes that the in-app Benchmark feature lets users test on their specific hardware.

The [Apr 2026 Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md)'s framing of Gallery as a **CPU-fallback testing surface** for non-AICore devices remains the wiki's only sourced claim on Gallery's hardware path. The May 2026 README doesn't extend or contradict that claim.

## Repo source-tree (top-level)

Per the [May 2026 README extraction](../sources/2026-05-02-github-google-ai-edge-gallery.md):

- `.github/` — workflows.
- `Android/` — Android app source.
- `model_allowlists/` — model validation / allowlist configuration.
- `skills/` — Agent Skills implementations.
- Configuration: `LICENSE`, `README.md`, `model_allowlist.json`.
- Guides: `CONTRIBUTING.md`, `DEVELOPMENT.md`, `Bug_Reporting_Guide.md`, `Function_Calling_Guide.md`.

> **Caveat:** no `iOS/` directory visible in the extracted top-level listing, despite iOS being a published distribution target. The extraction may have missed it, iOS may live in a separate repo, or there's a shared-source arrangement (KMP-style). Worth flagging without making claims.

## Key facts

- **Package (Android):** `com.google.ai.edge.gallery`.
- **App Store ID (iOS):** `6749645337`.
- **GitHub:** `github.com/google-ai-edge/gallery`. 22,477⭐, 2,219 forks, Kotlin (per [May 2026 org page](../sources/2026-05-02-github-google-ai-edge-org.md)).
- **License:** Apache 2.0.
- **Distribution:** Play Store + App Store + direct APK from GitHub Releases.
- **Roles:** open-source-LLM showcase + non-AICore CPU-based testing surface (dual role).
- **Used in the Apr 2026 Gemma 4 preview launch** as the explicit fallback path for developers without AICore-enabled hardware.
- **Hugging Face deep integration** for on-demand model discovery and download.
- **`Function_Calling_Guide.md`** in repo top level — function-calling is a documented Gallery feature path; relationship to MediaPipe's Function Calling task is not sourced.

## Open questions

- ~~**Is the GitHub repo the same code as the Play Store app?**~~ — **partially resolved.** May 2026 README implies the repo IS the source for the published apps (Android in `Android/`; iOS source-tree location uncertain — may be in a separate repo or hidden in the extraction).
- ~~**What models does the Play Store app include? Bundled or on-demand?**~~ — **resolved.** **On-demand from Hugging Face.** Custom model loading also supported.
- **Is the CPU implementation only available via this app**, or can developers integrate the same CPU fallback in their own apps via a Gradle artifact? Not addressed in May 2026 README.
- **Performance comparisons** between AICore and AI Edge Gallery CPU paths — not sourced.
- **Privacy / data model** — does the Gallery app share AICore's PCC isolation, or does it have its own? "100% On-Device" claim in README does not reference PCC.
- **iOS source-tree location** — no `iOS/` directory visible in repo top level. Separate repo? Shared-sources arrangement? Extraction artifact?
- **Function-calling integration** — `Function_Calling_Guide.md` in repo top level. Relationship to [MediaPipe Tasks](./mediapipe-tasks.md)' Function Calling task (status unclear on Android/iOS) not sourced.
- **Exact TestFlight → App Store transition date** for iOS — between Jan 2026 and May 2026, not pinpointed.

## See also
- [AICore](./aicore.md) — the production path the Gallery app provides a fallback for.
- [Google AI Edge](./google-ai-edge.md) — the cross-platform brand whose samples the Gallery showcases.
- [Gemini Nano](./gemini-nano.md) — the production model whose Gemma counterparts the Gallery can run on CPU.
- [Gemma](./gemma.md) — the open-weights model family the Gallery showcases (Gemma 4 is the featured model; FunctionGemma 270m powers Mobile Actions and Tiny Garden features).
- [GenAI APIs](./genai-apis.md) — the production developer API on AICore.

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md) — GitHub samples reference (`github.com/google-ai-edge/gallery`).
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — Play Store app role as CPU fallback for non-AICore devices.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — confirms iOS TestFlight distribution alongside Android Play Store.
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — concrete repo metrics (22.5k⭐, 2.2k forks, Kotlin, May 2026 active).
- [google-ai-edge/gallery GitHub repo (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-gallery.md) — repo README and metadata: Apache 2.0, latest release 1.0.12 (Apr 24 2026); iOS distribution evolved from TestFlight to App Store; min OS versions (Android 12+, iOS 17+); featured model Gemma 4; app use cases; Hugging Face on-demand model loading; FunctionGemma 270m.
