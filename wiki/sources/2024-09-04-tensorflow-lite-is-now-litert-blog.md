---
title: "TensorFlow Lite is now LiteRT (Google Developers Blog)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.googleblog.com/en/tensorflow-lite-is-now-litert/
fetched: 2026-05-02
publisher: Google Developers Blog (developers.googleblog.com)
publication_date: 2024-09-04
authors: ["Google AI Edge team"]
raw: ../../raw/2024-09-04-tensorflow-lite-is-now-litert-blog.md
tags: [google, litert, tflite, rename, mediapipe, blog-post, historical]
---

# TensorFlow Lite is now LiteRT (Google Developers Blog)

The canonical TFLite → LiteRT rename announcement, published 2024-09-04. Until this ingest, the wiki had the rename event anchored at 2024-09-04 from a dated note on the Google AI Edge landing page but no actual announcement content. This source supplies the **naming origin** ("LiteRT" = "Lite Runtime"), the **explicit migration story** (package update only; code unchanged; `.tflite` format unchanged), and **resolves the Keras-as-authoring open question** (Keras was first-class at rename, demoted/folded in later docs).

## Citation

- **URL:** https://developers.googleblog.com/en/tensorflow-lite-is-now-litert/
- **Publication date:** 2024-09-04
- **Author:** "Google AI Edge team" (no individual byline)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2024-09-04-tensorflow-lite-is-now-litert-blog.md](../../raw/2024-09-04-tensorflow-lite-is-now-litert-blog.md)

## TL;DR

On 2024-09-04 the Google AI Edge team announced that **TensorFlow Lite is now LiteRT** — short for **"Lite Runtime."** The rename signals a multi-framework vision (PyTorch / JAX / Keras / TensorFlow). Migration is package-update-only: existing code keeps working, the `.tflite` file format is unchanged, Play Services consumers need no action. Web/LiteRT.js is not yet in scope at this point — added later. **MediaPipe Tasks is encouraged "for new development (replacing TFLite Tasks)"** — first sourced context for that displacement. **NNAPI is unmentioned** despite the TFLite era's historical tie-in. Future roadmap accurately forecasts the next ~18 months: classic ML + LLMs + diffusion + GPU/NPU acceleration.

## Key claims

1. **"LiteRT" = "Lite Runtime."** Verbatim rationale: reflects "the legacy of TensorFlow Lite, a pioneering 'lite', on-device runtime, plus Google's commitment to supporting today's thriving multi-framework ecosystem."
2. **Authoring frameworks at rename:** **PyTorch, JAX, Keras, TensorFlow.** Four frameworks first-class.
3. **PyTorch conversion tool: `ai-edge-torch`** — first sourced name.
4. **Migration is package-name-only:**
   - Maven / PyPi / Cocoapods consumers: update dependency.
   - Play Services consumers: no action required.
   - Source builders: continue from the TensorFlow repo until late-2024 cutover to the new LiteRT repo.
   - "Aside from package names, you won't have to change any code you've written for now."
5. **`.tflite` file format unchanged.** The rename is naming + namespace, not file format.
6. **Cross-platform at rename:** Android, iOS, embedded. **Web is not mentioned.**
7. **MediaPipe Tasks "encouraged for new development (replacing TFLite Tasks)"** — first sourced acknowledgment of the displacement.
8. **TFLite Model Maker continues at PyPI**; **TensorFlow.js remains independent.** Both carved out of the rename.
9. **Future roadmap forecast:** "improving how you deploy classic ML models, LLMs, and diffusion models with GPU and NPU acceleration across platforms." Accurately predicted the next ~18 months.
10. **Documentation migration:** `tensorflow.org/lite` → `ai.google.dev/edge/litert`.
11. **NNAPI not mentioned.** Continues the cross-source pattern, now across 16 sources.
12. **Authored as "Google AI Edge team"** — no individual byline. First wiki source attributed to a team.

## Notable details

- **GitHub repos** at rename: `github.com/google-ai-edge/litert-samples` (samples) and `github.com/google-ai-edge/litert` (in-progress repo, with full code migration "later this year" = late 2024).

## Contradictions / agreements with other sources

vs. [Google AI Edge landing page](./2026-05-01-google-ai-edge-landing.md):

- **Date confirmed.** Landing page had a dated note "TensorFlow Lite is now LiteRT (Sep 4, 2024)" — this source is the canonical announcement at that date.
- **Authoring frameworks consistent.** Landing page listed JAX, Keras, PyTorch, TensorFlow — same four named here.

vs. [LiteRT overview (Apr 2026)](./2026-04-21-litert-overview.md):

- **Keras-as-authoring question resolved.** Apr 2026 overview lists only PyTorch / TensorFlow / JAX (no Keras). This source confirms Keras was first-class at rename. **Resolution:** Keras was demoted between Sep 2024 and Apr 2026. Most natural reading: Keras-trained models flow through the TensorFlow path (`Keras → SavedModel → .tflite`) and don't need separate listing in current docs. Keras still works; it's just not separately enumerated.
- **Web/LiteRT.js timing.** Sep 2024 announcement lists Android/iOS/embedded only; Apr 2026 overview lists Android/iOS/Web/IoT/desktop. Web/LiteRT.js was added between rename and Apr 2026.
- **`ai-edge-torch` confirmed** — both sources reference it (this source by name; Apr 2026 by GitHub URL).

vs. [LiteRT for Android (Dec 2025)](./2025-12-24-litert-android.md):

- **Migration story aligns.** Dec 2025 page confirms `Interpreter` API kept for backward compatibility (consistent with this Sep 2024 "code unchanged" guarantee).

vs. [Use LiteRT on Android (Apr 2026)](./2026-04-29-android-developer-ai-custom.md):

- **Play Services pattern is consistent.** Sep 2024 already says "Play Services consumers: no change necessary"; Apr 2026 doc fully formalizes the Play-services-distributed runtime model. Same architectural pattern across the timeline.

vs. [MediaPipe Tasks](../entities/mediapipe-tasks.md) wiki entity:

- **Adds historical context.** Sep 2024 announcement says MediaPipe Tasks is "replacing TFLite Tasks" for new development. The wiki had MediaPipe Tasks but no historical displacement context.

## Resolved / partially resolved open questions

- **Naming meaning:** "LiteRT" = "Lite Runtime."
- **Migration mechanics from TFLite:** package update only; code and file format unchanged.
- **Keras authoring framework status:** Keras was first-class at rename (Sep 2024); demoted/folded in later docs (by Apr 2026). Likely flows through TensorFlow's path now.
- **PyTorch conversion tool name:** `ai-edge-torch`.
- **Web (LiteRT.js) timing:** added between Sep 2024 and Apr 2026.
- **MediaPipe Tasks ↔ TFLite Tasks displacement:** sourced — MediaPipe Tasks was positioned as the successor at rename.
- **Documentation URL migration:** `tensorflow.org/lite` → `ai.google.dev/edge/litert`.

## New / refined open questions

- **When exactly was Keras dropped from explicit framework lists?** Sometime between Sep 2024 and Apr 2026. Not pinpointed.
- **When did LiteRT.js / web support land?** Sometime between Sep 2024 and Apr 2026. Not pinpointed.
- **TFLite Model Maker current status** — kept at PyPI per Sep 2024; not addressed in any later wiki source.
- **TensorFlow.js status** — out of LiteRT scope; not addressed elsewhere either.
- **Diffusion model support in LiteRT** — promised at rename, not yet sourced as a delivered feature.

## Pages updated

No new entity pages.

Major update:
- [LiteRT](../entities/litert.md) — added Naming and rename section ("LiteRT" = "Lite Runtime", Sep 2024 announcement); added Migration from TensorFlow Lite section with explicit guidance; refined Keras-as-authoring discussion (first-class at rename, demoted later); added `ai-edge-torch` as the PyTorch conversion tool.

Minor updates:
- [MediaPipe Tasks](../entities/mediapipe-tasks.md) — added historical context: rename announcement positioned MediaPipe Tasks as "replacing TFLite Tasks" for new development.
- [Google AI Edge](../entities/google-ai-edge.md) — added "Google AI Edge team" as bylined author of the rename announcement; documentation migration `tensorflow.org/lite` → `ai.google.dev/edge/litert`.

Other:
- [Overview](../overview.md) — Historical timeline gets canonical 2024-09-04 entry with announcement specifics; Keras-as-authoring open question resolved; Web/LiteRT.js timing refined.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new entity for `ai-edge-torch`** — one mention with one description ("PyTorch conversion").
- **No new entity for TFLite Model Maker** — one mention with one description.
- **No new entity for TensorFlow.js** — out of wiki scope (declared independent at rename).
