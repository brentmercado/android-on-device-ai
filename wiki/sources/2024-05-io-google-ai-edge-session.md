---
title: Google I/O 2024 — Generative AI on mobile and web with Google AI Edge
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-ai-edge, mediapipe-tasks, pytorch, google-io-2024, may-2024, historical, session]
---

# Google I/O 2024 — Generative AI on mobile and web with Google AI Edge

## Citation

- **Title:** "Generative AI on mobile and web with Google AI Edge"
- **URL:** `https://io.google/2024/explore/18c47ed9-a8f7-4cd5-aec2-80457d839942/`
- **Event:** Google I/O 2024 (held May 2024). Exact session date/time not shown on page.
- **Session type:** Technical session (Intermediate level)
- **Speakers:** Aaron Karp (Senior PM), Cormac Brick (Principal SWE, Core Machine Learning), Sachin Kotwani (Group PM)
- **Fetched:** 2026-05-02 via WebFetch extraction (session card + abstract only; no transcript or slides)
- **Raw snapshot:** [`raw/2024-05-io-google-ai-edge-session.md`](../../raw/2024-05-io-google-ai-edge-session.md)

## TL;DR

Session card from Google I/O 2024 — pre-LiteRT-rename (Sep 2024), pre-AI Edge SDK launch (Oct 2024). **Three genuine wiki-new findings, all historical/timeline anchors:**

1. **"Google AI Edge" brand was active at May 2024 I/O** — pushes the brand's earliest sourced event back from the Sep 2024 LiteRT rename announcement (4 months earlier). The session title positions the brand as already-established, not a debut.
2. **PyTorch-to-TensorFlow Lite converter** announced as "new" at I/O 2024 (unnamed in the abstract). Predates the named-tool framing as `ai-edge-torch` at the Sep 2024 LiteRT rename by ~4 months.
3. **MediaPipe Tasks** positioned as the primary GenAI deployment surface at May 2024 I/O. **22-month evolution** to the Mar 2026 MediaPipe LLM Inference deprecation for Android/iOS.

Three new speaker citations: Aaron Karp / Cormac Brick / Sachin Kotwani. No overlap with the wiki's other named authors. Cormac Brick's affiliation ("Core Machine Learning") is a Google org name — first wiki sourcing.

## Key claims

### Session positioning

- **"Google AI Edge" was already an established brand at May 2024 I/O.** Session title uses the brand without introduction or scare-quotes — implies prior existence and developer familiarity.
- Session pitches three on-device GenAI deployment paths: MediaPipe Tasks API (turnkey), Python authoring API (customization), PyTorch-to-TensorFlow Lite converter (model conversion).

### Speakers

- **Aaron Karp** — Senior Product Manager.
- **Cormac Brick** — Principal Software Engineer, Core Machine Learning. Specific Google org affiliation noted ("Core Machine Learning") — first wiki sourcing of this org name.
- **Sachin Kotwani** — Group Product Manager.

None overlap with the wiki's other tracked authors:
- Sep 2024 LiteRT rename: "Google AI Edge team" (no individual byline)
- May 2025 ML Kit GenAI APIs launch: Caren Chang / Chengji Yan / Taj Darra
- Oct 2024 Gemini Nano experimental access: Taj Darra
- Aug 2025 latest-Gemini-Nano: not in wiki notes
- Jan 2026 LiteRT Universal Framework: Lu Wang / Chintan Parikh / Jingjiang Li / Terry Heo

I/O 2024 speakers represent a different team / role split from the May 2025 launch trio.

### Topics covered

- **MediaPipe Tasks API** — explicitly named as the deployment surface for "popular gen AI models." This is the wiki-tracked entity (then-current at May 2024).
- **Python authoring API** — for "customization and porting" of GenAI models for edge devices. Specific tool name NOT given in the abstract. Could be Model Maker, MediaPipe Studio, or a separate Python tool. Open question.
- **PyTorch-to-TensorFlow Lite converter** — explicitly framed as "new" at this session. Unnamed in the abstract.

### Naming conventions at I/O 2024

- **"TensorFlow Lite"** still the runtime name (consistent with wiki's Sep 2024 rename anchor).
- **"Google AI Edge"** as the brand umbrella (established by May 2024).

### Key announcement

- **PyTorch-to-TensorFlow Lite converter** is the headline new capability. "New support for PyTorch models" called out in the session header.

## Notable details

- **The Google AI Edge brand predates the LiteRT rename by ≥4 months.** The wiki had been treating the brand as event-anchored at Sep 2024 (the rename announcement byline "Google AI Edge team"); this fetch establishes the brand was active and developer-facing by May 2024 I/O. Important for the wiki's narrative — the brand was Google's pre-existing umbrella for cross-platform on-device ML, NOT introduced at the rename.
- **PyTorch-to-TFLite converter timeline:**
  - **May 2024 (I/O):** announced as "new"; unnamed.
  - **Sep 2024 (LiteRT rename):** named as `ai-edge-torch`.
  - **Mar 2026:** characterized as "stable" (vs `litert-torch` "early development") per [MediaPipe LLM Inference page](./2026-03-31-mediapipe-llm-inference.md).
  - **May 2026:** `ai-edge-torch` not visible in the [google-ai-edge org page](./2026-05-02-github-google-ai-edge-org.md)'s 10 visible repos — re-opened question on whether the tool was renamed/merged or lives elsewhere. The May 2024 announcement is the historical anchor.
- **MediaPipe Tasks → MediaPipe LLM Inference deprecation arc:**
  - **May 2024 (I/O):** MediaPipe Tasks pitched as the primary GenAI deployment surface for mobile/web.
  - **Mar 2026:** [MediaPipe LLM Inference deprecated for Android/iOS](./2026-03-31-mediapipe-llm-inference.md); [LiteRT-LM](../entities/litert-lm.md) named successor.
  - **22-month evolution.** Important historical context: the deprecation wasn't a sudden switch — it was a 2-year arc from May 2024 framing to Mar 2026 deprecation event.
- **What's NOT in the abstract** is also informative:
  - **Gemini Nano not named** — referred to generically as "gen AI models." May 2024 was after Pixel 8 Pro shipped with Nano (Dec 2023) but before broad-developer access via the AI Edge SDK (Oct 2024). The session likely used "gen AI models" generically because Nano-specific developer access wasn't announced yet.
  - **AICore not mentioned** in the session abstract.
  - **NNAPI not mentioned** — continues the wiki's "NNAPI absent across all sources" pattern (now 26 sources).
  - **Hardware accelerators not detailed** — no Tensor / Snapdragon / Dimensity SKUs.
- **Session card only** — no video transcript, no slides, no code samples extracted. Future deeper fetches (e.g., a YouTube link to the session recording, or a Google for Developers blog post derived from the session) would be more substantive.
- **Date/time of session not on page** — anchored only to "May 2024" via Google I/O 2024 event date.

## Contradictions / agreements with other sources

- **Refines [Google AI Edge entity page](../entities/google-ai-edge.md)'s** brand-history anchor: previously the brand's first event-anchored evidence was the Sep 2024 LiteRT rename. This pushes the anchor back to May 2024 I/O.
- **Strengthens [MediaPipe Tasks entity page](../entities/mediapipe-tasks.md)'s** narrative arc: the deprecation of MediaPipe LLM Inference for Android/iOS in Mar 2026 was a 22-month evolution from the May 2024 I/O positioning.
- **Refines [LiteRT entity page](../entities/litert.md)'s** PyTorch conversion-tool history: the converter was announced in May 2024 and named `ai-edge-torch` 4 months later at the Sep 2024 LiteRT rename.
- **Agrees with [Sep 2024 LiteRT rename announcement](./2024-09-04-tensorflow-lite-is-now-litert-blog.md)** on the multi-framework framing (PyTorch → TFLite path was real and named).

## Pages updated

- [Google AI Edge](../entities/google-ai-edge.md) — major: brand history anchored to May 2024 I/O (≥4 months before the LiteRT rename).
- [LiteRT](../entities/litert.md) — minor: PyTorch-to-TFLite converter timeline extended (May 2024 announcement → Sep 2024 named `ai-edge-torch`).
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — minor: May 2024 I/O positioning as primary GenAI deployment surface; 22-month arc to Mar 2026 deprecation.

## Quotes

- **Session title (verbatim):** "Generative AI on mobile and web with Google AI Edge"
- **Abstract (verbatim):** "Unlock the secrets of bringing cutting-edge generative AI directly to your users' devices. We'll share how to seamlessly deploy popular gen AI models using the intuitive MediaPipe Tasks API. Plus, you'll discover how to customize and port your own gen AI creations specifically for edge devices using a powerful Python authoring API. Finally, learn how the new PyTorch to TensorFlow Lite converter can open a world of possibilities for on-device ML powered by PyTorch models."
