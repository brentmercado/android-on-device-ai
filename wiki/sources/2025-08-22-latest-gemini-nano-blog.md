---
title: "The latest Gemini Nano with on-device ML Kit GenAI APIs (Android Developers Blog)"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html
fetched: 2026-05-01
publisher: Google (Android Developers Blog)
publication_date: 2025-08-22
authors: ["Caren Chang (Developer Relations Engineer)", "Joanna (Qiong) Huang (Software Engineer)", "Chengji Yan (Software Engineer)"]
raw: ../../raw/2025-08-22-latest-gemini-nano-blog.md
tags: [google, android, gemini-nano, nano-v3, ml-kit, genai-apis, pixel-10, lora, blog-post, historical]
---

# The latest Gemini Nano with on-device ML Kit GenAI APIs (Android Developers Blog)

The bridge source between the Oct 2024 launch and the May 2026 current docs. Announces **nano-v3** on Pixel 10, gives the first concrete throughput numbers, and confirms the **LoRA adapter architecture**. Notably **silent on AI Edge SDK** while consistently using "ML Kit GenAI APIs" — strong but not declarative evidence for the silent-rename hypothesis.

## Citation

- **URL:** https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html
- **Publication date:** 2025-08-22
- **Authors:** Caren Chang (DevRel), Joanna (Qiong) Huang (SWE), Chengji Yan (SWE)
- **Fetched:** 2026-05-01
- **Snapshot:** [raw/2025-08-22-latest-gemini-nano-blog.md](../../raw/2025-08-22-latest-gemini-nano-blog.md)

## TL;DR

On Pixel 10 launch day (2025-08-22) Google shipped **Gemini nano-v3** — a substantially faster model: ~84% throughput gain vs nano-v2 on Pixel 10 Pro (510 → 940 tok/s text and image-to-text prefix), with image encoding 25% faster (0.8 → 0.6 s). Pixel 9 Pro stays on nano-v2. Multimodal-for-developers is confirmed (image-to-text is benchmarked, image description is named). The post mentions **ML Kit GenAI APIs** and **GenAI APIs** throughout and **never says "AI Edge SDK"** — the consistent terminology shift between Oct 2024 and Aug 2025 is the strongest evidence so far that the AI Edge SDK was silently renamed/repositioned into ML Kit GenAI APIs. **LoRA adapters** are publicly confirmed as part of the per-API quality story. Still Pixel-exclusive.

## Key claims

1. **Gemini nano-v3 launched on 2025-08-22** as part of the Pixel 10 launch. **Pixel 10 series ships with nano-v3.**
2. **Pixel 9 Pro retains nano-v2.** No source confirms whether older Pixels (Pixel 8, Pixel 8 Pro) ever got developer access to Nano.
3. **Throughput numbers (first concrete in the wiki):**
   - nano-v2 on Pixel 9 Pro: 510 tok/s text-to-text and image-to-text prefix; 0.8 s image encoding.
   - nano-v2 on Pixel 10 Pro (benchmarking only): 610 tok/s; 0.7 s.
   - nano-v3 on Pixel 10 Pro: 940 tok/s; 0.6 s.
4. **Multimodal Gemini Nano confirmed for developer use** by 2025-08-22 — image-to-text is benchmarked; Image Description is named as a capability.
5. **APIs named as available:** Summarization, Proofreading, Rewriting, Image Description. **Prompt API and Speech Recognition are not mentioned in this post** despite appearing in the current (May 2026) docs.
6. **LoRA adapters are part of the architecture:** "deployed on top of the Gemini Nano base model" to maintain consistent quality across versions. Strong implication this is **Google-internal per-API task adaptation**, not a developer-facing fine-tuning surface.
7. **Version naming convention shifted** from "Nano N" (Oct 2024 post: "Nano 1," "Nano 2") to "nano-vN" (this post: "nano-v2," "nano-v3"). Same versions, different formatting.
8. **No mention of "AI Edge SDK"** anywhere in the post.
9. **No mention of "AICore"** by name anywhere in the post.
10. **No Gradle coordinates, no code, no API surface** — defers to `developers.google.com/ml-kit/genai` and the GitHub samples repos.
11. **Sample repos:**
    - GenAI API Catalog: `github.com/android/ai-samples/tree/main/ai-catalog/samples`
    - ML Kit GenAI APIs quickstart: `github.com/googlesamples/mlkit/tree/master/android/genai`

## Notable details

- Pixel 10 launch blog cited: `blog.google/products/pixel/tensor-g5-pixel-10/` — implies a Tensor G5 chip on Pixel 10. Not yet ingested.
- Outbound link to a **May 2025 blog post**: `android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html` — same post the Android dev landing page cites as the Envision case study. **Likely the post that introduced "ML Kit GenAI APIs" by name** and a high-priority next-source candidate for confirming the AI Edge SDK rename.

## Contradictions / agreements with other sources

vs. [Oct 2024 launch post](./2024-10-01-gemini-nano-experimental-access-blog.md):

- **Devices expanded.** Oct 2024: Pixel 9 series only. Aug 2025: Pixel 10 launches with nano-v3; Pixel 9 Pro stays on nano-v2. **Confirmed device-list expansion.**
- **Modality expanded.** Oct 2024: text-to-text only for developers. Aug 2025: image-to-text benchmarked; Image Description named. Multimodal-for-developers confirmed; the cutover date isn't sourced but happened sometime in those ~10 months.
- **Naming evolved.** Oct 2024: "Nano 2." Aug 2025: "nano-v2." Same model, different formatting.
- **SDK naming silently shifted.** Oct 2024: AI Edge SDK with `com.google.ai.edge.aicore:aicore` Gradle artifact, `generativeModel.generateContent()` API. Aug 2025: ML Kit GenAI APIs throughout, no AI Edge SDK mention, no Gradle coords. **Strong but circumstantial evidence for silent rename.**

vs. current sources (May 2026):

- **API catalog discrepancy.** Aug 2025 names four APIs (Summarization, Proofreading, Rewriting, Image Description); current docs list six (also Prompt and Speech Recognition). Possible reading: Prompt and Speech Recognition were added between Aug 2025 and May 2026, or existed in Aug 2025 but weren't highlighted, or were under a different surface.
- **Throughput numbers.** Current docs are silent on throughput. Aug 2025 source provides the only concrete numbers in the wiki.

## Resolved / partially resolved open questions

- **AI Edge SDK ↔ GenAI APIs in ML Kit lineage** — **partially resolved.** Aug 2025 source uses "ML Kit GenAI APIs" exclusively and never mentions AI Edge SDK. Combined with Oct 2024's exclusive use of "AI Edge SDK," the pattern strongly implies a silent rename. Hypothesis (A) — rename + reposition — is the most consistent reading. Not declarative confirmation; flagged on relevant pages as "increasingly likely (A)."
- **Multimodal-for-developers cutover** — partially resolved. Confirmed multimodal exists by Aug 2025; exact transition date unknown.
- **First concrete throughput numbers** in the wiki for any on-device LLM.

## New open questions seeded

- **Tensor G5 chip** (Pixel 10) — first chip name in the wiki, sourced indirectly via the Pixel 10 launch link. Worth a future-source ingest.
- **Pixel 8 / Pixel 8 Pro developer access** to Nano — never sourced. Did developer access ever reach those devices?
- **Why are Prompt and Speech Recognition absent from the Aug 2025 API list?** Added later? Different surface? Just not highlighted?
- **LoRA adapter mechanics** — is this developer-facing or Google-internal-only?
- **What did the May 2025 blog post say?** It's likely the canonical "renaming AI Edge SDK to ML Kit GenAI APIs" announcement.

## Pages updated

No new entity pages. Pixel 10 / Tensor G5 / nano-v3 are concrete things but per no-stubs they live as inline updates on existing pages (and the Pixel 10 launch blog could be a future source for chip details).

Major updates to existing entity pages:
- [Gemini Nano](../entities/gemini-nano.md) — extended Versions section with nano-v3, throughput benchmark table, version-naming convention shift, multimodal-for-developers confirmation by Aug 2025; added Pixel 10 to device list with Pixel 9 Pro on nano-v2.
- [GenAI APIs](../entities/genai-apis.md) — added LoRA-adapter architecture detail; partial-resolution note on the lineage question; added Aug 2025 source citation.
- [AI Edge SDK](../entities/ai-edge-sdk.md) — partial-resolution note: by Aug 2025 the AI Edge SDK name no longer appears in Google's announcements, strengthening hypothesis (A).
- [AICore](../entities/aicore.md) — added Pixel 10 to the device chronology.

Other:
- [Overview](../overview.md) — extended Historical timeline with 2025-08-22 entry; refreshed Confirmed list with throughput numbers, nano-v3, Pixel 10; updated lineage open question with the partial-resolution note.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: no separate page for nano-v3 (lives on Gemini Nano), no separate page for Pixel 10 / Tensor G5 (one indirect mention), no LoRA concept page (the source describes the architecture role but not the technique).
