---
title: "On-device GenAI APIs as part of ML Kit help you easily build with Gemini Nano (Android Developers Blog)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html
fetched: 2026-05-02
publisher: Google (Android Developers Blog)
publication_date: 2025-05-20
authors: ["Caren Chang (Developer Relations Engineer)", "Chengji Yan (Software Engineer)", "Taj Darra (Product Manager)"]
raw: ../../raw/2025-05-20-on-device-genai-apis-blog.md
tags: [google, android, ml-kit, genai-apis, gemini-nano, lora, launch-announcement, blog-post]
---

# On-device GenAI APIs as part of ML Kit (Android Developers Blog, May 2025)

The **public launch announcement** of the ML Kit GenAI APIs brand. Confirms the four feature-specific APIs (Summarization, Proofreading, Rewriting, Image Description), gives the first sourced output-decode speed and per-API benchmark scores, and back-dates multi-chip-vendor support (MediaTek/Qualcomm/Google) from the wiki's prior Apr 2026 anchor to **2025-05** — ~11 months earlier. **Confirms the AI Edge SDK rename was silent across all sources** — no migration language even at the public announcement level.

## Citation

- **URL:** https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html
- **Publication date:** 2025-05-20
- **Authors:** Caren Chang (DevRel), Chengji Yan (SWE), Taj Darra (PM)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2025-05-20-on-device-genai-apis-blog.md](../../raw/2025-05-20-on-device-genai-apis-blog.md)

## TL;DR

Google announced the **ML Kit GenAI APIs brand** on **2025-05-20** — six days after the artifacts shipped (2025-05-14 per release notes). Four APIs at launch: Summarization, Proofreading, Rewriting, Image Description (all powered by Gemini Nano + per-API LoRA adapters). Devices supported "MediaTek Dimensity, Qualcomm Snapdragon, and Google Tensor platforms" — multi-vendor from day one. Pixel 9 Pro benchmarks: 510 tok/s prefix, **11 tok/s decode**, 0.8 s image encoding. LoRA quality boost over base Nano: **+5 to +15 pp** depending on task. Safety-aware LoRA fine-tuning. Multi-stakeholder evaluation (LLM + statistical + human raters). **No mention of AI Edge SDK or `com.google.ai.edge.aicore` artifact.** The rename was silent.

## Key claims

1. **Four APIs launch (2025-05-20 announcement; 2025-05-14 artifact ship):** Summarization, Proofreading, Rewriting, Image Description, all as `com.google.mlkit:genai-*:1.0.0-beta1`.
2. **Chip-vendor support at launch:** "MediaTek Dimensity, Qualcomm Snapdragon, and Google Tensor platforms through AICore." First sourced multi-vendor confirmation in the wiki — earlier than the Apr 2026 anchor by ~11 months.
3. **Pixel 9 Pro performance:** text-to-text 510 tok/s prefill, **11 tok/s decode**; image-to-text 510 tok/s prefill + 0.8 s image encoding.
4. **LoRA quality boost over base Nano** (English, "out-of-box quality"):
   - Summarization: 77.2 → 92.1 (+14.9 pp)
   - Proofreading: 84.3 → 90.2 (+5.9 pp)
   - Rewriting: 79.5 → 84.1 (+4.6 pp)
   - Image Description: 86.9 → 92.3 (+5.4 pp)
   - "5–15 percentage points" range claim across the post.
5. **Per-API input limits at launch:**
   - Summarization: <4,000 tokens (~3,000 English words).
   - Proofreading: <256 tokens.
   - Rewriting: <256 tokens.
   - Image Description: not specified.
6. **Safety-aware LoRA fine-tuning** — safety baked into per-API adapters during training, not only at runtime classifiers.
7. **Evaluation pipeline:** "LLM raters, statistical metrics, and human raters" — multi-stakeholder.
8. **Class hierarchy:** `Summarization.getClient(SummarizerOptions)` returning `Summarizer`. Methods: `checkFeatureStatus()`, `downloadFeature(DownloadCallback)`, `runInference(SummarizationRequest)`. `FeatureStatus` enum: `UNAVAILABLE`, `DOWNLOADABLE`, `DOWNLOADING`, `AVAILABLE`. Same class hierarchy as the Apr 2026 Summarization page.
9. **Privacy framing:** "Input, inference, and output data is processed locally." "No additional cost incurred for each API call."
10. **Envision case study:** accessibility app for visually impaired users; uses Summarization to condense scanned documents.
11. **No mention of AI Edge SDK, `com.google.ai.edge.aicore` artifact, or any rename language.** Rename was silent.
12. **No mention of Prompt API or Speech Recognition.** Both came later (Prompt Oct 2025; SR Jan 2026).

## Notable details

- **Author overlap with prior sources.** Caren Chang appeared in Aug 2025 (DevRel) and Apr 2026 Gemma 4 (DevRel). Chengji Yan appeared in Aug 2025 (SWE). Taj Darra was sole author of Oct 2024 launch (PM). The May 2025 launch unifies authorship from both prior eras.
- **Date asymmetry**: artifact release 2025-05-14 / public announcement 2025-05-20.
- **Quality scoring rubric** (the 0–100 numbers) is not specified — implied 0–100 quality grade, methodology hinted at by the multi-rater evaluation pipeline. Worth flagging that the rubric is opaque.
- **Sample repos** unchanged from later sources: `github.com/android/ai-samples/tree/main/ai-catalog/samples` and `github.com/googlesamples/mlkit/tree/master/android/genai`.

## Contradictions / agreements with other sources

vs. [ML Kit release notes](./2026-05-02-ml-kit-release-notes.md):
- **Agreement on launch contents** — same four APIs, same Beta status (implicit), same Gradle namespace pattern.
- **Date refinement:** release notes have artifact date 2025-05-14; this blog post is dated 2025-05-20. Both are correct; they describe different events (artifact ship vs public announcement).

vs. [Aug 2025 update post](./2025-08-22-latest-gemini-nano-blog.md):
- **Authors overlap** — Caren Chang and Chengji Yan are co-authors on both. Continuity in the team.
- **Throughput numbers consistent** — Pixel 9 Pro 510 tok/s prefix shows up on both posts.
- **Aug 2025 post highlighted only the four APIs introduced here.** Confirms the highlight list was the full catalog at the time.

vs. [Apr 2026 Gemma 4 announcement](./2026-04-02-gemma-4-aicore-dev-preview.md):
- **Chip-vendor support back-dated.** Apr 2026 source named MediaTek/Qualcomm/Google as accelerator vendors. **This source pushes the multi-vendor confirmation back to May 2025** — same vendor list.
- **No conflict on Gemini Nano 4 forecast** — May 2025 source predates Gemma 4 announcement; doesn't mention it.

vs. [Apr 2026 Summarization API page](./2026-04-30-ml-kit-genai-summarization-android.md):
- **Class hierarchy is identical.** `Summarization.getClient(SummarizerOptions)` → `Summarizer`. Same `FeatureStatus` enum. Same method names. Confirms ~12 months of API stability.
- **Summarization input limit (4,000 tokens) consistent.**

vs. [Oct 2024 launch post](./2024-10-01-gemini-nano-experimental-access-blog.md):
- **No reference to the Oct 2024 launch or AI Edge SDK.** Despite Taj Darra being co-author of both, no narrative continuity is drawn. Confirms the silent rename pattern.

## Resolved / partially resolved open questions

- **Multi-chip-vendor support for the GenAI APIs** — confirmed as of May 2025 launch (not Apr 2026 as wiki had).
- **First sourced output-decode speed** — 11 tok/s on Pixel 9 Pro for text-to-text.
- **Per-API quality scores from LoRA adapters** — sourced numbers (5–15 pp range).
- **Per-API input limits for Proofreading/Rewriting** — <256 tokens.
- **Safety-aware LoRA fine-tuning** — explicit confirmation of safety baked into adapters.
- **AI Edge SDK rename was silent at all sourced layers** — release notes, docs, public announcement. Confirmed across the entire timeline.

## New / refined open questions

- **Quality-score rubric scale** — what does "92.1" mean exactly? 0–100 quality grade, but ground-truth methodology not detailed.
- **Image Description input limits** — not specified.
- **`com.google.ai.edge.aicore:aicore` artifact status** — still no source addresses. Plausibly deprecated when `genai-prompt` migrated Oct 2025; not declared.
- **Evaluation rubric details** — multi-rater (LLM + statistical + human) is sourced; specific metrics, prompts, or scoring procedures are not.

## Pages updated

No new entity pages.

Major updates:
- [GenAI APIs](../entities/genai-apis.md) — May 2025 launch announcement details: refined timeline (artifact 2025-05-14 vs announcement 2025-05-20); per-API benchmark scores (LoRA quality boost table); per-API input limits (Proofreading/Rewriting <256 tokens); safety-aware LoRA fine-tuning; multi-stakeholder evaluation pipeline.
- [Gemini Nano](../entities/gemini-nano.md) — first sourced output decode speed (11 tok/s on Pixel 9 Pro, 2025-05-20); chip-vendor confirmation back-dated to May 2025.
- [AICore](../entities/aicore.md) — chip vendors confirmed since May 2025 (not first sourced in Apr 2026).

Minor updates:
- [Summarization API](../entities/summarization-api.md) — launch-date precision (artifact May 14 / announcement May 20); base-vs-LoRA score (77.2 → 92.1 = +14.9 pp).
- [Prompt API](../entities/prompt-api.md) — confirmed Prompt API was NOT in May 2025 launch.
- [AI Edge SDK](../entities/ai-edge-sdk.md) — silent-rename pattern reinforced; no migration language even at the public announcement level.

Other:
- [Overview](../overview.md) — refined Historical timeline with announcement vs artifact dates; chip-vendor date back-corrected; LoRA quality numbers added.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new pages for Envision** — three mentions across sources but still no per-app depth. Inline content.
- **No new pages for the authors.** Wiki doesn't track people as entities.
- **No new pages for chip vendors.** Multiple inline mentions; awaiting a depth source on Qualcomm QNN or MediaTek NeuroPilot.
