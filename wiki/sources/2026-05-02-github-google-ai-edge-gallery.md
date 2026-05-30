---
title: google-ai-edge/gallery GitHub repo
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-ai-edge, ai-edge-gallery, github, kotlin, gemma-4, function-gemma, hugging-face]
---

# google-ai-edge/gallery GitHub repo

## Citation

- **URL:** `https://github.com/google-ai-edge/gallery`
- **Fetched:** 2026-05-02 via WebFetch extraction (not full HTML)
- **Page type:** GitHub repo page (continuously updated)
- **Latest release at fetch:** 1.0.12 (Apr 24, 2026)
- **Raw snapshot:** [`raw/2026-05-02-github-google-ai-edge-gallery.md`](../../raw/2026-05-02-github-google-ai-edge-gallery.md)

## TL;DR

Repo-level deep-dive into the [AI Edge Gallery](../entities/ai-edge-gallery.md) Android+iOS sample app. The README gives the wiki its first substantive content on Gallery's app architecture and use cases. **Apache 2.0**, Kotlin 91.3%, **22.5k⭐**, latest release **1.0.12 (2026-04-24)** of 20 documented releases. **iOS distribution graduated from TestFlight to Apple App Store** between the wiki's Jan 2026 source and this May 2026 fetch. **First sourced minimum OS versions:** Android 12+, iOS 17+. Status: "experimental Beta release." **Featured model: Gemma 4.** **First wiki sourcing of FunctionGemma 270m** — a 270M-parameter action/tool-calling fine-tune used for the app's Mobile Actions and Tiny Garden features. Models load on-demand via Hugging Face integration. Hardware acceleration not detailed in README. Refined Gallery positioning: showcase app for open-source LLMs (broader than the wiki's prior CPU-fallback-only framing).

## Key claims

### Repo metadata

- **Full name:** `google-ai-edge/gallery`
- **License:** Apache 2.0
- **Primary language:** Kotlin (91.3%)
- **Stars:** 22.5k
- **Forks:** 2.2k
- **Default branch:** `main`
- **Latest release:** 1.0.12 (Apr 24, 2026)
- **Total releases:** 20 documented

### Distribution channels (May 2026)

- **Google Play Store:** package `com.google.ai.edge.gallery` (consistent with prior wiki sourcing).
- **Apple App Store:** App Store ID `6749645337` at `apps.apple.com/us/app/google-ai-edge-gallery/id6749645337`. **First sourced App Store ID; iOS distribution evolved from TestFlight (Jan 2026 source) to App Store (May 2026 fetch).**
- **Direct APK from GitHub Releases** at `github.com/google-ai-edge/gallery/releases/latest/` — for users without Play access. **First sourced direct-APK distribution channel.**
- Project Wiki at `github.com/google-ai-edge/gallery/wiki`.

### Platform support

- **Android 12 and up.**
- **iOS 17 and up.**

First sourced minimum OS versions for Gallery.

### Project status

- **"Experimental Beta release"** — first sourced status label. Consistent with the wiki's existing framing of Gallery as an experimental / sample distribution.

### Featured model

- **Gemma 4** — the headline model the gallery showcases. Consistent with the [Apr 2026 Gemma 4 announcement](./2026-04-02-gemma-4-aicore-dev-preview.md)'s framing of Gallery as the CPU-fallback testing surface for Gemma 4.

### Use cases / app features (verbatim from README)

- **Agent Skills** — tools integration (Wikipedia, maps); modular, URL-loadable skills.
- **AI Chat with Thinking Mode** — multi-turn + step-by-step reasoning visibility. **Gemma 4-specific feature** (and beyond).
- **Ask Image** — multimodal object identification and visual analysis.
- **Audio Scribe** — real-time voice transcription and translation.
- **Prompt Lab** — single-turn testing with parameter tuning (temperature, top-k).
- **Mobile Actions** — offline device control via **FunctionGemma 270m** fine-tune.
- **Tiny Garden** — NLP mini-game.
- **Model Management & Benchmark** — download models, load custom, run hardware-specific benchmarks.

### Model loading

- **Hugging Face deep integration** for model discovery and on-demand download. **First sourced confirmation: Gallery models are NOT bundled, they're downloaded on demand from Hugging Face.**
- Custom model loading is supported.

### FunctionGemma 270m

- **270M-parameter Gemma fine-tune** for action / tool-calling tasks.
- Used internally by the Gallery app for Mobile Actions and Tiny Garden.
- **First wiki sourcing of FunctionGemma** as a Gemma family member.

### Repo source-tree (top-level)

- `.github/` — workflows
- `Android/` — Android app source
- `model_allowlists/` — model validation / allowlist
- `skills/` — Agent Skills implementations
- `LICENSE`, `README.md`, `model_allowlist.json`
- Guides: `CONTRIBUTING.md`, `DEVELOPMENT.md`, `Bug_Reporting_Guide.md`, `Function_Calling_Guide.md`

**Caveat:** no `iOS/` directory visible in the top-level extraction, despite iOS being a published distribution target. The extraction may have missed it; iOS may live in a separate repo or use a shared-source arrangement. Don't claim iOS-absence without verification.

### Hardware acceleration

- **Runtime is LiteRT.**
- **Core framework:** Google AI Edge APIs and tools.
- **No explicit CPU/GPU/NPU detail in README** — wiki should not extend Gallery's hardware-path claims beyond what the Apr 2026 Gemma 4 source already gave (CPU implementation, "not representative of final production performance").

## Notable details

- **iOS App Store distribution is significant evolution** from the wiki's prior TestFlight framing. The Jan 2026 source said TestFlight; this May 2026 fetch shows full App Store distribution. Likely transition during Q1-Q2 2026; exact date not sourced. Wiki preserves both claims with their dates.
- **Gallery's positioning is broader than the wiki had it.** The Apr 2026 Gemma 4 source framed Gallery as a CPU-fallback testing surface for non-AICore devices. This README pitches it as "the premier destination for running the world's most powerful open-source LLMs on your mobile device" — a general open-source-LLM showcase. Both roles coexist; the wiki should reflect both.
- **Gallery's app features are app-level capabilities, not wiki domain entities.** Agent Skills, Tiny Garden, Mobile Actions, etc. are showcase features rather than wiki-tracked artifacts. The wiki notes them as evidence of capability range without elevating them to entity pages.
- **`Function_Calling_Guide.md`** in the repo's top level — implies function-calling is a documented Gallery feature path (consistent with the Mobile Actions feature). The wiki's [MediaPipe Tasks](../entities/mediapipe-tasks.md) page tracks Function Calling as a MediaPipe GenAI task with unclear deprecation status; whether Gallery's function-calling integrates with that surface or is independent is not sourced.
- **20 documented releases** — active release cadence. Mature 1.0.x line.
- **Apache 2.0 license** — first sourced for Gallery.

## Contradictions / agreements with other sources

- **Refines [Jan 2026 LiteRT Universal Framework post](./2026-01-28-litert-universal-framework-blog.md)** on iOS distribution: Jan 2026 said TestFlight; May 2026 says App Store. **Distribution evolved between sources.** Wiki preserves both claims with their dates rather than overwriting.
- **Agrees with [Apr 2026 Gemma 4 source](./2026-04-02-gemma-4-aicore-dev-preview.md)** on Gemma 4 as featured model and Gallery's role as a testing surface.
- **Agrees with [Google AI Edge org page (May 2026)](./2026-05-02-github-google-ai-edge-org.md)** on repo metrics (22.5k⭐, Kotlin) — same fetch date so consistent by construction.
- **Adds new Gemma family member:** FunctionGemma 270m, alongside Gemma-2 2B, Gemma-3 / 3 1B / 3n, Gemma 4, EmbeddingGemma. Goes inline on [Gemini Nano](../entities/gemini-nano.md) Gemma family table.

## Pages updated

- [AI Edge Gallery](../entities/ai-edge-gallery.md) — major: Repo metadata section, Distribution channels (with iOS evolution note), Platform support (Android 12+ / iOS 17+), Project status, Featured model, Use cases, Hugging Face on-demand loading, Source-tree caveat. Refined positioning (showcase + CPU fallback).
- [Gemini Nano](../entities/gemini-nano.md) — minor: FunctionGemma 270m added to Gemma family inventory table.

## Quotes

- **Description (verbatim):** "A gallery that showcases on-device ML/GenAI use cases and allows people to try and use models locally."
- **Marketing positioning (verbatim):** "the premier destination for running the world's most powerful open-source LLMs on your mobile device."
- **Project status (verbatim):** "experimental Beta release."
