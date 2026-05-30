---
title: Log
type: log
created: 2026-05-01
updated: 2026-05-02
---

# Log

Append-only history. Each entry starts with `## [YYYY-MM-DD] <op> | <subject>` so it's grep-able:

```
grep "^## \[" wiki/log.md | tail -10
```

Operations: `ingest`, `query`, `lint`, `schema`, `note`.

---

## [2026-05-01] schema | wiki initialized

Created the three-layer structure (`CLAUDE.md`, `raw/`, `wiki/`). Seeded `index.md`, `log.md`, `overview.md`, and empty page-type subdirectories (`entities/`, `concepts/`, `sources/`, `topics/`). No sources ingested yet.

## [2026-05-01] schema | added no-stubs rule

Added a "No stubs" rule to CLAUDE.md under Operating notes. Names mentioned in passing become inline plain-text mentions on parent pages (with a one-clause hedge), not stub pages. Wiki accuracy is the load-bearing virtue; stubs are citation hazards because they imply backing they don't have. Triggered by the first ingest, where LiteRT-LM, Model Explorer, AI Edge Portal etc. were named but undescribed by the source.

## [2026-05-01] ingest | Google AI Edge landing page

URL: https://ai.google.dev/edge. Fetched via WebFetch (extraction summary, not full HTML). Snapshot saved to `raw/2026-05-01-google-ai-edge-landing.md`. Source page filed at `wiki/sources/2026-05-01-google-ai-edge-landing.md`.

Created 6 entity pages: Google AI Edge, LiteRT, MediaPipe Tasks, MediaPipe Framework, Gemini Nano, AICore. Replaced the scaffold `overview.md` with the first sourced synthesis; updated `index.md`. Per the no-stubs rule, LiteRT-LM, Model Explorer, AI Edge Portal, Model Maker, MediaPipe Studio, AI Edge Gallery are mentioned by name on parent pages but have no dedicated pages yet.

Notable claim: TensorFlow Lite was renamed to LiteRT on **2024-09-04** — flagged as the structural fact older docs and third-party material won't reflect.

Open questions seeded across pages: ML Kit/NNAPI status (unmentioned on landing page), what LiteRT-LM is, how an Android app actually calls Gemini Nano, which devices ship AICore, where LiteRT meets vendor NPU SDKs.

## [2026-05-01] ingest | Android developer AI landing page

URL: https://developer.android.com/ai. Fetched via WebFetch (extraction summary, not full HTML). Snapshot saved to `raw/2026-05-01-android-developer-ai-landing.md`. Source page filed at `wiki/sources/2026-05-01-android-developer-ai-landing.md`.

Created 8 entity pages: ML Kit, GenAI APIs, Firebase AI, Gemini Pro, Gemini Flash, Imagen, Play for On-Device AI, Gemini in Android Studio.

Updated 4 existing entity pages with corrections and new info:
- **Gemini Nano** — added multimodality (text + image understanding), four shipped use cases, corrected the API path (canonical call site is GenAI APIs in ML Kit, not AICore directly).
- **AICore** — reframed as platform substrate, not a developer-facing API. Flagged its absence from the official Android AI landing page as significant.
- **LiteRT** — added the "more control / custom models" framing as the lower tier under ML Kit on Android, plus the Play for On-Device AI distribution path.
- **Google AI Edge** — resolved the ML Kit open question. ML Kit is alive and lives on a separate documentation surface (`developers.google.com/ml-kit`).

Replaced the overview synthesis with the three-path Android AI portfolio framing (on-device turnkey via ML Kit GenAI APIs, on-device custom via LiteRT, cloud via Firebase AI). Refreshed `index.md` with all 14 entity pages.

**Key contradictions/corrections from prior wiki state:**
1. AICore is *not* a developer-facing API on the Android dev landing page; the developer call site is GenAI APIs in ML Kit. Corrected on AICore, Gemini Nano, and overview pages.
2. ML Kit is alive and central, contradicting any inference from the AI Edge landing page that it was being subsumed.
3. "Firebase AI" is the current name (rebrand of "Firebase Vertex AI" / "Vertex AI in Firebase") — flagged as not yet sourced beyond this single page's usage.

**Naming hazard surfaced:** "Nano Banana" is a Gemini Flash *cloud* image-generation capability, **not** related to Gemini Nano. Documented on Gemini Flash and Gemini Nano pages.

**Open questions still standing:** NNAPI status (unmentioned on either Google landing page so far), LiteRT-LM identity, Gemini Nano device requirements, vendor NPU SDK integration with LiteRT, GenAI APIs catalog beyond summarization.

**Per no-stubs rule, no pages created for:** Nano Banana, Google AI Studio, the four case-study blog posts (mentioned inline only).

## [2026-05-01] ingest | Android developer Gemini Nano deep-dive page

URL: https://developer.android.com/ai/gemini-nano. Fetched via WebFetch. Snapshot at `raw/2026-05-01-android-developer-gemini-nano.md`. Source page at `wiki/sources/2026-05-01-android-developer-gemini-nano.md`.

Created 2 entity pages introducing the on-device privacy architecture:
- **Private Compute Core (PCC)** — architectural principles framework; arxiv `2209.10317` (Google, 2022).
- **Private Compute Services (PCS)** — open-source companion APK at `github.com/google/private-compute-services` that brokers AICore's internet access.

Major updates to 5 existing entity pages:
- **Gemini Nano** — confirmed all three input modalities (text/image/audio in, text out); characterized as hosted-inside-AICore; distribution via PCS; safety-responsibility statement.
- **AICore** — proper system-service characterization, PCC principles (Restricted Package Binding, Indirect Internet Access), request-isolation guarantees, "manages AI foundation models" (plural) framing.
- **GenAI APIs** — major expansion: full six-API catalog (Prompt, Summarization, Proofreading, Rewriting, Image Description, Speech Recognition) with one-paragraph descriptions; ML Kit GenAI Additional ToS reference.
- **Play for On-Device AI** — confirmed scoped to app-specific custom models; **not** the path for Nano (Nano is AICore-managed).
- **ML Kit** — added GenAI Additional ToS reference; confirmed GenAI APIs are built on AICore.

Added on-device privacy-architecture section to `overview.md`. Refreshed `index.md` (now 16 entities, 3 sources).

**Resolved open questions from prior wiki state:**
1. **GenAI APIs catalog** — fully enumerated (six APIs).
2. **Gemini Nano modalities** — confirmed multimodal across all three input modalities.
3. **AICore distribution mechanism** — system service modifiable only via OTA; downloads route through PCS.
4. **AICore privacy/permissions model** — PCC principles, request isolation, no input/output storage.
5. **Play for On-Device AI scope** — app-specific custom models, not platform foundation models.

**New open questions seeded:**
- LoRA on Nano (referenced once in an architecture diagram, unexplained).
- "Other foundation models" plural in AICore — what's planned?
- AICore as Mainline module vs system image — OTA-only is consistent with both.

**Per no-stubs rule, no individual pages for the six GenAI APIs** (each had only a one-sentence description). They live as sub-sections on `genai-apis.md` until per-API ML Kit doc sources arrive. Two referenced blog posts (Dec 2023 launch; Oct 2024 privacy & safety) and the PCC arxiv paper are not yet ingested as their own sources.

## [2026-05-01] ingest | ML Kit GenAI AICore Developer Preview

URL: https://developers.google.com/ml-kit/genai/aicore-dev-preview. Page-reported "last updated" 2026-04-30 — freshest source so far. Snapshot at `raw/2026-05-01-aicore-dev-preview.md`. Source page at `wiki/sources/2026-05-01-aicore-dev-preview.md`.

**Headline of this ingest is a contradiction**, not a new entity. The prior [Gemini Nano dev page](sources/2026-05-01-android-developer-gemini-nano.md) said AICore is modifiable "only via a full Android OTA" under PCC's Restricted Package Binding. This source describes AICore as a Play Store app (`com.google.android.aicore`, "Android AICore (Beta)") with an opt-in Play Store testing program. Both claims are now in the wiki with citations; neither was overwritten. Three reconciliation hypotheses (channel split, Mainline module, doc imprecision) are documented on the [AICore page](entities/aicore.md) under a top-of-page callout.

Created 1 new entity page:
- **AICore Developer Preview** — the preview program (Google Group enrollment, Play Store testing, Beta app, model picker, enrollment flow).

Major updates to 3 existing entity pages:
- **AICore** — added top-of-page reconciliation callout with both source citations and the three hypotheses; added Play Store distribution facts, model picker UI, app-surface details, runtime quota model.
- **Gemini Nano** — added Versions section (preview/stable concurrency confirmed); added Operational characteristics section (~1 min first inference, Wi-Fi download requirement); refreshed open questions.
- **GenAI APIs** — expanded Prompt API sub-section with developer-preview channel, runtime quota model, model-selection page reference, per-API device list reference.

**Resolved open questions:**
- Nano versioning exists (preview vs. stable concurrent builds confirmed; specific identifiers still unknown).
- First-inference latency: ~1 minute (first concrete number in the wiki).
- Quota model: runtime-enforced, BUSY error, Pixel-only developer bypass.
- AICore has a user-facing app surface (Settings, model picker), not just a headless service.

**New/refined open questions:**
- AICore production-channel distribution mechanism (the headline contradiction).
- Concrete production rate-limit numbers (BUSY exists; rates not published).
- Whether other GenAI APIs have analogous preview channels.
- Specific Nano version identifiers.

**Per no-stubs rule:** no separate Prompt API page (this source is about the preview program, not the Prompt API itself; that page will be born when `/ml-kit/genai/prompt/android/select-model` is ingested). No separate "Android AICore (Beta)" page — it's a channel of the same AICore entity.

**Next-source priority shifted:** `/ai/aicore` documentation page is now the highest-priority next source, because it would likely settle the distribution-mechanism contradiction.

## [2026-05-01] ingest | Gemini Nano experimental access (Android Developers Blog, 2024-10-01)

URL: https://android-developers.googleblog.com/2024/10/gemini-nano-experimental-access-available-on-android.html. **Publication-dated 2024-10-01** (older source — first historical anchor for the wiki). Author: Taj Darra (PM). Snapshot at `raw/2024-10-01-gemini-nano-experimental-access-blog.md`. Source page at `wiki/sources/2024-10-01-gemini-nano-experimental-access-blog.md`.

Created 1 new entity page:
- **AI Edge SDK** — the developer SDK as named at the Oct 2024 launch. Distinct package (`com.google.ai.edge.aicore`) and Gradle artifact (`com.google.ai.edge.aicore:aicore:0.0.1-exp01`) from anything in current ML Kit GenAI APIs docs. Page records the historical state and flags the open question of identity vs current GenAI APIs.

Major updates to 4 existing entity pages:
- **Gemini Nano** — added Nano 1 vs Nano 2 benchmark table (MMLU 46→56, MATH 14→23, paraphrasing 44→90, smart reply 44→82); "nearly twice the size" claim; arxiv `2312.11805` reference; Pixel 9 series confirmed as first developer-supported device (Oct 2024) with Pixel 8 Pro Google-internal-use context.
- **AICore** — added historical note: at Oct 2024 launch, the developer SDK was AI Edge SDK; Pixel 9 was launch device; AICore itself is the consistent term across both eras.
- **GenAI APIs** — added History sub-section with the AI Edge SDK lineage and the three reconciliation hypotheses.
- **AICore Developer Preview** — clarified at top of page that today's enrollment flow is for **pre-release Nano builds**, distinct from the Oct 2024 broad-developer launch (which had no enrollment).

**Resolved open questions:**
- Specific Nano version numbers — Nano 1 and Nano 2 confirmed (with public benchmark gaps).
- First sourced developer-supported device — Pixel 9 series at Oct 2024 launch.
- First concrete code samples in the wiki — Kotlin Coroutine-based `generativeModel.generateContent()`.

**New / refined open questions:**
- **AI Edge SDK ↔ GenAI APIs in ML Kit identity** — three reconciliation hypotheses recorded; no source equates them.
- Current Nano version mapping (preview/stable channels ↔ named versions like Nano 2/3).
- Multimodal-for-developers cutover date.
- Pixel 8 Pro retroactive developer support timing.

**Per no-stubs rule:** Nano 1 and Nano 2 live as a Versions section on the Gemini Nano page, not as separate entity pages (no per-version device, release-date, or distribution detail to back individual pages). The arxiv paper `2312.11805` and the GitHub samples repo `github.com/android/ai-samples` are mentioned inline but not yet ingested as their own sources. Taj Darra (the named author) gets no page — one byline isn't enough biographical content.

**On the AICore distribution contradiction:** unchanged. The Oct 2024 post is neutral on whether AICore ships via OTA or Play Store; doesn't help resolve. Reconciliation callout on AICore page stays in force.

**Wiki gains its first historical anchor.** All prior sources were current-state snapshots; this one is publication-dated 2024-10-01, which lets the overview's new "Historical timeline" section pin events to a real timeline (Recorder Aug 2024, TalkBack Sep 2024, LiteRT rename Sep 4 2024, dev experimental access Oct 1 2024, etc.).

## [2026-05-01] ingest | The latest Gemini Nano with on-device ML Kit GenAI APIs (Android Developers Blog, 2025-08-22)

URL: https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html. Publication-dated **2025-08-22**. Authors: Caren Chang (DevRel), Joanna (Qiong) Huang (SWE), Chengji Yan (SWE) — first multi-author source. Snapshot at `raw/2025-08-22-latest-gemini-nano-blog.md`. Source page at `wiki/sources/2025-08-22-latest-gemini-nano-blog.md`.

This is the **bridge source** between Oct 2024 and the May 2026 current docs. No new entity pages — but four major updates and substantial timeline progress.

Major updates to 4 existing entity pages:
- **Gemini Nano** — extended Versions section: Nano N → nano-vN naming convention shift; nano-v3 launched on Pixel 10 on 2025-08-22; throughput benchmark table (510 → 940 tok/s nano-v2 → nano-v3 on Pixel 10 Pro); image encoding 0.8 → 0.6 s; multimodal-for-developers confirmed by Aug 2025; sourced device table now spans Pixel 8 Pro through Pixel 10 series.
- **GenAI APIs** — added the **per-API LoRA adapter architecture detail** (Google-internal task adaptation, deployed on top of base Nano); added partial-resolution observation to History sub-section.
- **AI Edge SDK** — partial-resolution note: by Aug 2025 the "AI Edge SDK" name no longer appears in Google's announcements; consistent ML Kit GenAI APIs terminology shift across sources strengthens hypothesis (A) — silent rename — without declaratively confirming.
- **AICore** — added Pixel 10 / nano-v3 to the device chronology; noted that Aug 2025 source doesn't mention AICore by name (consistent with substrate framing).

Updates to overview: extended Historical timeline with 2025-05 (probable May 2025 ML Kit GenAI APIs introduction blog) and 2025-08-22 (nano-v3 + Pixel 10) entries; refreshed Confirmed list with throughput numbers, version-naming convention shift, sourced device list, per-API LoRA adapters; refined open questions; reordered next-source priorities (May 2025 blog post now top priority for full lineage resolution).

**Resolved open questions (in part):**
- **Multimodal-for-developers** — confirmed exists by Aug 2025 (image-to-text benchmarked, Image Description named).
- **First throughput numbers** — wiki now has concrete latency data points for nano-v2 and nano-v3 on Pixel 9 Pro and Pixel 10 Pro.
- **LoRA on Nano** — sourced as per-API task adaptation deployed on top of base Nano; strong implication of Google-internal use, not developer fine-tuning.

**Newly partially resolved:**
- **AI Edge SDK ↔ GenAI APIs in ML Kit lineage** — hypothesis (A) silent rename now flagged as "increasingly likely" across all relevant pages. Aug 2025 source is silent on AI Edge SDK. Full resolution awaits the May 2025 blog post.

**New / refined open questions:**
- **API-set discrepancy.** Aug 2025 highlights four APIs (Summarization, Proofreading, Rewriting, Image Description); current docs list six. When were Prompt and Speech Recognition added — between Aug 2025 and May 2026, or were they always there but unmentioned in the Aug 2025 post?
- **Tensor G5** — first chip name in the wiki, sourced indirectly via the Pixel 10 launch link in the Aug 2025 post. Not yet ingested.
- **Pixel 8 Pro developer access** — Google internal use confirmed in Aug/Sep 2024; developer-facing access never sourced even by Aug 2025.
- **Non-Pixel devices** — still unmentioned through Aug 2025. Sourced state remains Pixel-exclusive.

**On the AICore distribution contradiction:** unchanged. Aug 2025 source doesn't mention AICore by name — neutral on the OTA-vs-Play-Store question. Reconciliation callout on AICore page stays in force.

**Per no-stubs rule:** No new entity pages this round. Pixel 10 and Tensor G5 are concrete things but each has only one mention so far; they live as inline updates on existing pages until a chip-focused source warrants their own pages. LoRA also stays inline (sourced as architecture role, not as a technique explanation suitable for a concept page).

**Next-source priority:** the May 2025 blog post (`android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html`) — likely the canonical "ML Kit GenAI APIs" introduction announcement that would resolve the AI Edge SDK lineage with declarative authority instead of inference.

## [2026-05-02] ingest | Announcing Gemma 4 in the AICore Developer Preview (Android Developers Blog, 2026-04-02)

URL: https://android-developers.googleblog.com/2026/04/AI-Core-Developer-Preview.html. Publication-dated **2026-04-02**. Authors: David Chou (PM), Caren Chang (DevRel — repeat author from Aug 2025). Brent verified the URL renders to a real post before filing. Snapshot at `raw/2026-04-02-gemma-4-aicore-dev-preview.md`. Source page at `wiki/sources/2026-04-02-gemma-4-aicore-dev-preview.md`.

**Pre-flight verification.** WebFetch returned a substantive extraction. Two yellow flags warranted pause: (1) URL slug (`AI-Core-Developer-Preview.html`) didn't match the alleged title ("Announcing Gemma 4 in the AICore Developer Preview"); (2) WebFetch is known to hallucinate content from suggestive URLs when pages 404. Surfaced concern to Brent before filing; he confirmed the URL is real. Filed.

Created 1 new entity page:
- **AI Edge Gallery** — Play Store app at `com.google.ai.edge.gallery` with two confirmed roles: AI Edge samples showcase (also on GitHub) and CPU-fallback testing surface for non-AICore devices. Promoted from inline mention to its own page after the Apr 2026 source gave it a concrete operational role.

Major updates to 5 existing entity pages:
- **Gemini Nano** — added Gemini Nano 4 forecast (2026); Gemma 4 lineage with E4B / E2B variants, capabilities (reasoning, math, time, image understanding), 4× faster + 60% less battery + 3× E2B-vs-E4B claims, 140+ languages; new "Relationship to Gemma" sub-section (resolves a long-standing open question).
- **AICore** — first non-Google chip vendors named (Google, MediaTek, Qualcomm Technologies); CPU fallback path documented for non-AICore devices.
- **AICore Developer Preview** — Apr 2026 Gemma 4 launch event; **first concrete current API code samples** (`GenerativeModel.getClient`, `ModelConfig`, `ModelReleaseTrack.PREVIEW`, `ModelPreference.FULL`, `checkStatus()`, `FeatureStatus.AVAILABLE`); forward-compatibility claim for Gemini Nano 4.
- **GenAI APIs** — added the current API surface (Apr 2026 code); strengthened lineage analysis with class-name continuity argument; History sub-section now records the (A)+(C) reading.
- **AI Edge SDK** — strengthened lineage analysis: hypothesis (B) parallel SDKs **ruled out** by class-name continuity from Oct 2024 to Apr 2026; (A) rename + (C) code-level continuity is the current best reading.

Minor update:
- **Google AI Edge** — promoted AI Edge Gallery from inline mention to cross-link.

Updated overview: extended Historical timeline with 2026-04-02 entry; added Hardware vendors section listing first sourced non-Google vendors; refined lineage open question (now (A)+(C)); refreshed open-questions list; added Gemma 4 capability claims to Confirmed list; reordered next-source priorities (May 2025 blog dropped from #1 to #2; `/ai/aicore` moved to #1 since it would settle the bigger open question — distribution mechanism).

**Resolved open questions:**
- **Gemma ↔ Gemini Nano lineage** — Gemma is open-weights/preview; Nano is productized. Gemma N → Nano N is the productization pipeline (Apr 2026 source).
- **AI Edge SDK ↔ ML Kit GenAI APIs lineage** — hypothesis (B) parallel SDKs ruled out. Best reading: (A) rename + (C) code continuity.
- **Non-Google chip vendor scope** — first sourced (MediaTek, Qualcomm Technologies).
- **Current API surface** — first concrete code samples.

**New / refined open questions:**
- **Current Gradle artifact coordinates** for the ML Kit GenAI APIs surface — not given in any source. Oct 2024 had `com.google.ai.edge.aicore:aicore`; whether that's still published or has been superseded is unknown.
- **Specific MediaTek and Qualcomm SKUs** — vendors named, no Dimensity / Snapdragon details.
- **Tensor G6 / Pixel 11** — not yet sourced; likely co-launch with Nano 4.
- **`ModelPreference.FULL`** — implies a non-FULL alternative; not enumerated.
- **Gemma → Nano historical pipeline** — Gemma 4 → Nano 4 is sourced; whether Nano 1, 2, 3 had Gemma counterparts is not.

**On the AICore distribution contradiction:** unchanged. Apr 2026 source's hardware language is consistent with both readings. Reconciliation callout on AICore page stays in force. **Distribution mechanism is now the wiki's top remaining unresolved question** — `/ai/aicore` moved to #1 next-source priority.

**Per no-stubs rule:** No Gemma entity page yet (sourced material is about Gemma 4 specifically, lives as inline content on Gemini Nano). No Qualcomm or MediaTek pages yet (each named once). No Gemini Nano 4 or Gemma 4 entity pages yet (forecast / preview, live as sub-sections). No David Chou page (one byline).

## [2026-05-02] ingest | Overview of the ML Kit GenAI APIs (developers.google.com hub, page-dated 2026-04-30)

URL: https://developers.google.com/ml-kit/genai. Page-reported "last updated" **2026-04-30**. Snapshot at `raw/2026-04-30-ml-kit-genai-overview.md`. Source page at `wiki/sources/2026-04-30-ml-kit-genai-overview.md`.

**Most informative source for breadth so far.** No new entity pages — the hub fills out gaps on existing pages.

Major updates to 3 existing entity pages:
- **GenAI APIs** — canonical home for: status labels (5 Beta APIs + 1 Alpha — Speech Recognition); per-API device support across 13 OEMs (Google, Honor, iQOO, Motorola, OnePlus, OPPO, POCO, realme, Samsung, vivo, Xiaomi); Prompt API per-Nano-version cohort split (nano-v2 vs nano-v3); Speech Recognition Basic vs Advanced modes; runtime constraints (foreground-only execution, error codes `ErrorCode.BUSY` / `PER_APP_BATTERY_USE_QUOTA_EXCEEDED` / `BACKGROUND_USE_BLOCKED`, recommended exponential backoff); `getBaseModelName()` runtime version-detection method.
- **Gemini Nano** — Devices section now references genai-apis as canonical for per-API device breakdown; Pixel-exclusive sourced state ends; named non-Google devices include Samsung Galaxy S25/S26/Z Fold7, OnePlus 15, Honor Magic 8 Pro, vivo X200 series; first sourced minimum Android version (API level 31+ for Speech Recognition Basic mode).
- **AICore** — confirms "Android system service" characterization; foreground-only constraint and per-app quota/battery-quota error codes; new Non-Pixel device support section with three reconciliation hypotheses for how AICore reaches Samsung/OnePlus/etc.

Updated overview: Pixel-exclusive framing breaks; status labels added to Confirmed list; foreground-only / quota error model surfaced; Historical timeline extended with 2026-04-30 entry; next-source priorities reordered (per-API ML Kit doc moved to #2; May 2025 blog dropped to #3 since the Apr 2026 hub partially overlaps it).

**Resolved open questions:**
- **Per-API device list** — fully sourced for the first time. 13 OEMs for feature APIs; per-Nano-version cohort split for Prompt API.
- **Non-Pixel device support** — fully sourced. Samsung S25/S26/Z Fold7, OnePlus, OPPO, Xiaomi, vivo, Honor, Motorola, iQOO, POCO, realme.
- **Status of the six APIs** — five Beta, one Alpha. None GA.
- **Minimum Android version** — first sourced: API level 31+ for Speech Recognition Basic mode.
- **Runtime error model** — three concrete error codes, foreground-only constraint, recommended backoff strategy.
- **API-set Aug 2025 vs current discrepancy** — clarified as highlight choice in the Aug 2025 post, not status reflection. All six APIs were already in the catalog by Apr 2026.

**New / refined open questions:**
- **AICore on non-Pixel devices** — feature APIs run on Samsung Galaxy S26 etc. How does AICore reach them? Three reconciliation hypotheses (Mainline/Play distribution, OEM preinstall agreement, vendor-equivalent service) recorded on the AICore page. **This deepens the existing AICore distribution-mechanism contradiction.**
- **Speech Recognition Basic mode implementation** — runs on most API 31+ devices without AICore. CPU-based? Cloud-fallback? Different model? Not addressed.
- **Specific chip SKUs per OEM** — vendors named (Apr 2026), OEM brands named (this hub); specific Dimensity / Snapdragon / Tensor SKUs still not.
- **GA timeline** — five Beta + one Alpha. No timeline.

**Per no-stubs rule:** No per-API entity pages yet (per-API content is still mostly status + device list; per-API ML Kit docs at `/ml-kit/genai/<api>/android` are next). No OEM entity pages (each named with no description). No specific-device entity pages (one mention each). Speech Recognition Basic / Advanced modes live as sub-sections on the GenAI APIs page, not separate pages.

**Next-source priority unchanged:** `/ai/aicore` is still #1 (would settle the distribution contradiction). **Per-API ML Kit doc moved up to #2** because it would also give the missing Gradle artifact coordinates that the hub omits.

## [2026-05-02] note | URL miss

User suggested `https://developer.android.com/ai/gemini-nano/ml-kit-genai`; WebFetch returned 404. Page does not exist at that path. Nothing filed. Adjacent real paths surfaced for reference: `/ai/gemini-nano` (already ingested), `/ai/gemini-nano/experimental` (mentioned in Oct 2024 launch post), `developers.google.com/ml-kit/genai` (already ingested).

## [2026-05-02] ingest | GenAI Summarization API (developers.google.com / ML Kit, Android, page-dated 2026-04-30)

URL: https://developers.google.com/ml-kit/genai/summarization/android. Page-reported "last updated" **2026-04-30**. Snapshot at `raw/2026-04-30-ml-kit-genai-summarization-android.md`. Source page at `wiki/sources/2026-04-30-ml-kit-genai-summarization-android.md`.

**Highest-resolution source ingested for integration mechanics.** Closes the long-standing AI Edge SDK ↔ ML Kit GenAI APIs lineage open question and partially resolves the AICore distribution contradiction.

Created 1 new entity page:
- **Summarization API** — first per-API page in the wiki. `com.google.mlkit:genai-summarization:1.0.0-beta1`, class hierarchy (`Summarization.getClient()` → `Summarizer`), full `FeatureStatus` enum, per-API LoRA download flow, error codes, limits (4,000 tokens; EN/JA/KO; `ONE_BULLET`/`TWO_BULLET`/`THREE_BULLET`), API 26+ minimum, bootloader-lock requirement.

Major updates to 4 existing entity pages:
- **AI Edge SDK** — Lineage section closes. The Apr 2026 Summarization Gradle artifact (`com.google.mlkit:genai-summarization`) in a different namespace from Oct 2024's `com.google.ai.edge.aicore:aicore` is **declarative evidence of artifact-level rename**. Hypothesis (B) parallel SDKs: ruled out (was already). Hypothesis (A) rename + reposition: **fully confirmed at the artifact level.** Hypothesis (C) code-level continuity: real for the Prompt API; the task-specific APIs are new entry points added during the rename.
- **GenAI APIs** — Summarization sub-section becomes a one-line cross-link to the new page; History sub-section closes with the resolved lineage; full `FeatureStatus` enum documented; setup-tier error codes (`CONNECTION_ERROR (601)`, `FEATURE_NOT_FOUND (606)`, `DOWNLOAD_ERROR`); per-API differences (min API levels, language coverage, entry-class patterns) documented at catalog level.
- **AICore** — distribution-mechanism reconciliation callout updated to "partial resolution leaning (B) Mainline-style." The Summarization page's "update AICore app then reinstall your app" recovery advice and "device updates within a few minutes to a few hours" propagation language argue against strict OTA-only and consistent with Mainline-style updatable system component. Not declaratively confirmed.
- **Gemini Nano** — per-API minimum API levels (Summarization API 26+ vs SR Basic API 31+); per-API language coverage (Summarization EN/JA/KO vs base-model 140+); bootloader-lock requirement.

Updated overview: lineage open question closes; partial distribution resolution recorded; current Gradle namespace added to Confirmed list; per-API minimums documented; Historical timeline extended; next-source priorities updated.

**Resolved open questions:**
- **Current Gradle artifact coordinates** — `com.google.mlkit:genai-summarization:1.0.0-beta1` first sourced.
- **AI Edge SDK ↔ ML Kit GenAI APIs lineage** — fully resolved at artifact level. (A) rename + (C) code-level continuity for the Prompt API; new task-specific APIs added during the rename.
- **`FeatureStatus` enum full set** — `UNAVAILABLE`, `DOWNLOADABLE`, `DOWNLOADING`, `AVAILABLE`.
- **Per-API LoRA download flow** — sourced as `downloadFeature(callback)` triggered when `checkFeatureStatus()` returns `DOWNLOADABLE`.

**Partially resolved:**
- **AICore distribution mechanism** — moved from "stalemate between OTA-only and Play Store" to "(B) Mainline-style is best-supported reading." Not declaratively confirmed.

**New / refined open questions:**
- **`com.google.ai.edge.aicore:aicore` artifact status** — still published (deprecated)? Removed? Not addressed.
- **Other APIs' Gradle artifacts** — Summarization is sourced; Prompt / Proofreading / Rewriting / Image Description / Speech Recognition presumably follow the `com.google.mlkit:genai-*` pattern but only Summarization is sourced.
- **Per-API API-level minimums** — Summarization 26+, SR Basic 31+, others not yet sourced.
- **Per-API language coverage** — Summarization EN/JA/KO; others not yet sourced.

**Per no-stubs rule:** Other five APIs (Prompt, Proofreading, Rewriting, Image Description, Speech Recognition) stay as sub-sections on `genai-apis.md` until their per-API ML Kit docs are ingested. The Summarization split established the pattern: each per-API doc is enough to justify its own page.

**Next-source priorities reordered:**
- #1: `/ai/aicore` — still highest priority for declarative resolution of distribution mechanism.
- #2: The other per-API ML Kit doc pages (Prompt API would be the most strategic; it's the one with the most distinct API surface vs the task-specific APIs).
- #3: The May 2025 blog post — historical-detail value.

## [2026-05-02] ingest | GenAI Prompt API overview (developers.google.com / ML Kit, Android, page-dated 2026-01-28)

URL: https://developers.google.com/ml-kit/genai/prompt/android. Page-reported "last updated" **2026-01-28** — older than the Apr 30 batch. Snapshot at `raw/2026-01-28-ml-kit-genai-prompt-android.md`. Source page at `wiki/sources/2026-01-28-ml-kit-genai-prompt-android.md`.

**Partial-yield ingest.** This is the Prompt API overview hub, not the Get Started page. Real sourced content but explicitly thin on integration mechanics (Gradle, code, AI Edge SDK migration language) — those live on `/get-started`, `/prompt-design`, `/select-model` sub-pages (not yet ingested).

Created 1 new entity page:
- **Prompt API** — first cut. Status Beta, modality (text or text+image → text; no audio), use cases (image understanding, translation, summarization, entity extraction, text classification), comparison framework vs feature-specific APIs, doc-URL structure. Apr 2026 Gemma 4 source's `GenerativeModel.getClient()` code is referenced as the existing API surface (preview channel). Page deliberately thinner than Summarization; gaps explicitly flagged.

Major updates to 3 existing entity pages:
- **GenAI APIs** — Prompt sub-section becomes a one-line cross-link to the new page (parallel to Summarization). Added **Prompt API vs feature-specific APIs comparison framework** at the catalog level — first sourced "when to use which" guidance.
- **Gemini Nano** — replaced "per-API language coverage" section with a wider "per-API modality and language coverage" table covering both axes (modality boundaries and language coverage per API).
- **Summarization API** — minor: Prompt API cross-link in See Also.

Updates to overview: added Prompt API entity to state-of-wiki; comparison framework folded into Confirmed list; added per-API modality boundaries to Confirmed list; doc-update cadence asymmetry note added (Prompt hub Jan 2026 vs Apr 2026 batch); next-source priorities updated to remove Prompt-API-overview from the gap list (now ingested).

**Resolved open questions:**
- **Prompt API modality boundary** — text or text+image input → text output; no audio.
- **Prompt API status** — Beta, no SLA, no deprecation policy.
- **When to use Prompt API vs feature-specific APIs** — sourced recommendation.

**New / refined open questions:**
- **Prompt API Gradle artifact** — presumably `com.google.mlkit:genai-prompt:?` following the Summarization pattern; not on this hub. Lives on `/get-started`.
- **Prompt API code mechanics for production channel** — Apr 2026 source showed preview-channel code; production form may differ.
- **Why the Prompt API hub was last updated Jan 2026** while Summarization and the GenAI hub were Apr 2026 — doc-cadence asymmetry; significance unclear.
- **Prompt API per-API limits** — input/output length, prompt size, languages — not on overview hub.

**Per no-stubs:** Prompt API page is intentionally thinner than Summarization. Sub-page ingests of `/get-started`, `/prompt-design`, `/select-model` will fill it out. The page still meets the no-stubs bar (real sourced content; not just a stub).

**Pattern observation:** Both Prompt and Summarization APIs now have their own pages. The other four (Proofreading, Rewriting, Image Description, Speech Recognition) remain as sub-sections on `genai-apis.md` until their per-API docs are ingested. The catalog page is now leaner; per-API depth lives on the per-API pages.

## [2026-05-02] ingest | ML Kit Release Notes (developers.google.com)

URL: https://developers.google.com/ml-kit/release-notes. Continuously updated; latest entry at fetch was 2026-04-02. Snapshot at `raw/2026-05-02-ml-kit-release-notes.md` (using fetch date for the filename since the page is live-updated rather than dated). Source page at `wiki/sources/2026-05-02-ml-kit-release-notes.md`.

**Highest-yield single source for lineage timing.** Resolves the AI Edge SDK → ML Kit GenAI APIs rename as a sequential 13-month migration with precise dates.

No new entity pages. Major updates to 5 existing entity pages:
- **Prompt API** — full version history added: Oct 2025 alpha, Jan 2026 beta1 (with explicit cache management; Beta graduation), Apr 2026 beta2 (model selection — the `ModelReleaseTrack`/`ModelPreference` API surface). The Apr 2026 release coincides with the Gemma 4 announcement of the same date.
- **GenAI APIs** — per-API table now shows Gradle artifact, launch date, and current version for all six APIs. History section rewritten with precise sequential-migration timeline.
- **AI Edge SDK** — Lineage section rewritten: rename was sequential, not single-event. Four feature APIs migrated 2025-05-14; Prompt API stayed in the AI Edge SDK namespace until 2025-10-29 (~13 months after Oct 2024 launch). The Aug 2025 highlight-list mystery resolves cleanly.
- **Summarization API** — launch date confirmed (2025-05-14, alongside 3 sibling APIs); no version bumps since.
- **Gemini Nano** — added cache-management open question to the open-questions list.

Updates to overview: Historical timeline gets precise rename dates; "May 2025 blog post" priority closes (release notes give the dates directly); per-API artifact table referenced; cache-management open question added; next-source priorities reordered.

**Resolved open questions:**
- **All six API Gradle artifacts** — fully sourced.
- **AI Edge SDK rename was sequential, not single-event.** Two-phase: 2025-05-14 brand introduction with four feature APIs, 2025-10-29 Prompt API migration.
- **Why Aug 2025 blog highlighted only four APIs** — Prompt API hadn't migrated yet (didn't get a `genai-prompt` artifact until Oct 29 2025); Speech Recognition didn't exist yet.
- **Speech Recognition launch date and status** — 2026-01-28 as Alpha.
- **Prompt API version progression** — alpha → beta1 → beta2 with sourced changelog.

**New / refined open questions:**
- **`com.google.ai.edge.aicore:aicore` artifact status** — still no source addresses whether it's deprecated, removed, or still published. Plausibly deprecated when `genai-prompt` migrated in Oct 2025, but no source declares.
- **"Explicit cache management"** for Prompt API (Jan 2026) — what does it control? No source elaborates.
- **Why have the four feature APIs not been version-bumped since 2025-05-14?** ~12 months stable in `1.0.0-beta1`. Stability or stagnation?

**Per no-stubs:** Still no per-API entity pages for Proofreading, Rewriting, Image Description, Speech Recognition. Each now has launch date + Gradle artifact + status from the release notes — but per-API doc pages will have full code/limits/error model when ingested. Keeping the catalog-level inline content is the right pattern.

**Pattern observation:** the wiki has gone from "lineage open question across multiple ingests" to "fully resolved with precise dates" via two key sources: the [Apr 2026 Summarization page](sources/2026-04-30-ml-kit-genai-summarization-android.md) (declarative artifact namespace migration) and this release-notes ingest (precise dates + full version history). Multi-source resolution is working as designed.

## [2026-05-02] ingest | On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)

URL: https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html. Publication-dated **2025-05-20**. Authors: Caren Chang (DevRel), Chengji Yan (SWE), Taj Darra (PM). Snapshot at `raw/2025-05-20-on-device-genai-apis-blog.md`. Source page at `wiki/sources/2025-05-20-on-device-genai-apis-blog.md`.

**The public launch announcement of the ML Kit GenAI APIs brand.** Confirms a lot of prior wiki content and supplies several new anchors. No declarative AI Edge SDK migration language even at the public-announcement level — confirms the silent rename pattern across all sources.

No new entity pages. Major updates to 3 existing entity pages, minor updates to 3 more:

**Major:**
- **GenAI APIs** — refined timeline (artifact 2025-05-14 / announcement 2025-05-20, six-day gap); added per-API benchmark scores table (LoRA quality boost over base Nano: Summarization +14.9, Image Description +5.4, Proofreading +5.9, Rewriting +4.6); per-API input limits added (Proofreading/Rewriting <256 tokens); safety-aware LoRA fine-tuning explicit; multi-stakeholder evaluation pipeline noted.
- **Gemini Nano** — first sourced output **decode speed** (11 tok/s on Pixel 9 Pro for nano-v2) clarifying that prior 510 tok/s numbers are prefill-side; chip-vendor confirmation back-dated from Apr 2026 to May 2025.
- **AICore** — chip-vendor section refactored: Hardware vendors confirmed since **2025-05-20** (not 2026-04-02 as wiki had); both sources cite the same vendor list (Google/MediaTek/Qualcomm).

**Minor:**
- **Summarization API** — date precision (artifact May 14 / announcement May 20); +14.9 pp LoRA boost (largest of the four launch APIs).
- **Prompt API** — explicit confirmation that Prompt API was NOT in the May 2025 launch (only the four feature APIs were).
- **AI Edge SDK** — silent-rename pattern reinforced across all source layers (release notes, docs, public announcement). No migration language anywhere despite Taj Darra co-authoring both Oct 2024 launch and May 2025 announcement.

Updates to overview: refined Historical timeline with announcement vs artifact dates; chip-vendor confirmation back-dated to May 2025; LoRA quality numbers added to Confirmed list; index source counts updated.

**Resolved open questions:**
- **First sourced output decode speed** — 11 tok/s on Pixel 9 Pro (nano-v2). Prior wiki had 510 tok/s prefill-side numbers; now disambiguated.
- **Chip-vendor support timing** — back-dated from Apr 2026 to May 2025 (~11 months earlier).
- **Per-API LoRA quality boost quantified** — sourced numbers (5–15 pp range, with task-specific values).
- **Per-API input limits for Proofreading/Rewriting** — <256 tokens.
- **Safety-aware LoRA fine-tuning** — sourced as a layered safety architecture (base training + adapter training + runtime classifiers).
- **Date asymmetry** — artifact ship 2025-05-14 vs announcement 2025-05-20 (6-day gap).

**New / refined open questions:**
- **Quality-score rubric** — what does "92.1" mean exactly? Likely 0–100 quality grade; methodology multi-rater (LLM + statistical + human) but specific metrics not disclosed.
- **Image Description input limits** — not specified in this source.
- **`com.google.ai.edge.aicore:aicore` artifact status** — still no source addresses. Plausibly deprecated when `genai-prompt` migrated Oct 2025, but not declared.

**Pattern observation:** the wiki's earlier prediction about "what the May 2025 blog post would contain" was mostly correct (launch announcement, four APIs). What it did NOT contain: declarative rename language. That was the wiki's #2/#3 open hope from this source; the silent-rename pattern is now confirmed across all 12 sources.

**Triangulation:** the May 2025 launch is now triangulated from three sources — the Aug 2025 update post (which referenced this post as a related link), the ML Kit release notes (artifact dates), and this post (public announcement narrative + benchmarks). The wiki's source-coverage pattern is mature for the GenAI APIs surface; remaining gaps (per-API docs for Proofreading/Rewriting/Image Description/Speech Recognition; AICore distribution mechanism) are increasingly narrow.

## [2026-05-02] ingest | LiteRT overview (ai.google.dev / Google AI Edge, page-dated 2026-04-21)

URL: https://ai.google.dev/edge/litert/overview. Page-reported "last updated" **2026-04-21**. Snapshot at `raw/2026-04-21-litert-overview.md`. Source page at `wiki/sources/2026-04-21-litert-overview.md`.

**High-yield source for LiteRT** — the wiki has had LiteRT as an entity since the very first source but only with bare framing. This ingest gives substantial concrete content.

Created 1 new entity page:
- **LiteRT-LM** — partial resolution of a long-standing wiki open question. GenAI specialization of LiteRT with `.litertlm` file format and NPU-accelerated LLM deployment path. Top-level product at `ai.google.dev/edge/litert-lm`.

Major update to LiteRT entity:
- **LiteRT** — `CompiledModel` (current recommended) vs `Interpreter` (legacy) API split with code samples; full hardware acceleration matrix per platform; dual model formats (`.tflite` + `.litertlm`); cross-platform binding details (LiteRT.js for web, Kotlin/Swift/C++/Python); ML Drift GPU acceleration; vendor NPU integration (Qualcomm + MediaTek dedicated docs, Google Tensor via Tensor ML SDK); related tools (AI Edge Quantizer, benchmarking).

Minor updates to 4 existing entity pages:
- **Google AI Edge** — promoted LiteRT-LM from inline mention to cross-link; resolved partial-LiteRT-LM open question.
- **AICore** — added Parallel runtime paths section: AICore and LiteRT are parallel paths to the same vendor NPU silicon, not stacked. Different developer audiences, different SDKs.
- **MediaPipe Tasks** — confirmed LiteRT-as-substrate framing with the LiteRT overview's explicit "MediaPipe Tasks as plug-and-play alternative" phrasing.
- **Gemini Nano** — added LiteRT-LM cross-reference (alternative LLM-on-device deployment path for app-shipped models, distinct from the AICore + Nano stack).

Updates to overview: added Two parallel on-device runtime paths section comparing LiteRT and AICore; refined Historical timeline with 2026-04-21 entry; partially resolved LiteRT-LM question; added Samsung Exynos NPU support as a new open question; updated NNAPI status note (still unmentioned across all 13 sources).

**Resolved open questions:**
- **What is LiteRT-LM** — partially. GenAI specialization of LiteRT, `.litertlm` format, NPU-accelerated LLM path. Whether it's a fully separate runtime or same-runtime/different-format split is still unclear.
- **LiteRT vendor NPU integration** — Qualcomm + MediaTek for Android; Qualcomm for Linux/IoT. Dedicated docs at `/edge/litert/next/qualcomm` and `/edge/litert/next/mediatek`. Google Tensor via separate Tensor ML SDK.
- **TFLite → LiteRT migration mechanics** — `Interpreter` API kept for backward compatibility; `CompiledModel` is the new path.
- **LiteRT cross-platform binding details** — sourced for the first time (LiteRT.js for web, etc.).

**New / refined open questions:**
- **Keras as LiteRT authoring framework** — listed on AI Edge landing, not on the LiteRT overview. Possible Keras → TF folding; not addressed.
- **ONNX support** — never mentioned in any source. Wiki should drop the assumption it's supported.
- **Samsung Exynos NPU support** — neither LiteRT nor AICore explicitly lists Exynos. Open question for Samsung devices in Exynos regions.
- **`com.google.ai.edge.litert:*` Gradle artifact** — implicit but not on the overview page.
- **`.litertlm` format spec** — distinct from `.tflite` but format details not sourced.
- **EmbeddingGemma** — referenced as a sample model; first wiki mention of this Gemma variant.
- **ML Drift, LiteRT.js, AI Edge Quantizer, Tensor ML SDK** — all named but no depth.

**Pattern observation:** the wiki now has two distinct runtime stacks for on-device ML clearly mapped — LiteRT (cross-platform, developer-shipped models, direct vendor NPU delegates) and AICore (Android-platform-managed, Google's flagship Nano, ML Kit GenAI APIs). Both target the same vendor silicon but via different SDKs and with different developer audiences. The "two parallel paths" framing now lives prominently on the overview, AICore, and LiteRT pages.

**NNAPI absence pattern:** NNAPI is unmentioned across all 13 sources to date. Functional supersession via LiteRT's modern delegate framework is the de-facto answer for new development. Whether legacy NNAPI is formally deprecated remains undocumented in any source the wiki has ingested.

**Per no-stubs:** No new pages for ML Drift (one mention), LiteRT.js (one mention), AI Edge Quantizer (one mention with GitHub link), Tensor ML SDK (one mention), EmbeddingGemma (one passing reference), `CompiledModel` (a class within LiteRT, not a separate product).

**Next-source priorities reordered:**
- #1: `developer.android.com/ai/aicore` — AICore distribution mechanism still the wiki's biggest open question.
- #2: Per-API ML Kit docs for Proofreading/Rewriting/Image Description/Speech Recognition.
- #3: The dedicated LiteRT-LM docs (`/edge/litert-lm`, `/edge/litert/next/litert_lm_npu`) — would fill out the LiteRT-LM page significantly.
- #4: A vendor NPU SDK overview (Qualcomm QNN, MediaTek NeuroPilot) — would cross-reference with LiteRT's vendor NPU integration story.

## [2026-05-02] ingest | LiteRT for Android (ai.google.dev / Google AI Edge, page-dated 2025-12-24)

URL: https://ai.google.dev/edge/litert/android. Page-reported "last updated" **2025-12-24**. Snapshot at `raw/2025-12-24-litert-android.md`. Source page at `wiki/sources/2025-12-24-litert-android.md`.

**Mostly fills concrete LiteRT-on-Android gaps** the cross-platform overview deferred to per-platform sub-pages.

No new entity pages.

Major update to LiteRT entity:
- **LiteRT** — added Android Gradle artifact (`com.google.ai.edge.litert:litert:2.1.0`); first sourced version history table (v1.4.1 with min SDK 21 / v2.0.3 with min SDK 26 / v2.1.0 with min SDK 23); `Interpreter` API CPU-only in v2.1.0 constraint; NDK r26a requirement; v1.x and v2.x parallel branches.

Updates to overview: extended Historical timeline with 2025-12-19 LiteRT 2.1.0 release; NNAPI absence note refreshed (now 14 sources); index source counts updated.

**Resolved open questions:**
- **`com.google.ai.edge.litert:*` Gradle namespace** — fully sourced as `com.google.ai.edge.litert:litert:2.1.0`. Wiki's predicted namespace pattern is correct.
- **LiteRT version numbers** — first sourced (v1.4.1, v2.0.3, v2.1.0).
- **Min Android SDK for LiteRT** — sourced per version: 21 (v1.4.1), 23 (v2.1.0), 26 (v2.0.3).
- **`Interpreter` API hardware acceleration status** — CPU-only in v2.1.0 of the 2.x line.

**New / refined open questions:**
- **Per-delegate Android setup code** — defers to `/edge/litert/next/{gpu,npu}` and `/edge/litert/android/npu/qualcomm` sub-pages (not yet ingested).
- **MediaTek Android-specific delegate sub-page** — only Qualcomm has `/edge/litert/android/npu/qualcomm` visible; MediaTek's Android-specific path is not surfaced here.
- **Reason for v1.x maintenance** — kept for OS coverage back to API 21 but specific use case not stated.

**Pattern observation:** doc-update cadence asymmetry continues. Order by last-updated date:
- LiteRT for Android: 2025-12-24
- Prompt API hub: 2026-01-28
- LiteRT overview: 2026-04-21
- Summarization API page: 2026-04-30
- ML Kit GenAI hub: 2026-04-30
- AICore Developer Preview: 2026-04-30

Different doc surfaces under the same brand are updated on different cadences. The Android sub-page may be slightly stale relative to the overview (4 months gap) but its concrete data (Gradle artifact, version numbers, min SDK) is still current as of fetch.

**Per no-stubs:** No new pages for the per-delegate sub-pages (referenced but not ingested). No new pages for v1.x or v2.x branches (versions of the same product).

## [2026-05-02] ingest | Use LiteRT on Android (developer.android.com /ai/custom, page-dated 2026-04-29)

URL: https://developer.android.com/ai/custom. Page-reported "last updated" **2026-04-29**. Snapshot at `raw/2026-04-29-android-developer-ai-custom.md`. Source page at `wiki/sources/2026-04-29-android-developer-ai-custom.md`.

**Thin landing page with one significant architectural fact.** The wiki gains LiteRT runtime distribution mechanism on Android.

No new entity pages.

Major update to LiteRT entity:
- **LiteRT** — added Distribution mechanism on Android section (Google Play services for runtime + delegates; binary-size motivation; Gradle artifact is presumably a thin facade); Acceleration Service API named; URL pattern asymmetry note (`ai.google.dev/edge/lite/...` vs `ai.google.dev/edge/litert/...`).

Minor updates:
- **Play for On-Device AI** — added "two distinct Play distribution mechanisms" note distinguishing this entity (model assets via App Bundles) from Play services LiteRT runtime distribution (runtime code).
- **AICore** — added LiteRT-Play-services pattern as architectural-plausibility evidence for hypothesis (B) Mainline-style. Doesn't resolve the AICore distribution contradiction; adds context.

Updates to overview: refined Two parallel runtime paths section with split rows for runtime distribution vs model distribution; LiteRT runtime distribution mechanism added to Confirmed list; Historical timeline extended with 2026-04-29 entry; AICore distribution open question now references the LiteRT pattern as plausibility evidence.

**Resolved open questions:**
- **LiteRT runtime distribution mechanism on Android** — resolved: Google Play services for both runtime and delegates. Apps don't statically link `.so` libraries; the Gradle artifact is presumably a thin facade.
- **Acceleration Service API** — first named.
- **Why is the LiteRT Gradle artifact small?** — implicit answer: Play services hosts the actual runtime/delegate code.

**New / refined open questions:**
- **`ai.google.dev/edge/lite/...` vs `ai.google.dev/edge/litert/...` URL patterns** — both coexist; which is canonical?
- **Specific Play services LiteRT module name / version coupling** — not sourced.
- **Acceleration Service API surface** — class names, method signatures.
- **Fallback behavior** when Play services version is older or disabled.

**Pattern observation:** LiteRT and AICore now share a common architectural pattern at high level — runtime distributed via Play-services-style channel rather than statically linked into apps, with explicit binary-size motivation. This doesn't resolve AICore's distribution mechanism (which remains the wiki's biggest open question), but it provides architectural-plausibility evidence for hypothesis (B) Mainline-style. The wiki now records this parallel on three pages (LiteRT, AICore, overview).

**Per no-stubs:** No new entity for Google Play services (existing Android platform component, in scope only as the LiteRT distribution channel). No new entity for Acceleration Service API (named feature, no API details yet).

## [2026-05-02] ingest | TensorFlow Lite is now LiteRT (Google Developers Blog, 2024-09-04)

URL: https://developers.googleblog.com/en/tensorflow-lite-is-now-litert/. Publication-dated **2024-09-04**. Author: "Google AI Edge team" (no individual byline). Snapshot at `raw/2024-09-04-tensorflow-lite-is-now-litert-blog.md`. Source page at `wiki/sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md`.

**Canonical TFLite→LiteRT rename announcement.** Until this ingest the wiki had the rename event anchored at 2024-09-04 from a dated note on the Google AI Edge landing page but no actual announcement content.

No new entity pages.

Major update:
- **LiteRT** — added Naming origin section ("LiteRT" = "Lite Runtime"); added Migration from TensorFlow Lite section with explicit guidance (package update only; code unchanged; `.tflite` format unchanged; Play Services consumers no-op); refined Keras-as-authoring discussion (first-class at Sep 2024 rename, demoted in later docs by Apr 2026); added `ai-edge-torch` as the named PyTorch conversion tool.

Minor updates:
- **MediaPipe Tasks** — added historical context: rename announcement positioned MediaPipe Tasks as "replacing TFLite Tasks" for new development. First sourced acknowledgment of the displacement.
- **Google AI Edge** — added "Google AI Edge team" as bylined author of the rename announcement; documentation migration `tensorflow.org/lite` → `ai.google.dev/edge/litert`.

Updates to overview: refined 2024-09-04 timeline entry with announcement specifics; "LiteRT" = "Lite Runtime" explicit in Confirmed list; NNAPI absence note refreshed (now 16 sources); state-of-wiki updated.

**Resolved open questions:**
- **Naming meaning:** "LiteRT" = "Lite Runtime" (verbatim source).
- **Migration mechanics from TFLite:** package-update only; code unchanged; file format unchanged.
- **Keras authoring framework status:** first-class at Sep 2024 rename; demoted/folded by Apr 2026 (likely under TensorFlow's path).
- **PyTorch conversion tool name:** `ai-edge-torch`.
- **MediaPipe Tasks ↔ TFLite Tasks displacement:** sourced as positioned at rename.
- **Documentation URL migration:** `tensorflow.org/lite` → `ai.google.dev/edge/litert`.

**New / refined open questions:**
- **Exact date Keras was dropped from explicit framework lists** — somewhere between Sep 2024 (first-class) and Apr 2026 (absent in LiteRT overview). Not pinpointed.
- **Exact date LiteRT.js / web support landed** — not in scope at Sep 2024 announcement; in Apr 2026 LiteRT overview.
- **TFLite Model Maker current status** — kept at PyPI per Sep 2024; not addressed in any later wiki source.
- **Diffusion model support in LiteRT** — promised at Sep 2024 rename; not yet sourced as a delivered feature.

**Pattern observation:** the wiki's lineage / rename story for LiteRT is now triangulated from three eras of sources — Sep 2024 (this canonical announcement), Apr 2026 (LiteRT overview docs), and Apr 2026 (Android-specific sub-page). Combined with the [release notes](sources/2026-05-02-ml-kit-release-notes.md) and the [May 2025 ML Kit GenAI APIs launch](sources/2025-05-20-on-device-genai-apis-blog.md), the historical record on Google's on-device AI rename + sequel events (TFLite→LiteRT in Sep 2024; AI Edge SDK→ML Kit GenAI APIs in May 2025; Prompt API migration in Oct 2025) is mature.

**NNAPI absence pattern:** still absent across all 16 sources, including this canonical TFLite-era rename announcement that historically would have referenced NNAPI prominently. The functional supersession is unambiguous; the formal-deprecation status remains undocumented in any sourced material.

**Per no-stubs:** No new entity for `ai-edge-torch` (named tool, one mention with one description). No new entity for TFLite Model Maker (one mention, kept-at-PyPI status). No new entity for TensorFlow.js (out of wiki scope, declared independent at rename).

## [2026-05-02] ingest | LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)

URL: https://developers.googleblog.com/litert-the-universal-framework-for-on-device-ai/. Publication-dated **2026-01-28**. Authors: Lu Wang (SWE), Chintan Parikh (PM), Jingjiang Li (SWE), Terry Heo (SWE). Snapshot at `raw/2026-01-28-litert-universal-framework-blog.md`. Source page at `wiki/sources/2026-01-28-litert-universal-framework-blog.md`.

**LiteRT GPU + NPU acceleration production-graduation announcement.** Most consequential outcome: a significant refinement to the wiki's runtime-paths picture.

No new entity pages.

Major updates to 2 entity pages:
- **LiteRT** — production graduation of GPU + NPU on 2026-01-28 (preview at Google I/O '25); concrete performance (1.4× GPU vs TFLite; up to 100× NPU vs CPU; Gemma 3 vs llama.cpp on NPU 3× decode); ML Drift sharpened ("next-generation GPU engine"); GPU code sample with `kLiteRtHwAcceleratorGpu`, `TensorBuffer::CreateFromGlBuffer`, `GetAhwb()` for AHardwareBuffer access; full GitHub repo inventory; async + zero-copy interop.
- **LiteRT-LM** — characterization significantly sharpened: "specialized orchestration layer built on top of LiteRT to manage LLM-specific complexities." **Refines the wiki's parallel-paths framing**: LiteRT-LM is **also** Google-internal infrastructure for Nano on Chrome and Pixel Watch. AICore is specifically the Android-phone Nano substrate, not the universal Nano runtime. Pre-converted open-weight LLM ecosystem on Hugging Face (Gemma 3, Qwen, Phi, FastVLM); `github.com/google-ai-edge/LiteRT-LM`.

Minor updates:
- **Gemini Nano** — multi-surface deployment table: Android phones via AICore + GenAI APIs; Chrome via LiteRT-LM; Pixel Watch via LiteRT-LM.
- **AICore** — scope note added at top of page: AICore is specifically the Android-phone Nano substrate; LiteRT-LM serves Nano on Chrome and Pixel Watch.
- **AI Edge Gallery** — iOS TestFlight added (was Android Play Store only per Apr 2026 source).
- **Google AI Edge** — coordinated 2026-01-28 brand-level launch event noted (LiteRT GPU/NPU production + Prompt API beta + Speech Recognition alpha all on the same day).

Updates to overview: **major refactor of the parallel-paths section into a three-runtime picture** (LiteRT classical ML / LiteRT-LM LLMs / AICore Android-phone Nano). Coordinated 2026-01-28 launch event entry in Historical timeline. NNAPI absence noted across now 17 sources.

**Resolved / partially resolved open questions:**
- **Gemini Nano multi-surface deployment** — Chrome and Pixel Watch use LiteRT-LM; Android phones use AICore. Refines the wiki's prior framing.
- **LiteRT-LM characterization** — "specialized orchestration layer." Sharper than prior wiki phrasing.
- **Concrete LiteRT performance numbers** — first sourced (1.4× GPU vs TFLite; up to 100× NPU vs CPU).
- **Open-weight LLM ecosystem on LiteRT-LM** — Gemma 3, Qwen, Phi, FastVLM.
- **GitHub repo for LiteRT-LM** — `github.com/google-ai-edge/LiteRT-LM`.
- **AI Edge Gallery cross-platform distribution** — Android Play Store + iOS TestFlight (was Android-only in wiki).
- **2026-01-28 was a coordinated launch event** — three brand-level products (LiteRT GPU/NPU, Prompt API beta1, Speech Recognition alpha1) ship the same day.

**New / refined open questions:**
- **Diffusion model support in LiteRT** — Sep 2024 rename promised; still not delivered as of Jan 2026.
- **Google I/O '25 specifics** — preview content not detailed; could be ingested separately.
- **Pixel Watch + Nano integration mechanics** — how does LiteRT-LM run on a wearable?
- **Chrome + Nano integration** — relationship between Chrome built-in AI APIs and LiteRT-LM's role on Chrome.
- **Other Google products beyond Chrome + Pixel Watch** that use LiteRT-LM for Nano.
- **AICore vs LiteRT-LM scope on non-Android-phone surfaces** — does AICore play any role on Chrome or Pixel Watch, or is LiteRT-LM the sole runtime there?

**Pattern observation:** the wiki's runtime-paths model has matured from "two parallel paths" to a more nuanced "three paths" picture (classical ML / LLMs / Android-phone Nano), with LiteRT-LM straddling the developer/Google-internal boundary. The 2026-01-28 coordinated launch event suggests the Google AI Edge team treats these products as a unified family — LiteRT acceleration, GenAI APIs, and Speech Recognition graduated together.

**NNAPI absence pattern:** still unmentioned across all 17 sources, including this Jan 2026 production-graduation announcement that explicitly discusses GPU and NPU acceleration paths. The functional supersession is unambiguous.

**Per no-stubs:** No new pages for Gemma 3, Qwen, Phi, FastVLM (each a one-mention pre-converted model); no new pages for Pixel Watch (one mention as a Nano deployment surface); no new page for Google I/O '25 (one reference); no new page for ML Drift (still GPU engine without API detail).

**Next-source priorities:**
- #1: `developer.android.com/ai/aicore` — AICore distribution mechanism still the wiki's biggest open question.
- #2: A per-API ML Kit doc (Proofreading, Rewriting, Image Description, or Speech Recognition).
- #3: The dedicated LiteRT-LM docs (`/edge/litert-lm`, `/edge/litert/next/litert_lm_npu`).
- #4: A vendor NPU SDK overview (Qualcomm QNN, MediaTek NeuroPilot).
- #5: Google I/O '25 keynote / sessions for the LiteRT GPU/NPU preview context.

## [2026-05-02] ingest | LiteRT main GitHub repository (`google-ai-edge/LiteRT`, fetched 2026-05-02)

URL: https://github.com/google-ai-edge/LiteRT. Continuously updated; latest release **v2.1.4 (Apr 13, 2026)**. Snapshot at `raw/2026-05-02-github-litert-repo.md`. Source page at `wiki/sources/2026-05-02-github-litert-repo.md`.

Different source type than docs — repo metadata + README. Modest yield with a few useful new data points.

No new entity pages.

Updates:
- **LiteRT** — added Repository section (Apache-2.0 license, C++ 71%, Bazel build, 2.3k stars); updated Android version history with v2.1.4 (Apr 2026, latest 2.x); noted source-tree coexistence of `litert/` and `tflite/` directories as concrete backward-compatibility evidence; expanded NPU vendor section with "Coming soon" list (Intel, Broadcom, Raspberry Pi, ANE, Google Tensor mainline); flagged `litert-torch` vs `ai-edge-torch` cross-source ambiguity; added LiteRT codelab reference.
- **LiteRT-LM** — confirmed canonical lowercase URL casing (`github.com/google-ai-edge/litert-lm`).

Updates to overview: "Coming soon" NPU vendors added to open-questions (first wiki sourcing of Intel, Broadcom, Raspberry Pi, ANE for LiteRT NPU support); `litert-torch` vs `ai-edge-torch` cross-source ambiguity flagged; LiteRT version progression updated to v2.1.4. NNAPI absence note refreshed (now 18 sources).

**Resolved open questions:**
- **Latest LiteRT version** — v2.1.4 (Apr 13, 2026). v2.1.x has been actively patched (4 point releases since v2.1.0 in late 2025).
- **LiteRT license** — Apache-2.0 confirmed.
- **Source-tree backward compatibility** — `tflite/` directory coexists with `litert/`. Concrete evidence of the Sep 2024 "code unchanged" guarantee.
- **`litert-lm` GitHub repo URL canonical casing** — lowercase.
- **NPU vendor expansion roadmap** — Intel, Broadcom, Raspberry Pi, ANE on the "coming soon" list.

**New / refined open questions:**
- **`litert-torch` vs `ai-edge-torch`** — cross-source ambiguity between the two repo URLs. Same repo? Different repos with overlapping scope?
- **When do "Coming soon" NPU vendors land?** No timeline given.
- **What does Google Tensor "Coming soon"** mean in the LiteRT NPU matrix vs the existing Tensor ML SDK experimental-access path?
- **LiteRT v2.1.x patch-release notes** — v2.1.0 → v2.1.1 → v2.1.2 → v2.1.3 → v2.1.4 progression; what changed each step? Not yet sourced.

**Pattern observation:** GitHub repo as a source type has different value than documentation pages. The README content largely overlaps with the docs (and is consistent with them); the unique value is in repo metadata (license, structure, version progression, contributor activity, dependencies/patches) that doesn't appear in user-facing docs. Future repo ingests should focus on those unique signals rather than re-extracting README content the docs already cover.

**NNAPI absence pattern:** still unmentioned across all 18 sources, including the LiteRT main repo README. The functional supersession is unambiguous.

**Per no-stubs:** No new entities for Intel / Broadcom / Raspberry Pi / ANE NPU support (each a "coming soon" marker without further detail). No new entity for the LiteRT codelab. No new entity for `litert-torch` separate from `ai-edge-torch` until the relationship is sourced.

## [2026-05-02] ingest | MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, page-dated 2026-03-31)

URL: `https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference` (canonical). Original URL `https://developers.google.com/mediapipe/solutions/genai/llm_inference` returned a 301 redirect — confirms the same URL canonicalization pattern as `lite/...` → `litert/...` for LiteRT, now extended to `developers.google.com/mediapipe/...` → `ai.google.dev/edge/mediapipe/...`. Page-reported "last updated" 2026-03-31. Snapshot at `raw/2026-03-31-mediapipe-llm-inference.md`. Source page at `wiki/sources/2026-03-31-mediapipe-llm-inference.md`.

**The wiki's first sourced declarative deprecation event.** Brent and I discussed whether to file given the source's primary subject is deprecated for the wiki's Android scope; decision was to file with **narrower-than-originally-proposed scope** — capture the deprecation event itself, the LiteRT-LM successor positioning, and the wiki-current resolutions, but skip deep deprecated-API surface documentation that would give outsized weight to a deprecated Android path.

No new entity pages.

Major update:
- **LiteRT-LM** — positioned as the **explicit Android/iOS successor** to MediaPipe LLM Inference (first sourced declarative migration target). Added Developer-facing LoRA fine-tuning section (resolves a long-standing wiki open question — Aug 2025 had positioned LoRA as Google-internal task adaptation; this confirms developers can also do their own attention-layer LoRA on Gemma / Phi base models).

Minor updates:
- **MediaPipe Tasks** — brief LLM Inference deprecation sub-section (3-4 lines, no full API tables): Web GA, Android+iOS deprecated, migrate to LiteRT-LM, historical class name (`LlmInference`).
- **Gemini Nano** — Gemma family expansion: Gemma-3n (E2B/E4B multimodal), Gemma-3 1B, Gemma-2 2B added to relationship-to-Gemma section. Notable: Gemma-3n is multimodal (text + image + audio input).
- **LiteRT** — `litert-torch` characterization sharpened ("early development, unstable API") — distinct from stable `ai-edge-torch`. Cross-source ambiguity from prior repo ingest **resolved**.

Updates to overview: Historical timeline gets first deprecation event (date "by 2026-03-31"); developer-facing LoRA resolution; URL redirect pattern note extended to MediaPipe; NNAPI absence noted across now 19 sources.

**Resolved open questions:**
- **First sourced deprecation event** — establishes precedent for how the wiki records deprecations (deprecation entry + successor cross-link + Historical timeline entry).
- **Developer-facing LoRA on Nano-class models** — sourced. Apps can ship attention-layer LoRA-fine-tuned models alongside base. GPU-only, attention-layers-only.
- **`litert-torch` vs `ai-edge-torch`** — resolved as different repos with different maturity. `ai-edge-torch` stable; `litert-torch` early development.
- **`.task` model format** — first sourced (traditional MediaPipe bundle, coexists with `.litertlm`).
- **PyTorch conversion hardware** — Linux + ≥64 GB RAM, CPU-only (first sourced developer-side hardware requirement).
- **URL canonicalization pattern** — extends from `lite/...` → `litert/...` to also include `developers.google.com/mediapipe/...` → `ai.google.dev/edge/mediapipe/...`.

**New / refined open questions:**
- **Web LLM Inference deprecation timing** — Web is exempt; when (if ever) will it migrate?
- **Migration mechanics** for moving an existing MediaPipe LLM Inference Android app to LiteRT-LM — code-shape differences, perf differences? Not detailed in this source.
- **Developer-facing LoRA in LiteRT-LM directly** — this source documents LoRA via the deprecated MediaPipe API; whether the same surface exists in LiteRT-LM (the recommended successor) is implied but not directly sourced.

**Editorial pattern observation:** Brent paused to ask whether to file a source whose primary subject is deprecated. The discussion produced an explicit principle for the wiki's source-policy: **file when the source resolves wiki-current questions or records canonical lineage, even if its primary subject is deprecated.** The Oct 2024 launch post is the same precedent — describes a state largely superseded, but kept for canonical history. Recorded the principle on the source page itself for future reference.

**NNAPI absence pattern:** still unmentioned across all 19 sources. Including this declarative-deprecation source — a moment when one would naturally cite the relationship to NNAPI (e.g. "deprecated in favor of NNAPI" or similar) — and NNAPI doesn't appear. The functional supersession via LiteRT's modern delegate framework is unambiguous.

**Per no-stubs:** No new entities for Gemma-3n / Gemma-3 1B / Gemma-2 2B (each fold into Gemini Nano page's Gemma family section). No new entity for `mediapipe-samples` repo (one mention). No new entity for the GenAI Prohibited Use Policy (one URL reference).

## [2026-05-02] ingest | MediaPipe LLM Inference Android sub-page (deep-dive; minimal review)

URL: https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android (canonical; redirected from `developers.google.com/mediapipe/...` — same URL canonicalization pattern). Page-reported "last updated" 2026-03-31. Snapshot at `raw/2026-03-31-mediapipe-llm-inference-android.md`. Source page at `wiki/sources/2026-03-31-mediapipe-llm-inference-android.md`.

**Low-yield ingest, filed minimally per the editorial principle established last ingest.** This is the Android-specific deep-dive of the [MediaPipe LLM Inference parent page](sources/2026-03-31-mediapipe-llm-inference.md) — same deprecation notice, same recommendation to migrate to LiteRT-LM, deeper API mechanics that the wiki has explicitly chosen not to deep-document for deprecated paths.

No new entity pages. Single minor update:
- **MediaPipe Tasks** — added Gradle artifact (`com.google.mediapipe:tasks-genai:0.10.27`) for the deprecated path; noted that the Android sub-page also fails to provide migration tooling — confirming the migration-mechanics gap as a persistent docs absence.

Updates to overview: NNAPI absence count incremented to 20 sources; migration-tooling-undocumented observation added to open questions.

**Resolved (negative result):**
- **Migration tooling from MediaPipe LLM Inference Android to LiteRT-LM** — confirmed undocumented even on the Android-specific deep-dive page.

**Captured for historical record:**
- **Gradle artifact for the deprecated MediaPipe LLM Inference Android path** — `com.google.mediapipe:tasks-genai:0.10.27`. Useful for brownfield-app identification only; new code should not target.

**Editorial precedent (low-yield deep-dive ingests):** When a deep-dive sub-page of an already-filed deprecated parent has only marginal new content, **file thin**:
- Source page (kept short, with explicit "low marginal value" framing).
- Raw snapshot (likewise short).
- Capture only the data points that the parent didn't have (here: Gradle artifact + audio format + migration-gap confirmation).
- Do NOT deep-document the deprecated API surface (configuration tables, code samples, multimodal mechanics) — the wiki's editorial principle for deprecated content applies.

**Pattern:** This sets the precedent for handling future ingests of the form "deep-dive sub-page of an already-filed deprecated parent." The wiki keeps a record of the review and the marginal data without creating maintenance burden via deep API documentation that no developer should target.

**NNAPI absence pattern:** still unmentioned across all 20 sources, including this Android-specific deep-dive of a deprecated API.

**Per no-stubs:** No new pages or entities. The single new substantive data point (the Gradle artifact) lives inline on `mediapipe-tasks.md` in the existing deprecation sub-section.

## [2026-05-02] ingest | MediaPipe Solutions guide (ai.google.dev / Google AI Edge, 2025-09-09)

URL: https://ai.google.dev/edge/mediapipe/solutions/guide (canonical; 301 redirect from `developers.google.com/mediapipe/solutions/guide`). Page-reported "last updated" 2025-09-09. Snapshot at `raw/2025-09-09-mediapipe-solutions-guide.md`. Source page at `wiki/sources/2025-09-09-mediapipe-solutions-guide.md`.

Modest-to-good yield. The umbrella overview meaningfully refines the wiki's MediaPipe structure understanding.

No new entity pages.

Major update:
- **MediaPipe Tasks** — expanded with: Solutions umbrella context (Solutions = Tasks + Models + Model Maker + Studio); full 23-task catalog grouped by vision (12)/text (3)/audio (1)/GenAI (3); first wiki mention of RAG and Function Calling as MediaPipe GenAI tasks; Model Maker scope refined (6 of 23 tasks, not universal); cross-platform support matrix (all 23 → Android/Web/Python; 15 → iOS; audio + GenAI excluded from iOS); legacy deprecations as historical footnote (Box Tracking, Objectron, KNIFT, AutoFlip — pre-2023).

Minor update:
- **Google AI Edge** — refined the MediaPipe section to reflect the four-component Solutions structure.

Updates to overview: MediaPipe RAG / Function Calling deprecation-status added as a new open question (their status vs LLM Inference Android/iOS deprecation is ambiguous); MediaPipe Solutions umbrella framing refined; NNAPI absence count incremented to 21 sources.

**Resolved open questions:**
- **MediaPipe Solutions structure** — sourced as a four-component umbrella (Tasks + Models + Model Maker + Studio).
- **Full task catalog** — 23 tasks across vision/text/audio/GenAI.
- **Model Maker scope** — 6 of 23 tasks; minority customization tool, not universal.
- **iOS coverage gap** — 15 of 23 tasks; audio + GenAI tasks excluded from iOS.

**New / refined open questions:**
- **RAG and Function Calling deprecation status on Android/iOS** — three plausibilities: shared deprecation with LLM Inference, only LLM Inference deprecated, or never had Android/iOS support to begin with. Future per-task ingests would resolve.
- **Twenty-third vision task** — extraction said 13 vision tasks but only 12 individually named. One missing identification.
- **MediaPipe Studio, Models, Model Maker as standalone entities** — each has one-mention sourced descriptions; future per-tool sources would justify pages.

**Pattern observation:** the wiki's MediaPipe entity content has matured from "thin LLM Inference focus" to "umbrella Solutions structure with full task catalog." `mediapipe-tasks.md` is now the wiki's most substantive coverage of the MediaPipe surface — but the entity name is slightly inaccurate (it actually documents Solutions-as-umbrella, not just Tasks-as-sub-product). The wiki keeps the existing page name for continuity rather than renaming.

**NNAPI absence pattern:** still unmentioned across all 21 sources.

**Per no-stubs:** No new pages for MediaPipe Studio / Models / Model Maker / RAG / Function Calling — each one-mention here. No new pages for legacy MediaPipe deprecations (out of wiki scope, support ended pre-2023). Future per-tool or per-task sources would justify pages.

## [2026-05-02] ingest | Android developer AI Reference page (Google AI Edge SDK Reference, page-dated 2024-12-21)

URL: https://developer.android.com/ai/reference. Page-reported "last updated" **2024-12-21**. Snapshot at `raw/2024-12-21-android-developer-ai-reference.md`. Source page at `wiki/sources/2024-12-21-android-developer-ai-reference.md`.

**Important framing correction:** the WebFetch extraction characterized the documented `com.google.ai.edge.aicore` package as proof that the **AICore Android system service** has a public developer API. **This is wrong** — the package is the [AI Edge SDK](entities/ai-edge-sdk.md) package namespace, not the [AICore](entities/aicore.md) system service. The wiki has been correct to keep these separate (they share "aicore" in their naming). The misinterpretation is recorded explicitly on the source page as a precedent for future ingests.

The page itself is the **API reference index for the Oct 2024 AI Edge SDK** (since superseded by ML Kit GenAI APIs). Page is dated Dec 2024 — predates the May 2025 rebrand by ~5 months — but is still live on `developer.android.com` as of fetch (May 2026).

No new entity pages.

Major update:
- **AI Edge SDK** — added Class hierarchy section enumerating the full launch-state package contents: `Candidate`, `Content` (+ `Content.Builder`, `Content.Companion`), `ContentKt`, `DownloadConfig`, `GenerateContentResponse`, `GenerationConfig` (+ `Builder`, `Companion`), `GenerationConfigKt`, `GenerativeModel`, `PartKt`, `TextPart` classes; `DownloadCallback`, `Part` interfaces; seven exceptions (`ConnectionException`, `DownloadException`, `GenerativeAIException`, `InferenceException`, `PreparationException`, `TokenizationException`, `UnknownException`); three annotations (`Candidate.FinishReason`, `Content.Role`, `GenerativeAIException.ErrorCode`); plus `GenerativeModelFutures` Java async wrapper. Noted that the reference page is still live well past the rebrand → weak evidence the legacy artifact remains documented (and presumably still published, though deprecated).

Minor updates:
- **Prompt API** — added inherited-class-hierarchy cross-reference: the launch-state class hierarchy from the AI Edge SDK predecessor survived the Gradle namespace migration intact (confirmed by class-name overlap with the Apr 2026 Gemma 4 source's `GenerativeModel`, `Content`, `GenerationConfig` builders).
- **GenAI APIs** — clarified the class-hierarchy lineage at the lineage section: current `com.google.mlkit:genai-prompt` likely inherits the AI Edge SDK's class hierarchy. Noted the divergence between the AI Edge SDK's seven exception classes and the per-task APIs' single `GenAiException` model — error model evolution is plausible but not declaratively sourced.

Updates to overview: artifact-status open question refined with the weak-evidence reading (legacy reference page still live → plausibly still-published-but-superseded). State-of-wiki source count incremented to 22.

**Resolved open questions (partial):**
- **Class hierarchy of the Oct 2024 AI Edge SDK** — fully enumerated. The wiki's `ai-edge-sdk.md` previously had only launch-era code samples; now has the full package contents.
- **Class-hierarchy continuity Oct 2024 → today** — strong evidence: same `GenerativeModel`, `Content` (+ Builder), `GenerationConfig` (+ Builder), `GenerateContentResponse`, `Candidate`, `Part`, `TextPart` classes from Dec 2024 reference and Apr 2026 Gemma 4 source. Class-hierarchy survived the Gradle namespace migration intact.
- **Java async support** — sourced (`GenerativeModelFutures` in `com.google.ai.edge.aicore.java`). Suggests the rebranded `com.google.mlkit:genai-prompt` likely retains a Java-async wrapper.
- **`com.google.ai.edge.aicore:aicore` artifact status** — moved from "no signal" to "weak evidence: legacy reference page still live as of May 2026, ~17 months past the rebrand." Not declarative confirmation; plausibility evidence only.

**New / refined open questions:**
- **Whether the seven AI Edge SDK exception classes survive in current `com.google.mlkit:genai-prompt`** — not directly sourced. Apr 2026 Summarization page has only single `GenAiException` with `ErrorCode` enum; could indicate either (a) per-task APIs collapsed exceptions while Prompt API kept them, or (b) the seven were collapsed into one across the family.
- **Per-class method signatures** for `GenerativeModel`, `Content.Builder`, `GenerationConfig.Builder`, etc. — only class names extracted; method-level surface lives on per-class sub-pages (`/ai/reference/com/google/ai/edge/aicore/[ClassName]`) which were not fetched.

**Editorial pattern observation:** This is the wiki's first ingest where the WebFetch extraction's interpretive framing was substantively wrong (conflating the AI Edge SDK package namespace with the AICore Android system service). The wiki's prior careful disambiguation of the two entities saved us from filing wrong content. Recorded the misinterpretation explicitly on the source page so future-you reading the source page doesn't reinforce the same conflation. **Editorial precedent: when a tool extraction conflates entities the wiki has already disambiguated, record the conflation explicitly on the source page rather than silently filtering it out** — future ingests of similarly-worded sources should land on the same disambiguation rather than re-litigate.

**NNAPI absence pattern:** still unmentioned across all 22 sources, including this AI Edge SDK class-reference page.

**Per no-stubs:** No new entities. Class names enumerated as in-line content on `ai-edge-sdk.md` rather than as separate pages — they're API surface elements, not standalone wiki entities.

## [2026-05-02] ingest | google-ai-edge GitHub organization page (fetched 2026-05-02)

URL: https://github.com/google-ai-edge. Fetched via WebFetch extraction. Snapshot at `raw/2026-05-02-github-google-ai-edge-org.md`. Source page at `wiki/sources/2026-05-02-github-google-ai-edge-org.md`.

**Org-level inventory page.** Modest-to-good yield with two genuine wiki-new findings: a quantization tool (`ai-edge-quantizer`, the first sourced quantization tooling — quantization is in CLAUDE.md scope) and three previously-unsourced repo names (`ai-edge-quantizer`, `litert-samples`, `mediapipe-samples-web`). Plus a meaningful refinement to the wiki's `ai-edge-torch` vs `litert-torch` reading.

**Org page facts:** 12 total public repos, 10 visible in the listing (page states "Showing 10 of 12 repositories"). All 10 visible repos active April-May 2026 — no archived/deprecated repos visible.

**Star counts at fetch (May 2026):**
- `mediapipe` — 35,038⭐ (highest, AI Edge org's flagship)
- `gallery` — 22,477⭐ (AI Edge Gallery)
- `LiteRT-LM` — 4,661⭐ (2× the LiteRT main repo's stars)
- `mediapipe-samples` — 2,681⭐
- `LiteRT` — 2,317⭐ (consistent with prior repo fetch)
- `model-explorer` — 1,458⭐
- `litert-torch` — 1,016⭐
- `litert-samples` — 294⭐
- `ai-edge-quantizer` — 129⭐
- `mediapipe-samples-web` — 17⭐

No new entity pages.

Major update:
- **Google AI Edge** — added Repository inventory section: 12 public repos under the org (10 visible), three-tier informal breakdown (Core / Tooling / Apps), full repo table with star counts and descriptions, notable patterns (mediapipe at 35k⭐ as flagship, LiteRT-LM 2× LiteRT stars, no vendor delegate repos, no archived repos visible, ai-edge-torch absent from visible 10).

Minor updates:
- **LiteRT** — refreshed Tooling section with org-page-sourced concrete data: `ai-edge-quantizer` description verbatim ("flexible post training quantization for LiteRT models", Python, 129⭐, May 2026 active); `litert-samples` Kotlin samples (294⭐); `litert-torch` star count (1,016⭐) and refreshed maturity reading; `ai-edge-torch` status now uncertain. Refined-open-question on `ai-edge-torch` vs `litert-torch`.
- **LiteRT-LM** — added Repo metrics section: 4,661⭐, 454 forks, C++, 2× the LiteRT main repo stars. Speculation: open-weight LLM ecosystem (Gemma 3, Qwen, Phi, FastVLM) draws community attention.
- **MediaPipe Framework** — `github.com/google-ai-edge/mediapipe` confirmed as canonical (35k⭐); strengthens "MediaPipe under AI Edge brand" framing. Source count 1 → 2.
- **AI Edge Gallery** — 22,477⭐, 2,219 forks, Kotlin (May 2026 active). Second-most-popular repo in the AI Edge org.

Updates to overview: added `ai-edge-torch` vs `litert-torch` distinction as a re-opened question; added repo-metrics open question for AI Edge Gallery / Quantizer / LiteRT-LM; new next-source priorities (#9: direct fetch of `ai-edge-torch` to settle the question; #10: `ai-edge-quantizer` README for first substantive quantization content). State-of-wiki source count incremented to 23.

**Resolved (or strengthened) open questions:**
- **MediaPipe brand consolidation** — `github.com/google-ai-edge/mediapipe` (35k⭐) strengthens the wiki's existing "MediaPipe lives under the AI Edge brand" framing. Star count consistent with this being the primary canonical repo.
- **AI Edge Gallery canonical home** — `github.com/google-ai-edge/gallery`, 22.5k⭐ (second-largest in the org).
- **First sourced quantization tool** — `ai-edge-quantizer`. Quantization is in CLAUDE.md scope; no concept page yet but the tool is now sourced.
- **Three new repo names** in the wiki: `ai-edge-quantizer`, `litert-samples`, `mediapipe-samples-web`.

**New / refined open questions:**
- **`ai-edge-torch` vs `litert-torch` distinction — re-opened.** The Mar 2026 source's "stable vs early development" framing is partially inconsistent with this fetch's signals (1k⭐, production-style description, May 2026 active). `ai-edge-torch` not in visible 10 repos — could be among the 2 hidden, hosted under a different org, or renamed. Direct fetch of `github.com/google-ai-edge/ai-edge-torch` would resolve.
- **2 hidden repos in the org** — what are they? Could be archived, low-priority, or pagination-related. Inventory completeness flagged.
- **Why is LiteRT-LM 2× the popularity of LiteRT main?** Speculation: open-weight LLM ecosystem on Hugging Face draws disproportionate attention to LiteRT-LM specifically. Not declarative.

**Editorial pattern observation: org-page meta-source.** GitHub org pages give different value than per-repo or per-doc pages — they're inventory pages rather than substantive content. Filed thinly per the existing low-yield-deep-dive precedent: source page captures the data points (star counts, repo names, descriptions), entity-page updates carry the implications. The unique value is in cross-repo comparison (LiteRT-LM 2× LiteRT main; mediapipe most popular in org; gallery second), not in any single repo's depth.

**NNAPI absence pattern:** still unmentioned across all 23 sources, including this org-level inventory.

**Per no-stubs:** No new entities for `ai-edge-quantizer`, `litert-samples`, or `mediapipe-samples-web` — each one description sourced, not enough material for dedicated pages. They live as inline mentions on parent pages until deeper sources arrive.

**Concept-page candidate noted:** Quantization is in CLAUDE.md scope but has no concept page. The `ai-edge-quantizer` mention is a thin trigger; holding off until a quantization-techniques source (technique guide, blog post) gives substantive content.

## [2026-05-02] ingest | google-ai-edge/gallery GitHub repo README (fetched 2026-05-02)

URL: https://github.com/google-ai-edge/gallery. Fetched via WebFetch extraction. Snapshot at `raw/2026-05-02-github-google-ai-edge-gallery.md`. Source page at `wiki/sources/2026-05-02-github-google-ai-edge-gallery.md`.

**Repo-level deep-dive of the AI Edge Gallery app.** Solid yield: README gives the wiki its first substantive content on Gallery's app architecture, distribution channels, use cases, and project status. **Two genuinely wiki-new findings:** iOS distribution evolved from TestFlight to App Store between the wiki's Jan 2026 source and this fetch, and FunctionGemma 270m (a 270M-parameter Gemma fine-tune for action/tool-calling tasks) is the first wiki sourcing of FunctionGemma.

No new entity pages.

Major update:
- **AI Edge Gallery** — substantial expansion: Repo metadata section (Apache 2.0, Kotlin 91.3%, latest release 1.0.12 / Apr 24 2026, 20 releases); Project status ("experimental Beta release"); Platform support (Android 12+ / iOS 17+ — first sourced min OS versions); Distribution channels section (Play Store + App Store + direct APK from GitHub); Featured model and use cases (Agent Skills / AI Chat with Thinking Mode / Ask Image / Audio Scribe / Prompt Lab / Mobile Actions / Tiny Garden / Model Management); Model loading section (Hugging Face on-demand, not bundled — resolves wiki open question); Hardware acceleration section (LiteRT runtime, no CPU/GPU/NPU detail in README); Repo source-tree (with iOS-directory caveat). Refined positioning to dual-role: open-source-LLM showcase + CPU-fallback testing surface.

Minor update:
- **Gemini Nano** — added FunctionGemma 270m row to Gemma family inventory table; family-trend note refined to acknowledge sub-billion-parameter task-specific fine-tunes alongside standard size classes.

Updates to overview: source count incremented to 24; Gallery distribution evolution observation; FunctionGemma 270m as a new sourced Gemma family member.

**Resolved open questions on Gallery:**
- **Repo same code as Play Store app?** — partially resolved (May 2026 README implies yes; iOS directory location uncertain).
- **Models bundled vs on-demand?** — **resolved.** On-demand from Hugging Face, custom model support included.
- **First sourced minimum OS versions** — Android 12+, iOS 17+.
- **First sourced project status label** — "experimental Beta release."
- **First sourced license** — Apache 2.0.
- **First sourced concrete release version + date** — 1.0.12 (Apr 24 2026).
- **First sourced App Store ID** — iOS `6749645337`.
- **Distribution evolution** — TestFlight → App Store between Jan and May 2026 (exact transition date not pinpointed; both claims preserved in the wiki with their dates per the no-silent-overwrite rule).

**New / refined open questions:**
- **iOS source-tree location** — no `iOS/` directory visible in the repo top-level extraction. Could be a separate repo, KMP-style shared sources, or extraction artifact.
- **`Function_Calling_Guide.md` in repo** — Gallery has a documented function-calling integration; relationship to MediaPipe's Function Calling task (status unclear on Android/iOS) is not sourced.
- **CPU-fallback Gradle artifact** — whether the Gallery's CPU implementation is also available to non-Gallery apps via a Gradle artifact is not addressed.
- **Privacy / PCC isolation** — generic "100% On-Device" claim in README does not reference PCC. Whether Gallery shares AICore's PCC isolation remains open.
- **AICore vs Gallery CPU performance comparison** — still not sourced.

**FunctionGemma 270m — wiki-new model variant.**
- 270M parameters (sub-billion scale, smaller than the standard 1B / 2B / E2B / E4B size classes).
- Action / tool-calling fine-tune.
- Used internally by Gallery's Mobile Actions and Tiny Garden features.
- Inline mention on `gemini-nano.md` Gemma family table per no-stubs rule.

**Editorial pattern observation:** TestFlight → App Store distribution evolution is a textbook case for the wiki's "flag contradictions, don't silently overwrite" rule. The Jan 2026 source said TestFlight; the May 2026 README says App Store. Both claims preserved with their dates so the lineage stays visible. Future-you reading the wiki sees "as of Jan 2026 it was TestFlight; as of May 2026 it was App Store" rather than just "App Store" with no provenance.

**NNAPI absence pattern:** still unmentioned across all 24 sources, including the Gallery README — even though Gallery is an Android-first app with explicit hardware-acceleration framing. The functional supersession via LiteRT remains unambiguous.

**Per no-stubs:** No new entities for FunctionGemma (one mention with one description), Agent Skills / Mobile Actions / Tiny Garden (app-level features rather than wiki-domain artifacts), or any of Gallery's individual showcased capabilities.

## [2026-05-02] ingest | googlesamples/mlkit `android/genai/` directory (fetched 2026-05-02)

URL: https://github.com/googlesamples/mlkit/tree/master/android/genai. Fetched via WebFetch extraction (directory tree + README only; source files not extracted at this depth). Snapshot at `raw/2026-05-02-googlesamples-mlkit-genai-android.md`. Source page at `wiki/sources/2026-05-02-googlesamples-mlkit-genai-android.md`.

**Inventory-level fetch.** Low marginal value beyond confirming sample inventory. Filed thin per the editorial precedent set by the MediaPipe LLM Inference Android sub-page ingest.

**What this fetch confirms:**
- Official ML Kit samples repo at `github.com/googlesamples/mlkit` (4.2k⭐, 3.1k forks, Apache 2.0). **First wiki sourcing of this repo.**
- `android/genai/` directory uses a **single monolithic `app/` module** for all demonstrated APIs (not per-API submodules).
- README ("ML Kit GenAI APIs Quickstart") demonstrates **5 of 6** GenAI APIs: Image Description, Proofreading, Rewriting, Summarization, Prompt.
- **Speech Recognition is absent** from the samples — consistent with its Alpha-vs-Beta status.

No new entity pages.

Minor updates:
- **GenAI APIs** — added Sample code section (official `googlesamples/mlkit/android/genai/` repo, single-app architecture, 5-of-6 coverage, Speech Recognition absence). Refreshed Rewriting per-API note with **"emoji" output style** (first sourced from the sample README's "formally, concise, or even with emojis" — vs the Apr 2026 hub's vaguer "different tones or styles").
- **Summarization API** — added Sample code section pointing to the canonical sample location.

Updates to overview: source count incremented to 25; sample-app observation added (5-of-6 coverage, Rewriting "emoji" detail). Added next-source priority #11 (per-API source files in the sample app).

**Resolved (or strengthened):**
- **Gradle dependency tree compatibility** — single-app architecture confirms the `com.google.mlkit:genai-*` artifacts coexist in one app's deps without conflicts. Not a deep finding but useful inventory-level architectural confirmation.
- **Rewriting output styles** — "emoji" added to sourced output modes (alongside "formally" and "concise"). Refines the Apr 2026 hub's vaguer "different tones or styles."

**New / refined open questions:**
- **Speech Recognition sample location** — does Speech Recognition have its own samples elsewhere, or have they not been written yet? Worth checking when Speech Recognition graduates from Alpha to Beta.
- **Per-API source-file paths** in `app/src/main/java/...` — exact file names not visible at this directory level. A follow-up fetch of `app/` (one level deeper) would surface the files. Listed as next-source priority #11.

**Editorial pattern observation:** This is the second case of a deliberately-low-yield ingest filed thin (the first was the MediaPipe LLM Inference Android sub-page). The pattern: when a fetch is at the wrong depth (one level too shallow to extract the actual content of interest), file what's there honestly and explicitly recommend the deeper follow-up rather than padding the source page with extracted-summary inferences.

**NNAPI absence pattern:** still unmentioned across all 25 sources. The official ML Kit GenAI sample app — a developer-facing artifact where one might expect platform-API documentation references — does not surface NNAPI either.

**Per no-stubs:** No new entity for `googlesamples/mlkit` (samples repo; not a wiki-domain entity in itself). The four feature APIs without dedicated wiki pages (Image Description, Proofreading, Rewriting, Speech Recognition) still don't have enough material — sample-existence is not equivalent to substantive per-API content. Holding off until the per-API ML Kit doc pages or per-API source files give code-level mechanics.

## [2026-05-02] ingest | Google I/O 2024 session: "Generative AI on mobile and web with Google AI Edge" (May 2024)

URL: https://io.google/2024/explore/18c47ed9-a8f7-4cd5-aec2-80457d839942/. Session card + abstract only — no transcript, slides, or video. Snapshot at `raw/2024-05-io-google-ai-edge-session.md`. Source page at `wiki/sources/2024-05-io-google-ai-edge-session.md`.

**Historical anchor source — pre-LiteRT-rename, pre-AI-Edge-SDK-launch.** Modest yield with three genuinely wiki-new findings, all timeline anchors:

1. **"Google AI Edge" brand active at May 2024 I/O.** Pushes the brand's earliest sourced event back from Sep 2024 (LiteRT rename) to May 2024 I/O — **at least 4 months earlier**. The session title positions the brand as already-established, not a debut. Significant correction: wiki had implicitly treated Sep 2024 as the brand's introduction; the brand was actually Google's pre-existing umbrella for cross-platform on-device ML.

2. **PyTorch-to-TensorFlow Lite converter announced at I/O 2024.** Unnamed in the abstract; later named `ai-edge-torch` at the Sep 2024 LiteRT rename. **4-month gap between announcement and naming.** Refines the wiki's `ai-edge-torch` historical timeline.

3. **MediaPipe Tasks pitched as primary GenAI deployment surface at May 2024 I/O.** Begins a **22-month arc** to the Mar 2026 deprecation of MediaPipe LLM Inference for Android/iOS (with LiteRT-LM as named successor). Important context: the deprecation wasn't a sudden switch — it was a multi-year evolution.

Three new speaker citations: **Aaron Karp** (Senior PM), **Cormac Brick** (Principal SWE, **Core Machine Learning** — first wiki sourcing of this Google org name), **Sachin Kotwani** (Group PM). None overlap with the wiki's other named authors (May 2025 launch trio, Sep 2024 rename "Google AI Edge team" byline, etc.). Different team / role split from the May 2025 launch.

No new entity pages.

Major update:
- **Google AI Edge** — added Brand history section anchoring the brand to May 2024 I/O at minimum. Refined Key facts to add "Earliest sourced brand event" alongside the rename event. Significant correction to brand narrative.

Minor updates:
- **LiteRT** — refactored PyTorch conversion tool section as a Timeline (May 2024 announcement → Sep 2024 named `ai-edge-torch` → Mar 2026 stable → May 2026 status uncertain).
- **MediaPipe Tasks** — refactored Historical context section to add Position at Google I/O 2024 sub-section; added Long arc to LLM Inference deprecation sub-section (22-month evolution).

Updates to overview: **Historical timeline extended back to 2024-05** with substantial entry (Google AI Edge brand active, PyTorch converter announced, MediaPipe Tasks as primary GenAI deployment surface, three speakers). Source count incremented to 26. Added brand-pre-dates-rename observation to "Confirmed" list.

**Resolved (or strengthened):**
- **Google AI Edge brand age** — predates Sep 2024 LiteRT rename by ≥4 months. Brand was developer-facing by May 2024 I/O.
- **PyTorch-to-TFLite converter origin** — May 2024 I/O announcement. 4-month gap to `ai-edge-torch` naming at Sep 2024 rename.
- **MediaPipe Tasks deprecation arc length** — 22 months from May 2024 I/O positioning to Mar 2026 LLM Inference deprecation for Android/iOS.
- **First wiki sourcing of "Core Machine Learning" Google org name** — via Cormac Brick's affiliation.

**New / refined open questions:**
- **Python authoring API** named at the I/O 2024 session — specific tool name not given. Could be Model Maker, MediaPipe Studio, or a separate Python tool. Worth checking against later sources.
- **Earlier brand events than May 2024** — brand was clearly already established at I/O 2024 (no debut framing); when did the "Google AI Edge" brand actually launch? Before May 2024 but date not pinpointed.
- **Date/time/duration of session** not on page — anchored only to "May 2024" via Google I/O 2024 event dates.

**Editorial pattern observation:** This is the wiki's first ingest of a session-card source (vs blog posts, doc pages, GitHub repos). Session cards are inherently inventory-level (title + abstract + speakers + maybe linked resources) — comparable to GitHub directory-tree fetches. **Filed thin** but with genuine timeline-anchor value. The yield-per-fetch tradeoff: session cards have low absolute information content but high marginal value when they push timeline anchors back, identify new authors/speakers, or surface naming-evolution gaps.

**NNAPI absence pattern:** still unmentioned across all 26 sources, including this pre-rename I/O 2024 session card. NNAPI was the dominant Android NN API at the time of I/O 2024 — its absence from this Google AI Edge session, even at this earlier point, is consistent with the wiki's reading of NNAPI's functional supersession.

**Per no-stubs:** No new entities for individual speakers (per the wiki's existing pattern of inline citations for named authors). No new entity for "Core Machine Learning" Google org (one mention with no further description). No new entity for the Python authoring API (not enough specificity).

## [2026-05-02] ingest | Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge (May 2024)

URL (video): https://www.youtube.com/watch?v=uWCX1h9YamI. Transcript manually pasted by Brent (WebFetch can't extract YouTube content). Snapshot at `raw/2024-05-io-google-ai-edge-session-transcript.md`. Source page at `wiki/sources/2024-05-io-google-ai-edge-session-transcript.md`.

**The wiki's highest-yield single ingest by content volume.** Verbatim transcript of the Google I/O 2024 session — pre-LiteRT-rename, pre-AI-Edge-SDK-launch — covering ~30 minutes of substantive technical content from Sachin Kotwani, Cormac Brick, and Aaron Karp.

**One new entity page (first time crossing no-stubs threshold via single ingest):**
- **Model Explorer** — graph visualization tool publicly released at I/O 2024. Substantive content: capabilities, distribution (Python package, Colab + standalone), tested up to 50,000 nodes, Waymo + Google Silicon team production users, XNNPACK demo with concrete speedup data.

**Major updates (4):**
- **MediaPipe Tasks** — restructured the LLM Inference section as a full lifecycle (March 2024 launch → May 2024 LoRA support → March 2026 Android/iOS deprecation). 24-month clean arc. **Major timeline correction: developer-facing LoRA pushed back ~22 months from Mar 2026 to May 2024.**
- **LiteRT** — TFLite 2017 launch year added; PyTorch beta + AI Edge Torch Generative API alpha + Qualcomm QNN delegate launches anchored to May 2024 with concrete details (70+ tested PyTorch models, 10% C++ benchmark, 5-year Qualcomm silicon coverage); XNNPACK first sourced as CPU library with concrete MobileNetV3 speedup data; PyTorch native deps (Torch Export / PT to E / Core A10) added; Production use cases section added (Google Photos / YouTube Shorts / Shopify / Niantic / Adobe); stack scale numbers (100k+ apps / 2.7B devices / 1T daily invocations).
- **Gemini Nano** — Tensor G3 chip first sourced; Pixel 8 (in addition to Pixel 8 Pro) running Nano; limited Android developer access by May 2024 (~5 months before Oct 2024 broad access via AI Edge SDK); Gemma 7B + TinyLlama added to Gemma family table.
- **Google AI Edge** — brand likely **debuted publicly at May 2024 I/O** (sharper framing vs prior "active by"); four major launches enumerated (PyTorch beta, AI Edge Torch Generative API alpha, Model Explorer, Qualcomm QNN delegate); three Google org names sourced ("Google AI Edge platform" / "Core Machine Learning" / "Google Silicon team"); early-access partners (Shopify with Mustafa contact, Niantic, Adobe).

**Minor update:**
- **LiteRT-LM** — TinyLlama added to runnable LLM family.

Updates to overview: Historical timeline now starts at **2017** (TFLite original launch) with a substantial 2024-05 entry covering all four I/O 2024 launches, three Google org names, early-access partners, scale numbers, hardware first sourcings, and the Gemini Nano May 2024 limited-Android-access framing. Source count incremented to 27. State-of-wiki: 23 entities (Model Explorer added). Multiple new "Confirmed" observations added.

**Resolved (or major timeline corrections):**
- **Developer-facing LoRA timeline** — pushed back from Mar 2026 to May 2024 (~22-month correction). The wiki's prior framing had positioned LoRA as Google-internal (Aug 2025) → developer-facing at Mar 2026 deprecation event. Reality: developer-facing from May 2024 LoRA-support announcement at I/O 2024.
- **MediaPipe LLM Inference launch date** — anchored to March 2024 (Cormac: "in March, we released the MediaPipe LLM Inference API"). Wiki had no launch date previously.
- **MediaPipe LLM Inference lifecycle** — clean 24-month arc from March 2024 launch to March 2026 Android/iOS deprecation.
- **Google AI Edge brand origin** — likely debuted at May 2024 I/O (sharper than prior "active by" framing).
- **TFLite original launch year** — 2017 (first sourced).
- **Tensor G3 chip name** — first sourced specific Tensor SKU.
- **Pixel 8 running Nano** — wiki had Pixel 8 Pro only.
- **AI Edge Torch Generative API origin** — alpha launch at May 2024 I/O with 10% of C++ performance benchmark.
- **PyTorch beta for TFLite origin** — May 2024 I/O launch with 70+ tested models, Torch Export / PT to E / Core A10 dependencies.
- **Qualcomm QNN delegate launch** — May 2024 with 5-year Qualcomm silicon backward coverage.
- **First sourced shipping production use of PyTorch path** — Shopify on-device background removal for product images.
- **First sourced concrete TFLite-stack scale** — 100k+ Android apps, 2.7B devices, 1T+ daily interpreter invocations.
- **First sourced concrete XNNPACK speedup** — ~10× on MobileNetV3 (20ms → 2ms).
- **Three Google org names** — "Google AI Edge platform," "Core Machine Learning," "Google Silicon team."

**New / refined open questions:**
- **Earlier brand events than May 2024** — internal Google use of "Google AI Edge" branding may predate the public unveiling; not pinpointed.
- **Companion I/O 2024 talks not yet ingested:** "Android On-Device AI Under The Hood" (AICore/Nano deep-dive — would directly address wiki's biggest open question), "Practical On-Device AI" (Chrome AI APIs), "Gus's Gemma talk" (Gemma fine-tuning with LoRA in Keras). All are candidate next-source URLs.
- **Python authoring API specifically named at I/O 2024** — tool name not given; could be Model Maker, MediaPipe Studio, or something else. The transcript doesn't disambiguate.
- **Whether LoRA's May 2024 announcement was Android/iOS/web all at once** — transcript says "LLM Inference API now supports LoRA" without per-platform splits. Given the API's cross-platform launch, presumably all three at once.

**Editorial pattern observation: transcript-as-source has a different yield profile.** This is the wiki's first transcript ingest, and it yields more content per unit text than blog posts or doc pages. Why: transcripts capture verbal asides, demos with concrete numbers, partner mentions with named contacts, vision-statement quotes, and roadmap framing — things that get stripped from formal documentation. Recorded as an editorial precedent: **transcript sources are high-yield because they capture verbal content that doesn't make it into formal docs.** Future companion-talk transcripts (the three I/O 2024 talks above) would be similarly high-yield.

**NNAPI absence pattern: still unmentioned across all 27 sources, including this 30-minute pre-LiteRT-rename I/O 2024 transcript** — at a point when NNAPI was still the dominant Android NN API. The complete absence even in this verbal-content-rich source confirms NNAPI's functional supersession was already in motion by May 2024 within Google's framing.

**Per no-stubs:** No new entity for individual speakers (Aaron Karp / Cormac Brick / Sachin Kotwani — inline citations sufficient). No new entity for Qualcomm QNN delegate or Qualcomm AI Hub (each one description, candidates for future ingests). No new entity for Shopify / Niantic / Adobe (early-access partners, business entities outside wiki domain). No new entity for "Google Silicon team" / "Core Machine Learning" / "Google AI Edge platform" (Google org names, inline mentions). No new entity for XNNPACK (acceleration library, mentioned with one substantive description; flag as future candidate when more sources surface). Model Explorer was the only no-stubs threshold crossing — substantive content + Google-internal production-user testimonials + open-source repo with metrics justify the dedicated page.

## [2026-05-02] ingest | Google I/O 2025 session - Gemini Nano on Android (May 2025 session card)

URL: https://io.google/2025/explore/technical-session-14/. Session card + abstract only - no transcript. Snapshot at `raw/2025-05-io-google-gemini-nano-android-session.md`. Source page at `wiki/sources/2025-05-io-google-gemini-nano-android-session.md`.

**Thin session card filed thin per the low-yield-deep-dive editorial precedent.** Confirms Google I/O 2025 was the public unveiling event for the four feature-specific ML Kit GenAI APIs (summarization, proofreading, rewriting, image description). The May 14 artifact ship + May 20 announcement blog + I/O 2025 session form a coordinated three-part unveiling.

Session: title "Gemini Nano on Android: Building with on-device gen AI"; Android track (first sourced track classification); Beginner level (first sourced); abstract names exactly the four feature APIs; Prompt API and Speech Recognition correctly absent (hadn't migrated/launched yet).

No new entity pages.

Minor update: GenAI APIs - added I/O 2025 unveiling-event reference to the 2025-05-20 row in the lineage timeline; track/level classification noted.

Updates to overview: source count incremented to 28; 2025-05-20 historical timeline entry extended with I/O 2025 unveiling reference; track/level shift observation (cross-platform/Intermediate at I/O 2024 to Android-specific/Beginner at I/O 2025) reflects the API maturation arc.

Resolved or strengthened: I/O 2025 as ML Kit GenAI APIs unveiling event; track/level shift documents API maturation arc explicitly.

New / refined open questions: Speakers section empty in extraction (could be real or extraction artifact; plausible candidates Caren Chang / Chengji Yan / Taj Darra are unsourced from this page); YouTube transcript would unlock substantive yield (same precedent as I/O 2024 session).

Editorial pattern observation: Second session-card source filed thin. I/O-style session-card pages have low-yield-per-fetch but high marginal value when they confirm a launch event's public-unveiling moment.

NNAPI absence pattern: still unmentioned across all 28 sources, including this I/O 2025 Android-track Nano session.

Per no-stubs: No new entities. The session itself is a one-off event, not a standalone wiki entity.

## [2026-05-02] lint | post-burst-of-ingests health check

Brent triggered a lint pass after the rapid 9-source ingest burst (21 → 29 sources, 22 → 23 entity pages). Findings reported as a numbered list; Brent decided what to act on.

Verification pass caught two false-positive orphan findings in my first lint pass (escaping issues in earlier grep patterns produced false negatives). Re-verified all findings with simpler patterns. Final report: 4 actionable findings + 1 newly-discovered orphan + 1 concept-page candidate.

Lint actions taken:

1. Tag drift fix — `gemma-4` tag added to 7 entity pages that discuss Gemma 4 (aicore, summarization-api, gemini-nano, genai-apis, prompt-api, ai-edge-gallery, ai-edge-sdk). Previously the tag was only on aicore-developer-preview.

2. Model Explorer cross-references added to litert.md (Tooling section) and litert-lm.md (Tooling + See-also). Was a partial orphan — only inbound entity link was from google-ai-edge.md.

3. Hybrid AI cross-references added between firebase-ai.md and prompt-api.md. The Kakao case study (May 2025 transcript) had Gemini Flash as cloud fallback but firebase-ai.md was isolated from the on-device cluster despite being the natural cloud anchor. Also resolved firebase-ai.md's existing open question on hybrid patterns ("orchestration left to the app per Kakao case study").

## [2026-05-03] ingest | MLPerf Inference Mobile (MLCommons benchmark page)

URL: https://mlcommons.org/benchmarks/inference-mobile/. Snapshot at `raw/2026-05-03-mlperf-inference-mobile.md`. Source page at `wiki/sources/2026-05-03-mlperf-inference-mobile.md`.

**MAJOR EDITORIAL MILESTONE: first non-Google source in the wiki.** Wiki had been 100% Google sourced (29/29 prior). MLCommons is a neutral cross-vendor standards body. Opens the door to third-party / vendor / community sources.

Modest-yield as inventory (overview-level fetch; the dynamic results table didn't render in WebFetch). Filed thin per low-yield-deep-dive editorial precedent.

What this fetch confirms:
- MLPerf Inference: Mobile is the industry-standard mobile inference benchmark suite. Latest version v5.0; version history v5.0 / v4.0 / v2.1 / v0.7.
- 9 benchmark workloads in v5.0: Stable Diffusion 1.5 (text-to-image), Mobile-BERT (language), 6 vision (MobileDETs / MOSAIC / MobileNetV4 / MobileNetEdge TPU / DeepLabV3+ / SSD-MobileNetV2), EDSR (super resolution).
- 4 scenario types with specific metrics (Single stream / Multiple stream / Server / Offline).
- "X% of FP32" quality-target methodology — first sourced quantization-quality methodology in the wiki.
- Submission categories: Available / Preview / RDI (Research, Development, Internal).
- Submissions tagged with "ML framework and primary ML hardware library used."
- arXiv paper reference: 2012.02328.

No new entity pages. Per CLAUDE.md, MLCommons / MLPerf Mobile is standards-body context rather than a CLAUDE.md-scope entity (frameworks/runtimes/models/hardware/techniques/APIs). Could anchor a future "On-device benchmarks" topic page if more benchmark sources surface.

Minor updates:
- LiteRT: added Industry-standard benchmarking section noting MLPerf Mobile workloads, scenarios, quality-target methodology, and that LiteRT submissions presumably participate (specific results not yet sourced).
- Gemini Nano: contextualized existing Pixel 9 Pro throughput numbers as vendor-controlled, since MLPerf Mobile v5.0 has no LLM workloads. No neutral cross-vendor mobile LLM benchmark exists.

Updates to overview: source count incremented to 30; first-non-Google milestone noted; MLPerf Mobile observations added to Confirmed list. Index entity source counts incremented (LiteRT 12 to 13; Gemini Nano 18 to 19).

Significant industry-context findings:
- MLPerf Mobile v5.0 has no LLM benchmarks. Stable Diffusion 1.5 is the only generative AI workload. The industry-standard mobile inference benchmark hasn't yet incorporated on-device LLMs.
- Wiki's existing per-vendor Nano throughput numbers are Google-controlled benchmarks, not neutral cross-vendor.
- Stable Diffusion 1.5 is benchmarked on-device at industry-standard level - wiki has previously framed image generation only as cloud (Imagen, Nano Banana). On-device text-to-image has neutral benchmarking.
- Mobile-BERT inclusion confirms BERT-class language models have a benchmarked on-device path. Wiki had no BERT-on-device sourcing previously.
- MobileNetEdge TPU workload implies Google Tensor's TPU has a benchmarked path.

New sourced concepts (inline mentions only, no entity pages):
- Stable Diffusion 1.5 - first wiki sourcing of Stable Diffusion as on-device benchmark.
- Mobile-BERT - first wiki sourcing of BERT-class on-device.
- EDSR / super resolution - first wiki sourcing of on-device super-resolution as benchmarked workload.
- MobileNetV4 / MobileNetEdge TPU - first wiki sourcing.

Resolved or strengthened:
- "X% of FP32" quantization-quality methodology - first sourced.
- Submission categories Available / Preview / RDI - first sourced.
- arXiv 2012.02328 - first wiki reference to a non-Google academic paper.

New / refined open questions:
- Specific MLPerf Mobile result numbers - the dynamic results table didn't render in WebFetch. Would need interactive UI access, mlcommons/mobile_open repo metadata, or the arXiv paper.
- Vendor SKU breakdown in MLPerf Mobile - no chip names visible in this fetch. Live in results table.
- Runtime comparisons (LiteRT vs ExecuTorch vs vendor SDKs) - same constraint, results-table-only.
- When will MLPerf Mobile add LLM benchmarks - not addressed; future MLPerf rounds.

Editorial pattern observation: First non-Google source. Sets precedent for the wiki - future ingests don't need to be Google-only. Adjacent observations the wiki should make about Google sources are now possible by contrast (e.g., Pixel 9 Pro throughput numbers from May 2025 launch blog are now flagged as vendor-controlled, not neutral cross-vendor). The inflection makes the wiki more analytically honest.

NNAPI absence pattern: still unmentioned across all 30 sources - including MLPerf Mobile, which is a neutral standards body that could plausibly cite NNAPI as an Android NN runtime. NNAPI absence now extends to non-Google sources too.

Per no-stubs: No new entities. Stable Diffusion 1.5, Mobile-BERT, MobileNetV4, MobileNetEdge TPU, EDSR, MOSAIC, DeepLabV3+, SSD-MobileNetV2, MobileDETs - each one inline mention with one description. None warrant their own entity pages from a single benchmark-overview source.

## [2026-05-03] ingest | MLCommons Mobile Working Group page

URL: https://mlcommons.org/working-groups/benchmarks/mobile/. Snapshot at `raw/2026-05-03-mlperf-mobile-working-group.md`. Source page at `wiki/sources/2026-05-03-mlperf-mobile-working-group.md`.

Sister source to the MLPerf benchmark-page fetch (same day). Governance / community view of MLPerf Inference: Mobile. Modest-yield as inventory; member roster + roadmap docs gated behind MLCommons membership.

Three wiki-new findings:

1. Two non-Google chairs sourced. Koan-Sin Tan (Senior Technical Manager, MediaTek Inc.) and Mostafa El-Khamy (Senior Principal Engineer, Samsung Device Solutions Research America) co-chair the working group. First wiki sourcing of any named individuals from MediaTek or Samsung. Wiki had been Google-only on named-people inventory before this.

2. MLPerf Mobile app launched on Google Play Store on 2025-07-10. Public-access benchmarking - any Android user can install the app and run industry-standard benchmarks. Source code at github.com/mlcommons/mobile_app_open (third repo, beyond mobile_open + mobile_models which were sourced in the prior fetch).

3. Submission cadence: ~6 months between rounds. First sourced cadence framing. Recent milestones: April 2022 + April 2023 inference performance announcements; 2024-05-20 v4.0 app release; 2025-07-10 Play Store launch.

Plus: MLCommons Discord as a community channel (first sourced Discord in any wiki-domain context); working-group scope explicitly includes notebooks (not just smartphones/tablets - wiki had implicit smartphone-only framing).

No new entity pages.

Minor updates:
- LiteRT: extended Industry-standard benchmarking section with Play Store availability + working group governance details.
- Gemini Nano: extended performance-numbers-are-vendor-controlled callout with working group governance + Play Store availability.

Updates to overview: 31 source count; first-non-Google milestone refreshed with two-source plural framing; MLPerf Mobile Play Store + working group added to Confirmed list. Index entity source counts incremented (LiteRT 13 to 14; Gemini Nano 19 to 20).

Resolved or strengthened:
- First named individuals from non-Google vendors. Wiki's people inventory was Google-only before today: Aaron Karp / Cormac Brick / Sachin Kotwani (Google AI Edge platform / Core Machine Learning); Caren Chang / Chengji Yan / Taj Darra / Sa-ryong Kang (ML Kit GenAI APIs team); plus "Google AI Edge team" Sep 2024 byline. Now: Koan-Sin Tan (MediaTek) + Mostafa El-Khamy (Samsung). Significant for wiki balance.
- Industry-standard mobile inference benchmark governed by non-Google vendors. Both chairs from outside Google. Useful counterweight to wiki's prior Google-centric framing.
- MLPerf Mobile app is publicly available from Google Play Store - any Android user can run benchmarks. Distinct from developer tooling like Model Explorer.
- Submission cadence: ~6 months. Aligns roughly with the wiki's ~yearly pattern of MLPerf Mobile version updates (v0.7 / v2.1 / v4.0 / v5.0 with v4.0 May 2024 + v5.0 Play Store July 2025).
- New repo: mlcommons/mobile_app_open (the app code).
- Working-group scope includes notebooks - wiki had implicit smartphone-only framing.

New / refined open questions:
- LLM benchmark roadmap - not on public page. Member-only Google Drive folder may have it. Future MLPerf Mobile rounds may add LLMs.
- Member organization roster - gated. Beyond the two chairs, no specific company representatives sourced.
- Recent submitter list - gated to results table.

Editorial pattern observation: Second non-Google source (back-to-back with the prior MLPerf benchmark-page ingest). MLCommons sources have a different structure than Google sources - governance is gated to members; public pages are governance-overview-only. Pattern: Google sources tend to be developer-doc-rich and individual-named-author-attributed; MLCommons sources tend to be standards-body-formal and member-gated. Worth noting as an editorial precedent for future neutral-standards-body sources.

NNAPI absence pattern: still unmentioned across all 31 sources, including this MLCommons working-group page. NNAPI absence now extends to standards-body governance content.

Per no-stubs: No new entities for Koan-Sin Tan or Mostafa El-Khamy (named individuals get inline citations per existing pattern). No new entity for the working group itself (governance context, not a wiki-domain entity). No new entity for MLCommons (standards body, not Android-on-device-AI domain).

## [2026-05-03] ingest | mlcommons/mobile_open GitHub repo

URL: https://github.com/mlcommons/mobile_open. Snapshot at `raw/2026-05-03-github-mlcommons-mobile-open.md`. Source page at `wiki/sources/2026-05-03-github-mlcommons-mobile-open.md`.

Third MLCommons source today (sister to the benchmark-page + working-group fetches). The actual rules / reference models repo. Modest yield with two wiki-significant findings.

One major refinement to a prior wiki claim:

- **`llm/` directory exists** in the repo top-level structure, alongside `language/bert/` and `vision/`. Refines yesterday's unhedged claim ("MLPerf Mobile v5.0 has no LLM benchmarks") to a hedged version: no PUBLIC v5.0 LLM workloads, but active LLM-benchmark development at the repo level. Directory contents weren't extracted - whether v6.0 roadmap, preview workloads, or scaffolding is not directly sourced.

One major first sourcing:

- **TFLite/LiteRT confirmed as MLPerf Mobile reference runtime** for at least the Stable Diffusion 1.5 workload. Via the v4.1 release "TFLite models for Stable Diffusion" (2025-01-07). Prior wiki framing had inferred LiteRT participation in MLPerf Mobile; this v4.1 release makes it explicit. Other workloads' reference runtimes still unsourced.

Plus:

- **README explicitly mentions "phones, laptops"** - second sourcing of notebook/laptop scope (working group page was first). Wiki's pre-2026-05-03 smartphone-only framing of MLPerf Mobile is now doubly refuted.
- **Repo metadata:** Apache-2.0, C++ 91.5%, 15 stars, 87 commits, 3 tagged releases.
- **`language/bert/` vs `llm/` separation** - confirms BERT and LLM are separately-tracked workload classes in MLPerf Mobile's taxonomy. Wiki had treated Mobile-BERT and LLMs in similar context; this distinction is preserved on the source page.

No new entity pages. Repo is benchmark infrastructure code, not in CLAUDE.md wiki domain.

Minor updates:
- LiteRT: extended Industry-standard benchmarking section with explicit LiteRT-as-MLPerf-reference-runtime confirmation via v4.1 Stable Diffusion release. Source count 14 to 15.
- Gemini Nano: refined no-LLM-benchmarks callout to add the `llm/` directory caveat (active development at repo level even without public v5.0 workloads). Source count 20 to 21.

Updates to overview: 32 source count; updated first-non-Google framing (3 MLCommons sources now); LiteRT-as-reference-runtime confirmation added to Confirmed list; LLM-benchmark-claim refinement added to Confirmed list.

Resolved or strengthened:
- LiteRT is confirmed (not just inferred) as MLPerf Mobile reference runtime for at least Stable Diffusion 1.5.
- Wiki's no-LLM-benchmarks claim refined - public v5.0 has none, but `llm/` directory implies active development.
- Notebook/laptop scope confirmed for second time.
- Three-repo MLCommons Mobile structure now fully sourced: `mobile_open` (rules + reference models), `mobile_models` (additional reference implementations), `mobile_app_open` (the app code).
- BERT vs LLM workload-class separation is explicit in the repo structure.

Versioning observation worth noting:
- The benchmark suite version (v5.0 latest) and this repo's release tags (v4.1 latest, Jan 2025) are different versioning tracks. Wiki should not assume 1:1 mapping. Likely: repo tags follow incremental updates to reference models; benchmark versions follow major rounds.

New / refined open questions:
- Specific contents of the `llm/` directory - LLM workload names, status (proposed / preview / scaffolding), supported runtimes. Future fetch of `https://github.com/mlcommons/mobile_open/tree/main/llm` would surface.
- Specific rules content - `rules/` directory `.adoc` files weren't extracted. Future fetch of the rules directory would surface methodology depth.
- Other workloads' reference runtimes - v4.1 confirms TFLite for Stable Diffusion; vision and Mobile-BERT reference runtimes not yet sourced.

Editorial pattern observation: Third MLCommons source in two days. Pattern emerging: Google sources tend to be dense developer-doc content; MLCommons sources tend to be sparse-but-each-fetch-narrow (benchmark page, then working group, then repo file tree). Each MLCommons fetch refines a different aspect. Three fetches together give a much better picture than any one alone.

Significant correction precedent: Today's three-fetch MLCommons sequence has now refined two wiki claims that were originally Google-source-only:
- (a) "Performance numbers vendor-controlled" (refined in via MLPerf benchmark page).
- (b) "No LLM benchmarks in MLPerf Mobile" (refined via repo file tree).

Both refinements came from non-Google sources. Confirms the editorial value of expanding beyond Google sourcing - non-Google sources surface absences and qualifications that Google sources don't make explicit.

NNAPI absence pattern: still unmentioned across all 32 sources.

Per no-stubs: No new entities. The repo itself is infrastructure code. The `llm/` directory is repo structure, not a wiki entity. BERT-vs-LLM workload-class distinction lives inline on Gemini Nano page.

## [2026-05-03] ingest | MLPerf Inference v6.0 Benchmark Results announcement (Apr 1, 2026)

URL: https://mlcommons.org/2026/04/mlperf-inference-v6-0-results/. Snapshot at `raw/2026-04-01-mlperf-inference-v6-results.md`. Source page at `wiki/sources/2026-04-01-mlperf-inference-v6-results.md`.

Fourth MLCommons source. **Scope-adjacent** - this is the broad MLPerf Inference v6.0 announcement (datacenter + edge), NOT MLPerf Mobile v6.0 (Mobile sub-track v6.0 results not in this round). Filed because of three genuine first sourcings.

Three first sourcings:

1. **Speculative decoding** first sourced (CLAUDE.md scope item, zero-sourced before this fetch). DeepSeek-R1's interactive scenario uses speculative decoding. Currently inline mention only; future deeper sourcing would justify a concept page.

2. **MLPerf Inference broad has LLM workloads in v6.0** (GPT-OSS 120B + DeepSeek-R1) - refines wiki's prior unhedged "MLCommons has no LLM benchmarks" framing. Refined claim: MLPerf Inference broad has LLMs (datacenter/edge); MLPerf Mobile sub-track still has none.

3. **MLPerf Inference broad / MLPerf Mobile sub-track distinction** now explicit. The broad suite cycles independently from the Mobile sub-track (v5.1 to v6.0 was ~6 months apart for broad; Mobile cadence appears independent).

Plus minor first sourcings: GPT-OSS 120B + DeepSeek-R1 LLM models; DLRMv3 / YOLOv11 Large / text-to-video / VLM-from-Shopify as new MLPerf workloads (datacenter/edge, not directly mobile-relevant); Meta + Ultralytics as MLCommons industry partners.

**Notable mobile-vendor absences from v6.0 broad:** Qualcomm, MediaTek, Samsung, Apple, Arm - none submitted to v6.0 datacenter/edge. Consistent with mobile vendors reserving submissions for MLPerf Mobile rounds.

No new entity pages.

Minor updates:
- Gemini Nano: refined LLM-benchmark callout to clarify MLPerf Inference broad / MLPerf Mobile sub-track distinction; added GPT-OSS 120B + DeepSeek-R1 + speculative decoding as first sourcings.
- LiteRT: added MLPerf Inference broad vs Mobile sub-track distinction; clarified that LiteRT-as-reference-runtime confirmation is for Mobile sub-track specifically.

Updates to overview: 33 source count; updated first-non-Google framing (4 MLCommons sources); MLPerf Inference broad vs Mobile sub-track distinction added to Confirmed list with detail.

Resolved or strengthened:
- Speculative decoding now sourced - CLAUDE.md scope item that was zero-sourced before.
- MLCommons HAS LLM benchmarks (in MLPerf Inference broad, datacenter/edge) - refines wiki's prior framing.
- MLPerf Inference (broad suite, ~6 months cadence v5.1 to v6.0) vs MLPerf Mobile (sub-track, independent cadence, latest visible v5.0) distinction.
- ~6-month cadence confirmed for MLPerf Inference broad (was sourced via working group page; now confirmed by the v5.1 to v6.0 announcement gap).
- 24 v6.0 broad submitters listed; mobile vendors (Qualcomm/MediaTek/Samsung/Apple/Arm) absent.

New / refined open questions:
- When (if ever) will MLPerf Mobile add LLM workloads? `llm/` directory exists in `mobile_open` repo; broad v6.0 has LLMs in datacenter/edge. Suggests Mobile WG could adopt similar workloads in future Mobile rounds. Future open question.
- What does "GPT-OSS 120B" provenance look like? Open-source GPT variant; specific origins not detailed in announcement. Wiki sourced as inline mention only.
- Why no Llama / Gemma / Mistral / Phi in v6.0 LLM workloads despite Meta as industry partner? Speculative; not addressed.
- Does LiteRT participate in MLPerf Inference broad (datacenter/edge), or only in MLPerf Mobile sub-track? Not sourced.

Editorial pattern observation: This is the fourth MLCommons source in two days, and the pattern is now clear:
- (a) MLCommons sources are sparse-but-each-narrow (each fetch refines a different aspect).
- (b) Non-Google sources surface absences and qualifications that Google sources don't make explicit.
- (c) Scope-adjacent sources (like this v6.0 announcement) still warrant filing when they have CLAUDE.md-scope first sourcings (speculative decoding here).

The MLCommons source family has now: refined wiki's performance-numbers framing (vendor-controlled, not neutral), refined wiki's no-LLM-benchmarks framing (broad has them, Mobile doesn't), surfaced first non-Google individuals (MediaTek + Samsung chairs), introduced first non-Google source format (standards-body governance), and now established the MLPerf Inference broad / MLPerf Mobile sub-track distinction.

NNAPI absence pattern: still unmentioned across all 33 sources. The MLPerf Inference v6.0 announcement names datacenter accelerator vendors (NVIDIA, Intel, AMD, Google) but NNAPI absence extends through datacenter coverage too.

Per no-stubs: No new entities. GPT-OSS 120B and DeepSeek-R1 are datacenter-class LLMs (out of wiki primary domain; one mention each). Speculative decoding is a CLAUDE.md scope item; one mention so far - hold for concept page until more sourcing surfaces.

## [2026-05-03] ingest | MLPerf Inference v5.1 Benchmark Results announcement (Sept 9, 2025)

URL: https://mlcommons.org/2025/09/mlperf-inference-v5-1-results/. Snapshot at `raw/2025-09-09-mlperf-inference-v5-1-results.md`. Source page at `wiki/sources/2025-09-09-mlperf-inference-v5-1-results.md`.

Fifth MLCommons source. **Scope-adjacent** (broad MLPerf Inference v5.1, datacenter + edge; Mobile sub-track NOT in v5.1, same as v6.0). Filed because of three first sourcings in CLAUDE.md scope.

Three first sourcings:

1. **Llama family first sourcing** - Llama 2 70B (continued from prior versions; 24 v5.1 submitters; 50% YoY datacenter improvement) + Llama 3.1 8B (new in v5.1; 128K context; replaces older GPT-J). CLAUDE.md scope explicitly lists "small Llama variants" as in-scope; this was zero-sourced before. Llama 3.1 8B at 8B parameters is in the small-LLM-on-device size class (comparable to Gemma 7B which the wiki has).

2. **Whisper Large V3 first sourcing** - speech-to-text reference model (transformer encoder-decoder, multilingual). Relates to wiki's Speech Recognition API tracking - Whisper is the open-source benchmark counterpart.

3. **GPT-J first sourcing (as historical predecessor)** - implies LLMs were in MLPerf earlier than v5.1, just smaller / older models. Now displaced by Llama 3.1 8B in v5.1.

Plus first sourced concrete year-over-year datacenter LLM gain: **50% improvement on Llama 2 70B in v5.1 vs v5.0** (just six months prior). Industry-trend datapoint.

**Cadence triangulation:** v5.0 to v5.1 was 6 months; v5.1 to v6.0 was 6 months. Six-month cadence for MLPerf Inference broad now confirmed across three data points.

**27 v5.1 submitters** (vs 24 v6.0 submitters - slight decline). New v5.1 submitters: MiTac, Nebius, Amitash Nanda (single individual), TheStage AI, University of Florida, Vultr.

**Mobile-vendor absences consistent across two broad rounds** - Qualcomm, MediaTek, Samsung, Apple, Arm absent from both v5.1 and v6.0 broad. Pattern firmly established.

**5 new datacenter accelerators in v5.1:** AMD MI355X, Intel Arc Pro B60, NVIDIA GB300, NVIDIA RTX 4000 Ada, NVIDIA RTX Pro 6000 Blackwell. All datacenter; not mobile-relevant.

No new entity pages.

Minor updates:
- Gemini Nano: extended LLM-benchmark callout with v5.1 workload list; first sourced YoY datacenter LLM gain (50%). Source count 22 to 23.
- LiteRT: broad-vs-Mobile distinction reinforced across v5.1 and v6.0; 6-month cadence triangulated. Source count 16 to 17.

Updates to overview: 34 source count; updated first-non-Google framing (5 MLCommons sources); MLPerf Inference broad LLM workloads enumerated; first wiki sourcings via MLPerf broad announcements consolidated.

Resolved or strengthened:
- Llama family first sourced (CLAUDE.md scope item finally has source).
- Whisper Large V3 first sourced.
- GPT-J first sourced (as historical predecessor).
- 6-month cadence triangulated from three data points.
- Broad-vs-Mobile distinction confirmed across two consecutive rounds (v5.1 + v6.0 both skipped Mobile sub-track).
- Mobile-vendor absence pattern firmly established (Qualcomm/MediaTek/Samsung/Apple/Arm absent from both v5.1 and v6.0).
- First sourced concrete YoY datacenter LLM improvement (50% Llama 2 70B in 6 months).

New / refined open questions:
- Is GPT-J still useful as a historical datacenter LLM workload, or was it strictly replaced by Llama 3.1 8B in v5.1? Inline mention suggests displacement; precise relationship not detailed.
- What does "small LLM" mean in MLPerf Inference broad context? Llama 3.1 8B at 8B parameters is small for datacenter but not the smallest possible. On-device thresholds (sub-2B for many mobile cases) are different.
- Why no Gemma in MLPerf Inference broad? Google submits to MLPerf but doesn't appear to nominate Gemma for benchmarking.

Editorial pattern observation: Five MLCommons sources in two days now. The pattern is now mature:
- Each MLCommons fetch refines a different aspect.
- Non-Google sources continue to surface absences and qualifications that Google sources don't make explicit.
- Scope-adjacent sources (datacenter/edge benchmarks) still warrant filing when they have CLAUDE.md-scope first sourcings.

The MLCommons source family now includes: 1 benchmark overview, 1 working group governance, 1 GitHub repo, 2 broad-suite results announcements (v5.1 + v6.0). Together they triangulate the MLPerf Inference vs MLPerf Mobile distinction, the 6-month cadence, the LLM-workload-presence-in-broad-but-absence-in-Mobile pattern, and the mobile-vendor-absence-from-broad pattern.

NNAPI absence pattern: still unmentioned across all 34 sources.

Per no-stubs: No new entities. Llama 2 70B, Llama 3.1 8B, Whisper Large V3, GPT-J - each one inline mention. None warrant entity pages from a single press-release source. Llama family is a CLAUDE.md scope item but currently sourced only as datacenter-class workloads, not on-device deployment - hold for entity page until on-device Llama sourcing surfaces.

## [2026-05-03] ingest | AI-Benchmark.com (ETH Zurich mobile AI benchmark)

URL: https://ai-benchmark.com/. Snapshot at `raw/2026-05-03-ai-benchmark-com.md`. Source page at `wiki/sources/2026-05-03-ai-benchmark-com.md`.

**MAJOR EDITORIAL MILESTONE: first academic-origin source in the wiki.** Source-type diversity now: Google (29) + MLCommons (5) + ETH Zurich (1). Wiki's third source-type after Google product/marketing content and MLCommons standards-body content.

**HIGH-yield ingest** despite homepage-only fetch. Many wiki-new chip SKUs and specific OEM devices first sourced via cross-vendor mobile-AI rankings. Plus one significant methodology caveat to record honestly.

Source identity:
- AI-Benchmark.com from ETH Zurich (Switzerland)
- Founded ~2018 (8+ year history)
- Mobile-AI focused; Android primary, iOS supported
- Workloads visible on homepage: Face Recognition, Image Classification, Image Enhancement (vision only)
- No LLM benchmarks evident - same gap as MLPerf Mobile v5.0
- Public-access Android app on Google Play Store (`org.benchmark.demo`)

First concrete cross-vendor mobile-AI performance comparison sourced (top devices visible):
- Honor Magic8 Pro (Snapdragon 8 Elite Gen 5, 16GB) - 24,555
- vivo X300 Pro (Dimensity 9500, 16GB) - 22,633
- Oppo Find X9 Pro (Dimensity 9500, 16GB) - 21,890
- Asus ROG Phone 9 (Snapdragon 8 Elite, 16GB) - 13,557
- iPhone 17 Pro (Apple A19 Pro) - 10,672
- Pixel 9 Pro (Tensor G4) - 1,172

Many wiki-new first sourcings:
- Chip SKUs: Snapdragon 8 Elite Gen 5, Snapdragon 8 Elite, Dimensity 9500, Dimensity 9400+/9400, Apple A19 Pro/A18 Pro/A17 Pro, Tensor G4 (wiki had Tensor G3 only).
- OEM devices: Honor Magic8 Pro (first specific Honor device), vivo X300 Pro, Oppo Find X9 Pro, Asus ROG Phone 9, iPhone 17 Pro/16 Pro.

Critical methodology caveat (recorded on source page + entity pages):
- Tensor G4 (Pixel 9 Pro) scoring 1,172 vs Snapdragon 8 Elite Gen 5 (Honor Magic8 Pro) scoring 24,555 is a ~20x gap.
- AI-Benchmark's specific runtime / delegate use is NOT visible on homepage. Could be (a) real performance gap, (b) AI-Benchmark methodology disadvantages Tensor (e.g., not using AICore-optimized paths), or (c) configuration issue.
- Google's own Pixel 9 Pro Nano numbers (510 tok/s prefill, 11 tok/s decode from May 2025 launch blog) are LLM-specific and may exercise different accelerator paths than AI-Benchmark vision workloads.
- WIKI RECORDS THE SCORE FACTUALLY BUT DOES NOT OVERCLAIM "Tensor G4 is 20x slower on AI." Methodology hedge applied on Gemini Nano page.

No new entity pages.

Major update:
- Gemini Nano: Tensor G4 first sourced; AI-Benchmark cross-vendor scores added with methodology caveat. Source count 23 to 24.

Minor updates:
- AICore: noted that AI-Benchmark doesn't appear to use AICore (vision-only workloads, no LLMs). Source count 14 to 15.
- LiteRT: AI-Benchmark added as third-party academic mobile-AI benchmark; LiteRT participation in AI-Benchmark not directly sourced. Source count 17 to 18.

Updates to overview: 35 source count; first-academic-origin milestone noted; AI-Benchmark observations added to Confirmed list with methodology caveat.

Resolved or strengthened:
- First academic-origin source - source-type diversity expanded.
- First cross-vendor mobile-AI performance comparison - wiki had only vendor-controlled snapshots before.
- Many wiki-new chip SKUs sourced (Snapdragon, MediaTek, Apple, Tensor SKUs).
- Many wiki-new specific OEM devices sourced.
- Two third-party mobile benchmarks now both lack LLM workloads (MLPerf Mobile v5.0 + AI-Benchmark).
- Two third-party mobile benchmarks now both publicly downloadable as Play Store apps (MLPerf Mobile from July 2025 + AI-Benchmark `org.benchmark.demo`).

New / refined open questions:
- AI-Benchmark runtime / delegate use - not visible on homepage. TFLite? NNAPI? Vendor SDKs? Could be tested by fetching `tests.html` or examining the Android app.
- Tensor G4 score interpretation - real gap or methodology artifact? Cannot resolve without more sourcing.
- Full AI-Benchmark workload list - homepage shows 3 workloads; tests.html would surface more.
- AI-Benchmark version / release date - not visible on homepage.
- Lead authors - not visible on homepage; research.html may surface.

Editorial pattern observation: First non-Google, non-MLCommons source. Three source-types now well-represented:
- (a) Google product/marketing content - dense, named-author-attributed, developer-doc-rich.
- (b) MLCommons standards-body content - sparse-but-precise, member-gated for depth, governance-formal.
- (c) Academic-origin content (AI-Benchmark) - rankings/data-rich on public face, methodology often opaque on homepage.

The three source-types are complementary - each surfaces different information. Pattern suggests the wiki should welcome additional academic / vendor / community sources to round out the picture. Remaining source-type gaps: vendor-direct sources (Qualcomm, MediaTek, Samsung blogs), academic papers (arxiv), community benchmarks (Geekbench-AI, etc.), enterprise/business-press analysis.

Important honesty note: WebFetch extraction made one error on this fetch - claimed "iPhone 17 Pro presence anachronistic (future device)." iPhone 17 Pro launched September 2025 and is real as of May 2026 (today). Not propagated into the wiki.

NNAPI absence pattern: still unmentioned across all 35 sources. Now extends to ETH Zurich mobile-AI benchmark.

Per no-stubs: No new entities. AI-Benchmark itself is a third-party tool (similar pattern to MLPerf Mobile - inline mentions only). All chip SKUs, devices, and Apple chips are inline mentions on Gemini Nano. Apple chips out of CLAUDE.md primary scope but adjacent.

## [2026-05-03] ingest | AI Benchmark academic paper (Ignatov et al., arXiv 1810.01109v2, Oct 2018)

Source: PDF pasted by Brent. Snapshot at `raw/2018-10-15-ai-benchmark-paper.md`. Source page at `wiki/sources/2018-10-15-ai-benchmark-paper.md`.

**MAJOR EDITORIAL MILESTONE: wiki's earliest sourced document.** Published Oct 15 2018 - extends wiki timeline back ~5.5 years from prior earliest source (May 2024 I/O 2024 transcript). Also wiki's most multi-vendor source - co-authored by 5 organizations (ETH Zurich + Qualcomm + Huawei + MediaTek + Arm + Google acknowledged for editing).

Two NEW entity pages created from this single ingest:

1. NNAPI (Android Neural Networks API) - wiki's prior framing was "NNAPI absent across 35 sources." This paper has Section 2.7 dedicated to NNAPI. Substantive page documenting NNAPI's 2018 architecture, driver release timeline, Android 8.1 bug, and functional supersession by 2024 via LiteRT delegates + AICore.

2. Pixel Visual Core - Google's pre-Tensor-G AI chip in Pixel 2 (late 2017). Developed with Intel. 8 IPU cores up to 3.2 TFLOPS. NOT exposed to developers (no SDK, no NNAPI drivers). Google-internal use only (HDR+ image processing). Predecessor in Google's mobile AI silicon lineage to Tensor G-series.

Three first sourcings of named individuals from non-Google vendors:
- William Chou (Qualcomm) - first wiki sourcing of any named Qualcomm individual
- Ke Wang (Huawei) - first wiki sourcing of any named Huawei individual
- Tim Hartley (Arm) - first wiki sourcing of any named Arm individual

Plus Andrey Ignatov + Radu Timofte (ETH Zurich, AI-Benchmark lead authors), Luc Van Gool (ETH Zurich senior author), Max Wu (MediaTek - second after Koan-Sin Tan), and Przemyslaw Szczepaniak (Google, acknowledged for TF Mobile/TF Lite section editing).

Wiki's named-people inventory now spans all 5 major mobile silicon vendors:
- Qualcomm: William Chou
- Huawei: Ke Wang
- MediaTek: Koan-Sin Tan + Max Wu
- Samsung: Mostafa El-Khamy
- Arm: Tim Hartley
- Plus extensive Google individuals (Aaron Karp, Cormac Brick, Sachin Kotwani, Caren Chang, Taj Darra, Sa-ryong Kang, Lu Wang, Chintan Parikh, Jingjiang Li, Terry Heo, Caren Chang, Chengji Yan, Przemyslaw Szczepaniak, etc.)

Major wiki-new content from this paper:

1. NNAPI comprehensive documentation - Section 2.7. Wiki's "absence pattern" framing now refined.
2. Pixel Visual Core architecture - Section 2.5. Google's first mobile AI chip.
3. Vendor SDK history - SNPE (May 2016), HiAI (late 2017), NeuroPilot (early 2018), Arm NN (~2017-2018). All predate AICore by 5-7 years.
4. Cambricon Technologies - NPU IP source for Kirin 970 (peak 1.92 TFLOPs INT8). First wiki sourcing of an external NPU IP licensor.
5. Hexagon DSP family - 680 (Snapdragon 636/660/820/821), 682 (Snapdragon 835), 685 (Snapdragon 670/710/845).
6. Adreno GPU evolution - 2.1 GFLOPS (Adreno 200) to 727 GFLOPS (Adreno 630).
7. Samsung Mongoose CPU generations - M1 to M2 (50% boost) to M3.
8. Samsung Exynos 8895 VPU - undocumented Vision Processing Unit for cameras.
9. TF Mobile vs TF Lite (2018 perspective) - first clear developer-experience contrast.
10. Caffe2 first sourcing - Yangqing Jia's UC Berkeley original Caffe (2013), Facebook Caffe2 (2017) with mobile.
11. 9 benchmark test architectures - SRCNN, VDSR, SRGAN, ICNet, DPED first sourced (MobileNet-V1, Inception-V3 already inline-mentioned).
12. Concrete quantization trade-off - FP32 to INT8 on MobileNet-V1: ~1.0pp accuracy drop, 2x speed, 4x size. First sourced concrete impact.
13. 2018 SoC market shares - Qualcomm ~55%, MediaTek ~20%, HiSilicon ~10%, Samsung ~10%.
14. Android 8.1 NNAPI bug - 2x slower convolutions documented.
15. NNAPI driver release timeline - Qualcomm O-MR1, Huawei 8.1 EMUI, MediaTek for P60.

Major updates:
- Gemini Nano: Pixel Visual Core (2017) added to Tensor lineage as predecessor; concrete quantization trade-off datapoint; Cambricon Technologies as Kirin 970 NPU IP.
- AICore: vendor SDK and NNAPI predecessors documented as 8+ year lineage of "unified Android AI runtime" attempts; AICore is latest in line.
- LiteRT: TF Mobile vs TF Lite (2018 perspective); SNPE/HiAI/NeuroPilot/Arm NN historical SDK ecosystem; Caffe2 first sourcing.

Two NEW entity pages:
- NNAPI (Android Neural Networks API)
- Pixel Visual Core

Updates to overview: 36 source count; entities 23 to 25; first-academic-origin framing refreshed (2 ETH Zurich sources now); 2017 era entries added to Historical timeline (Pixel Visual Core, NNAPI introduction); 2018-10-15 entry added (the paper itself); NNAPI absence pattern refined; Google mobile AI silicon lineage extended back to 2017; vendor SDK predecessors to AICore documented; concrete quantization trade-off added.

Resolved or major refinements:
- Wiki's earliest sourced document - now Oct 2018 (5.5-year extension).
- NNAPI absence pattern broken / refined - NNAPI was active 2018-2024, then functionally superseded by LiteRT + AICore.
- Google's mobile AI silicon lineage - extended back to Pixel Visual Core (2017).
- Vendor SDK pre-history - SNPE 2016, HiAI 2017, NeuroPilot 2018 all predate AICore by 5-7 years.
- First named individuals from Qualcomm, Huawei, Arm - completes major mobile silicon vendor people coverage.
- First sourced concrete quantization trade-off (FP32 to INT8 on MobileNet-V1).
- Cambricon Technologies as NPU IP licensor first sourced.

New / refined open questions:
- Formal NNAPI deprecation status - never sourced; only implicit absence pattern.
- Pixel Visual Core in Pixel 3 and later - paper covers Pixel 2 specifically; subsequent Pixel evolution unclear.
- Architectural carryover from Pixel Visual Core (Intel-collaborative) to Tensor G-series (Google + Samsung Foundry historically) - lineage details not sourced.
- Vendor SDK current state (SNPE, HiAI 2018 era) vs current (Qualcomm QNN delegate, MediaTek NeuroPilot brand still active) - evolution between 2018 and 2026 not directly sourced.
- Whether 2018 SoC market shares (Qualcomm 55%, MediaTek 20%, HiSilicon 10%, Samsung 10%) hold roughly in 2026 - not sourced.

Editorial pattern observation: This paper-as-source ingest is the wiki's first academic paper (vs blog posts, web pages, repos, transcripts, press releases). Format: arXiv preprint, formal academic structure (Sections 1-7, references), dense technical content with section/subsection navigation. Pattern: academic papers are dense and high-yield per page, but require careful summarization (not extensive verbatim reproduction). The PDF format also provides specific quotable technical descriptions for citation.

Significant: this paper's multi-vendor authorship (Qualcomm + Huawei + MediaTek + Arm + ETH Zurich) is structurally different from any prior wiki source. Most wiki sources are single-organization (Google blog, Google doc, MLCommons announcement). This paper is a cross-vendor industry-academia collaboration. Worth recording the precedent.

NNAPI absence pattern: now BROKEN. NNAPI is comprehensively documented in Section 2.7 of this paper. Across the wiki's 36 sources, NNAPI is now mentioned in 1 source (this one); absent across 35 modern (2024+) sources. The 2018 documentation + the modern absence together establish the "NNAPI was active then functionally superseded" framing.

Per no-stubs: 2 new entity pages created (NNAPI, Pixel Visual Core), each with substantial content from this single source. Other named individuals (Andrey Ignatov, Radu Timofte, Luc Van Gool, William Chou, Ke Wang, Max Wu, Tim Hartley, Przemyslaw Szczepaniak), specific chips, and 2018-era SDKs are inline mentions per existing pattern. Cambricon Technologies, Hexagon DSP family details, Mongoose CPU generations - all inline.

## [2026-05-03] ingest | Gherasim & García Sánchez "Hardware optimization on Android for inference of AI models" (arXiv 2511.13453v1, Nov 2025)

Source: PDF pasted by Brent. Snapshot at `raw/2025-11-17-gherasim-android-hw-optimization-paper.md`. Source page at `wiki/sources/2025-11-17-gherasim-android-hw-optimization-paper.md`.

**Wiki's third academic-origin source.** Authors Iulius Gherasim and Carlos García Sánchez from Department of Computer Architecture and Automation, Complutense University of Madrid (UCM), Spain. Source-type diversity now: Google (29) + MLCommons (5) + ETH Zurich (2) + UCM Spain (1).

**High-yield ingest** with multiple wiki-significant first sourcings. Empirical study on Samsung Galaxy Tab S9 (Snapdragon 8 Gen 2) evaluating ResNet (image classification) and YOLOv8 + YOLO11 (object detection) across CPU / GPU / NPU with 7 quantization schemes.

Major first sourcings:

1. LiteRT Next forthcoming framework - Google's planned next iteration of LiteRT, explicitly named. Focus on native accelerator offloading. Already a real (if early-stage) API as of Nov 2025 - paper used it for CPU+GPU workloads. Wiki's prior framing of LiteRT was as the current runtime; this sources Google's planned next iteration.

2. LiteRT 2.0.2 NPU bug - concrete version-specific issue. NPU pipeline broken in 2.0.2; references google-ai-edge/LiteRT issue 3360. Authors had to use LiteRT 1.4.0 for NPU. Significant production friction in late 2025.

3. LiteRT INT16 kernel limitation - no optimized implementations. INT16 quantization runs ~100x slower than INT8 across all device types tested.

4. LiteRT 7-scheme quantization catalog (Table II) - float32, float16, int_quant, int_quant_int16_act, full_int_quant, full_int_quant_int16_act, dynamic_range_quant. First wiki sourcing of LiteRT's quantization scheme inventory.

5. onnx2tf package by Katsuya Hyodo - alternative PyTorch to TFLite conversion path. Community-maintained; preferred for academic work due to broader model support. First wiki sourcing.

6. ai_edge_torch Nov 2025 status confirmation - paper notes "still in early development and lacks broad model support." Corroborates wiki's open question on ai_edge_torch vs litert-torch status. ~17 months after May 2024 I/O announcement, still maturing.

7. Framework-conversion accuracy loss - PyTorch to LiteRT alone introduces 0.83-1.77% Top-1 loss on ResNet, 0.2-0.4 mAP loss on YOLO11, BEFORE any quantization. Important caveat: prior wiki framing of "INT8 quantization accuracy loss" includes BOTH conversion AND quantization losses. Conversion alone accounts for ~1% of typical losses.

8. Snapdragon 8 Gen 2 / SM8550-AC SKU detail - Kryo CPU (asymmetric big.LITTLE: 3x A510 at 2.016GHz + 2x A710 at 2.803GHz + 2x A715 at 2.803GHz + 1x X3 at 3.36GHz) + Adreno 740 GPU (12 SP at 719 MHz) + Hexagon Processor NPU. First wiki sourcing of Snapdragon 8 Gen 2 specifically. Fills gap between older Snapdragons (845/835/820 from 2018) and newer (8 Elite / 8 Elite Gen 5 from 2026 AI-Benchmark).

9. Adreno 740 GPU SKU - first wiki sourcing.

10. Hexagon Processor "Micro Tile Inferencing" - first wiki sourcing of this Hexagon NPU technique for partitioning AI model layers across dedicated tensor/scalar/vector execution units.

11. Samsung Galaxy Tab S9 device - first specific Samsung tablet sourced.

12. NPU + Dynamic Quantization incompatibility - concrete on-device technical limitation. Hexagon NPU lacks native support for runtime data type conversion; DYN fails on NPU due to costly NPU-CPU casting overhead. Paper concludes "NPU is optimized for acceleration using data pre-calculated ahead of time, not for operations computed at runtime."

13. Industry energy framings - Google AI 10-15% of total energy use 2019-2021 (60% from inference); Meta 10:20:70 experimentation:training:inference; Google energy growth 21% annually; Meta 32% annually. First wiki sourcing of these macro-level industry energy patterns.

14. Concrete benchmark results - NPU dominant up to 298x speed-up on YOLOv8x INT8 vs CPU-SC. CPU multi-threading scalability poor (max ~3.4x). GPU16 (FP16) ~2x faster than GPU32 on Adreno 740; quantization barely affects GPU performance.

15. YOLOv8 and YOLO11 size families - n/s/m/l/x sourced for both. Wiki had YOLOv11 Large from MLPerf v6.0; this adds the size family detail with concrete benchmark data.

16. UCM (Complutense University of Madrid) as third academic institution - source-type and geographic diversity expansion.

Cross-source person triangulation: William Chou (Qualcomm) cited via paper's reference to MLPerf paper - same person sourced as Qualcomm representative on the Ignatov 2018 paper. Wiki's named-person inventory triangulates William Chou across two academic sources.

No new entity pages.

Major update:
- LiteRT: significant - LiteRT Next forthcoming framework section; LiteRT 2.0.2 NPU bug section; INT16 kernel limitation; 7 quantization schemes catalog (Table II); onnx2tf alternative pipeline + ai_edge_torch Nov 2025 status; framework-conversion accuracy loss section. Source count 19 to 20.

Minor updates:
- Gemini Nano: Snapdragon 8 Gen 2 / Kryo / Adreno 740 / Hexagon NPU + Micro Tile Inferencing detail. NPU + Dynamic Quantization incompatibility note. Source count 25 to 26.
- AICore: paper doesn't mention AICore - reinforces wiki's pattern that academic / third-party benchmarking happens on LiteRT, not AICore. Two non-overlapping Android AI ecosystems framing strengthened. Source count 16 to 17.

Updates to overview: 37 source count; UCM added as third academic institution; LiteRT Next forthcoming framework added to Confirmed list; LiteRT 2.0.2 NPU bug + LiteRT INT16 kernel limitation + 7 quantization schemes + framework-conversion accuracy loss + NPU + DYN incompatibility + Snapdragon 8 Gen 2 detail + industry energy framings all added. Two non-overlapping Android AI ecosystems pattern noted.

Resolved or strengthened:
- LiteRT Next first sourced - Google's planned next iteration of LiteRT now wiki-tracked.
- LiteRT 2.0.2 NPU bug first sourced - concrete production-friction data point.
- LiteRT INT16 kernel limitation first sourced.
- LiteRT 7-scheme quantization catalog first sourced.
- onnx2tf alternative pipeline first sourced.
- ai_edge_torch Nov 2025 status confirmation - still early-development.
- Framework-conversion accuracy loss first sourced - prior wiki framing of INT8 quantization losses now refined with the conversion-loss caveat.
- Snapdragon 8 Gen 2 / Adreno 740 first sourced.
- Hexagon Micro Tile Inferencing first sourced.
- NPU + DYN incompatibility first sourced as concrete technical limitation.
- Industry energy framings first sourced.
- Two non-overlapping Android AI ecosystems (LiteRT for academic / third-party / custom-ML; AICore for Google GenAI APIs) - pattern strengthened.
- Source-type diversity expanded - third academic institution.
- William Chou Qualcomm triangulated across two academic sources.

New / refined open questions:
- Specific LiteRT Next API surface and migration path from current LiteRT - paper uses LiteRT Next API but doesn't detail specifics.
- Whether other LiteRT versions beyond 2.0.2 also have NPU issues - paper covers only 2.0.2 + 1.4.0 contrast.
- Whether onnx2tf is officially endorsed by Google or purely community alternative - paper uses it but doesn't discuss Google's stance.
- ai_edge_torch maturity timeline - "early development" status consistent across Mar 2026 and Nov 2025 sources, but no projected maturation date.
- Energy / power consumption measurements for the tested chip - paper acknowledges this as future work; not measured in this paper.

Editorial pattern observation: Third academic-origin source. UCM (Spain) joins ETH Zurich (Switzerland). Pattern: academic papers from European universities are the wiki's source-type for "neutral, methodologically rigorous, multi-vendor benchmarking" content. Both ETH Zurich (Ignatov 2018, AI-Benchmark.com) and UCM (this paper) provide concrete on-device performance data + methodology critique that Google sources don't (Google's own benchmarks are vendor-controlled by definition).

Date positioning: Nov 17 2025 falls between wiki's Sept 2025 (MLPerf v5.1) and Dec 2025 (LiteRT for Android v2.1.0) sources. Useful timeline anchor.

NNAPI absence pattern: paper does not mention NNAPI at all (uses LiteRT directly). Confirms NNAPI is now functionally superseded - even custom-ML academic work in Nov 2025 doesn't use NNAPI. Wiki's NNAPI-functional-supersession framing strengthened.

Per no-stubs: No new entity pages. UCM, Iulius Gherasim, Carlos García Sánchez, Snapdragon 8 Gen 2, Adreno 740, Hexagon Processor + Micro Tile Inferencing, Samsung Galaxy Tab S9, onnx2tf, ResNet18-152 family, YOLOv8 n-x family, YOLO11 n-x family - all inline mentions per existing pattern. LiteRT Next is wiki-significant but with one source's mention only, hold for entity page until more sources surface.</new_string>
</invoke></new_string>
</invoke></new_string>
</invoke></new_string>
</invoke></new_string>
</invoke></new_string>
</invoke></new_string>
</invoke></new_string>
</invoke>

4. NEW concept page: `wiki/concepts/lora.md`. First wiki concept page. Consolidates LoRA content scattered across 6+ entity pages: definition, two-mode framework (Google-internal per-API adapters vs developer-facing custom adapters), constraints (GPU-only, attention-layers-only), file size scale (MBs vs GBs), quality benchmarks (+5 to +15 pp over base Nano), historical timeline (May 2024 announcement → May 2025 framework → Mar 2026 deprecation event), trade-offs vs full fine-tuning + prompt engineering. 5 sources cited.

Lint findings deliberately not acted on:
- gemini-in-android-studio entity orphan (newly discovered) — left orphaned-from-entities. Developer tool, no natural entity anchor; appropriately scoped as one-source informational page.
- gemini-pro / firebase-ai cloud cluster isolation — firebase-ai is now connected via the new hybrid AI cross-references; gemini-pro remains in cluster-only. No natural on-device anchor for gemini-pro specifically.
- Quantization concept page candidate — held until a quantization-techniques source surfaces (ai-edge-quantizer README would be the natural trigger).
- XNNPACK concept page candidate — held; covered adequately as inline mention on litert.md.

Index, overview state-of-wiki updated:
- index.md: Concepts section now has 1 entry (was "No concept pages yet"). Firebase AI entry refreshed with hybrid AI framing.
- overview.md: state-of-wiki Concepts row updated 0 → 1.

Editorial pattern observation: This is the first lint pass after the wiki crossed ~25 sources. The verification step caught my own false positives — automated grep-based orphan detection has a high false-positive rate due to escaping subtleties. Recorded as a precedent: before acting on orphan findings, verify each by searching for the file slug directly without escaped path prefixes. Also: this lint produced the wiki's first concept page (LoRA) — sets the precedent for the concepts/ directory and demonstrates that lint passes can surface no-stubs-threshold concept-page candidates that emerge from accumulated cross-entity sourcing.

Per no-stubs: No new entities. The new LoRA concept page is the first non-entity wiki page (per CLAUDE.md page types: entity / concept / source / topic / overview / index / log).</new_string>
</invoke>

## [2026-05-02] ingest | Google I/O 2025 session TRANSCRIPT - Gemini Nano on Android (May 2025)

Transcript manually pasted by Brent (YouTube URL not captured for this transcript). Snapshot at `raw/2025-05-io-google-gemini-nano-android-session-transcript.md`. Source page at `wiki/sources/2025-05-io-google-gemini-nano-android-session-transcript.md`.

High-yield transcript - second only to the I/O 2024 transcript by content volume. Covers Caren Chang (DevRel), Taj Darra (PM), and Sa-ryong Kang (NEW to wiki - role/affiliation not stated).

Major findings:

1. Prompt API was announced at Google I/O 2025 (May 2025). Sa-ryong: "We are introducing a gen AI prompt API... this will be available later this year." 5-month preview-to-ship arc to the Oct 29 2025 alpha. Wiki had no prior public-event anchor for the Prompt API.

2. Rewriting "emojify" verb sourced to May 2025 launch event - pushes back wiki's prior anchor (May 2026 sample README) by ~12 months. Emoji-style output was a launch capability, not a later addition.

3. Kakao Mobility / KakaoT (Korean rideshare/delivery app) - first sourced production user of the Prompt API. May 2025, before Oct 2025 ML Kit ship (accessed via AI Edge SDK predecessor namespace). JSON output format with schema/example prompting first sourced. 40 seconds saved per order. Hybrid AI routing pattern with Gemini Flash cloud fallback when local inference quality insufficient - first sourced concrete hybrid AI architecture.

4. 6+ new Pixel feature production use cases sourced: Google Home Status widget (NEW; cost-savings framing), Messages (NEW), GBoard (NEW), Weather app (NEW), on-device scam detection in Messages + Phone (NEW), Pixel Screenshots app (NEW), Phone by Google with call transcription + calendar action items (NEW).

5. Per-API four-components framework (Taj): base Nano + per-task LoRA + evaluation metrics + optimized prompts. "Optimized prompts" first sourced as a per-API component - implies Google does internal prompt engineering on top of LoRA adapter.

6. "10 lines of code" Summarization integration metric (Taj). "Couple of hours" Envision developer-effort metric (Sa-ryong).

7. Roadmap (Sa-ryong, forward-looking at I/O 2025): German + Spanish added to language expansion (alongside existing EN/JA/KO); audio input support; new on-device Gemma model launched at I/O 2025; Prompt API "later this year" (shipped Oct 29, 2025).

8. Speakers: Caren Chang and Taj Darra confirmed as I/O 2025 speakers (already wiki-tracked authors). Sa-ryong Kang NEW to wiki.

No new entity pages.

Major updates (4):
- Prompt API: I/O 2025 announcement event added to history section (5-month preview-to-ship arc); KakaoT case study with hybrid AI routing pattern; JSON output format with schema/example prompting first sourced.
- GenAI APIs: per-API four-components framework with optimized prompts first sourced; Rewriting "emojify" pushed back ~12 months; Sa-ryong's roadmap items.
- Gemini Nano: 6+ new Pixel feature production use cases sourced; Envision "couple of hours" integration time; Kakao case study reference; language coverage roadmap.
- Summarization API: "10 lines of code" implementation metric; Envision integration case study; ~3,000 English words per 4,000 tokens equivalent.

Minor update:
- AICore: Caren's verbatim transcript inconsistency on internet access flagged at top of page (record what was said + note contradiction with other sources; do not update wiki claims).

Updates to overview: 2025-05-20 historical timeline entry substantially expanded with I/O 2025 transcript content. Source count incremented to 29.

Resolved or major timeline corrections:
- Prompt API I/O 2025 announcement event - new public-event anchor (5 months before Oct 2025 alpha ship).
- Rewriting "emojify" output style - pushed back ~12 months from May 2026 to May 2025 launch event.
- 6+ new Pixel feature production use cases sourced (Google Home / Messages / GBoard / Weather / scam detection / Screenshots / Phone-with-calendar).
- First sourced Prompt API JSON output format with schema/example prompting.
- First sourced concrete hybrid AI routing pattern (Nano on-device + Gemini Flash cloud fallback).
- First sourced concrete user-time-savings metric (40 seconds per KakaoT delivery order).
- First sourced developer-effort metric for any GenAI API integration ("couple of hours" for Envision summarization).
- First sourced code-volume metric for Summarization API (10 lines of code).
- First sourced "optimized prompts" as a per-API component beyond LoRA.
- Token cap clarification: ~3,000 English words per 4,000 tokens (Summarization).
- Languages roadmap extended (German + Spanish added).
- Audio input forward-looking at May 2025; sourced as shipped by Apr 2026.

New / refined open questions:
- Sa-ryong Kang's role/affiliation not stated in transcript.
- Caren's AICore internet-access inconsistency - flagged on aicore.md, not propagated as wiki claim.
- Hybrid AI routing pattern - could anchor a future "hybrid AI" concept page if more sources surface.

Editorial pattern observation: Second high-yield transcript ingest. Reaffirms transcript-as-source editorial precedent set with the I/O 2024 transcript - transcripts capture verbal asides, demos with concrete numbers, partner mentions, vision-statement quotes, and roadmap framing that get stripped from formal documentation. The I/O 2025 transcript adds the source-text-inconsistency precedent (Caren's AICore section): when a transcript contradicts itself within two sentences AND contradicts other wiki sources, flag the inconsistency rather than silently propagating it.

NNAPI absence pattern: still unmentioned across all 29 sources, including this 30-minute Android-track Nano session at I/O 2025.

Per no-stubs: No new entity for Sa-ryong Kang (speaker, inline citation per existing pattern). No new entity for Kakao Mobility / KakaoT (business entity outside wiki domain, same precedent as Shopify / Niantic / Adobe). No new entity for Google Home Status widget / Messages / GBoard / etc. (Google product features, not wiki-domain artifacts in themselves). No new entity for "hybrid AI" pattern yet (one substantive sourcing; flag as concept-page candidate when more sources surface).

## [2026-05-03] ingest | Yin et al. 2024 LLMaaS academic paper (arXiv 2403.11805v1)

Source: Wangsong Yin (Peking University) / Mengwei Xu (BUPT) / Yuanchun Li (Tsinghua AIR) / Xuanzhe Liu (Peking University), "LLM as a System Service on Mobile Devices," arXiv 2403.11805v1, March 18, 2024. PDF pasted by Brent.

Pages created (3):
- raw/2024-03-18-yin-llmaas-paper.md - paraphrased extraction summary
- wiki/sources/2024-03-18-yin-llmaas-paper.md - source page (TL;DR, key claims, contributions)
- **wiki/concepts/llmaas.md** - NEW concept page (LLM as a System Service paradigm); second concept page in the wiki after LoRA

Pages updated (4 entities + 3 wiki-meta):
- aicore.md (major) - LLMaaS exemplification academic framing; AICore "preview" status pushed back to March 2024 (~7 months earlier than wiki's prior Oct 2024 anchor); voice recorder + Gboard smart reply already using AICore by March 2024 (pushes back wiki's prior anchors by 5-14 months)
- gemini-nano.md (major) - Snapdragon 8 Gen 3 / Hexagon 8 Gen 3 NPU + MI14 / Xiaomi 14 SKU detail (fills wiki gap between SD8G2 and SD8 Elite Gen 5); Qualcomm SD8G3 NPU 20 tok/s vendor LLM throughput claim; concrete on-device 7B-LLM context memory data (Llama2-7B 2GB context, recompute 22.92s + 94.57J energy); 4-bit GPTQ + SmoothQuant + 1-bit BitNet quantization first sourcings; Llama2-7B + OPT-7B + Falcon-1B + original Gemma-2B model first sourcings
- prompt-api.md (minor) - "explicit cache management" feature now contextualized in academic LLMaaS framing (KV cache management as the central LLMaaS challenge per the paper)
- litert.md (minor) - adjacent LLM-serving framework ecosystem section added (mllm, vLLM, LMDeploy, MLC-LLM, PowerInfer, LLMCad, GPTQ, SmoothQuant)
- index.md - source count 37→38; Concepts section adds LLMaaS (1→2); entity source counts updated (AICore 17→18, Gemini Nano 26→27, Prompt API 8→9, LiteRT 20→21)
- overview.md - source count 37→38; Concepts count 1→2; March 2024 timeline entry added; LLMaaS academic paradigm added to confirmed-by-sources; AICore preview-status pushed-back-7-months noted; new "Adjacent LLM-serving framework ecosystem" first sourcings; updated source-region cluster count (Google + MLCommons + ETH Zurich + UCM Spain + Peking/BUPT/Tsinghua China = 3 academic-source-region clusters)
- log.md - this entry

Major editorial findings:

1. **First academic theoretical framing for AICore.** Wiki had AICore as a Google product / system service. The Yin et al. paper coins "LLMaaS (LLM as a System Service)" as an academic paradigm and explicitly cites AICore as the canonical exemplification. Verbatim from paper: "An exemplification of LLMaaS paradigm is the recently released Android AICore, a standalone LLM system service that is already in use by several Google apps for on-device summarization and Gboard smart reply." First non-Google AICore mention.

2. **AICore "preview" status pushed back to March 2024.** Wiki's prior earliest AICore mention was Oct 2024 (broad-developer experimental access via AI Edge SDK). The paper sources AICore as a "preview Android system service" already in use by Google products (voice recorder, Gboard smart reply) in March 2024. ~7 months earlier than wiki's prior anchor. Pushes voice recorder anchor back ~5 months (from Aug 2024) and Gboard smart reply anchor back ~14 months (from May 2025 I/O 2025 transcript).

3. **Concrete on-device LLM context memory data first sourced.** Llama2-7B with 4k context window: 2GB context (~50% of model weights). Recompute on Snapdragon 8 Gen 3: 22.92 sec + 94.57 J energy (≈ 1 minute YouTube playback). Loading 4-bit Llama2-7B from disk: 4.76 sec (= 95 tokens of generation time). Decoding a token: 0.05 sec. First wiki data on actual on-device 7B-class LLM operational characteristics.

4. **Snapdragon 8 Gen 3 / Hexagon 8 Gen 3 NPU + MI14 / Xiaomi 14 SKU detail first sourced.** Fills wiki chip lineage gap between Snapdragon 8 Gen 2 (Gherasim Nov 2025) and Snapdragon 8 Elite Gen 5 (AI-Benchmark May 2026). Qualcomm-side LLM throughput vendor claim (20 tok/s for SD8G3 NPU) joins Google's Pixel-side claims (Pixel 9 Pro Tensor G4 Nano: 11 tok/s decode, 510 tok/s prefill).

5. **Wiki's first Chinese academic-institution sourcing.** Three institutions (Peking University, BUPT, Tsinghua AIR). Source-region diversity now 3 academic-region clusters (ETH Zurich Switzerland + UCM Spain + Peking/BUPT/Tsinghua China). Mengwei Xu (BUPT) is a recurring on-device LLM systems researcher.

6. **NEW concept page: LLMaaS.** Second concept page after LoRA. Sets editorial precedent for filing concept pages from academic-paradigm sourcing. Concept page consolidates definition, three rationales (feasibility / memory efficiency / hardware-OS coordination), KV cache as central challenge, AICore as exemplification, LiteRT-LM as the non-LLMaaS counter-model on Android.

7. **Many adjacent first sourcings.** GPTQ + SmoothQuant + 1-bit BitNet quantization techniques. Llama2-7B + OPT family + Falcon-1B + original Gemma-2B (Feb 2024 release) models. mllm + vLLM + LMDeploy + MLC-LLM + PowerInfer + LLMCad LLM-serving frameworks. PagedAttention KV cache mechanism. 6 evaluation datasets (AGnews / Xsum / Samsum / cnn_dailymail / WMT17 / SST-2). MI14 + Xiaomi 14 + Jetson Orin NX + Jetson TX2 devices.

8. **Mobile NPU operator coverage finding.** Per paper Section 2.2: "only the most common 13% of operators can be fully executed on mobile NPUs." Explains why LLMaaS opinionatedness (one chosen LLM) matters architecturally — vendors need to know which architecture to design accelerators for.

9. **Strong contextual interpretation for Prompt API "explicit cache management."** Feature added to `genai-prompt:1.0.0-beta1` (Jan 2026) — wiki had this as a Google-doc-uninterpreted feature. The Yin et al. paper provides academic context: KV cache management is identified as the central LLMaaS architectural challenge, with concrete recompute-cost data (22.92 sec for Llama2-7B 4k context). Most-likely interpretation: KV cache retention/release control to amortize the multi-second recompute cost. Recorded as interpretive reading on prompt-api.md, not as confirmed Google claim.

Editorial precedent:
- Filing a NEW concept page from academic-paradigm sourcing (LoRA was filed from technique-rich existing wiki content; LLMaaS is filed from a single high-yield academic source).
- Academic source providing theoretical framing for an existing Google product page (LLMaaS framing for AICore). Wiki preserves the Google product framing AND adds the academic paradigm framing — they sit alongside, not as replacement.

NNAPI absence pattern: paper does not mention NNAPI either. Pattern continues across now 38 sources (35 ex-Ignatov-2018 — Ignatov 2018 is the only sourced NNAPI-discussing document).

Per no-stubs: No new entity for OPT family / Falcon family / mllm / vLLM / LMDeploy / etc. — all are inline mentions on the LiteRT entity's "Adjacent LLM-serving framework ecosystem" section and on the Gemini Nano entity's quantization-techniques and model-first-sourcing sections. No new entity for Wangsong Yin / Mengwei Xu / Yuanchun Li / Xuanzhe Liu (paper authors, inline citation per existing pattern). No new entity for Peking University / BUPT / Tsinghua AIR (institutions, inline citation per existing pattern). No new entity for KV cache (concept covered within LLMaaS concept page; standalone entry would duplicate). No new entity for "voice recorder" or "Gboard smart reply" Nano use cases (Google product features, not wiki-domain artifacts).

State of wiki after ingest: 38 sources (29 Google + 5 MLCommons + 2 ETH Zurich academic + 1 UCM Spain academic + 1 Peking/BUPT/Tsinghua China academic), 25 entity pages, 2 concept pages (LoRA, LLMaaS), 0 topic pages. Earliest source: Oct 2018 (Ignatov et al.). Latest source ingested: 2024-03-18 paper (filed 2026-05-03).

## [2026-05-03] ingest | Xiao et al. 2026 mobile LLM performance academic paper (arXiv 2410.03613v5)

Source: Jie Xiao / Qianyi Huang / Xu Chen (Sun Yat-Sen University) + Chen Tian (Nanjing University), "Understanding Large Language Models in Your Pockets: Performance Study on COTS Mobile Devices," arXiv 2410.03613v5, paper v1 October 3 2024 → v5 February 9 2026 (5 revisions across 16 months). PDF pasted by Brent.

Pages created (2):
- raw/2026-02-09-xiao-mobile-llm-perf-paper.md - paraphrased extraction summary
- wiki/sources/2026-02-09-xiao-mobile-llm-perf-paper.md - source page (TL;DR, key claims, contributions)

Pages updated (2 entities + 3 wiki-meta):
- gemini-nano.md (major) - **first sourced parameter counts: 1.8B Nano 1 / 3.25B Nano 2 (per Xiao et al. citing Google sources)**; new Parameter counts section; Open questions section updated (parameters partially resolved); cross-vendor LLM throughput context section; wiki-new model families (Llama 3.2 / Qwen3 / Mistral / Phi-3); wiki-new chip SKUs (SD8+G1, SD870, Kirin 9000E, Kirin 985, Apple M1); Apple Intelligence + Copilot+ PC as LLMaaS peers
- litert.md (major) - "Adjacent LLM-serving framework ecosystem" section significantly expanded (llama.cpp + GGUF + K-quant deep depth; MLC LLM + TVM + Qualcomm optimized fork; mnn-llm + AWQ + OdesseyLLM + MQA + FlashAttention); cross-vendor LLM throughput on per-app path table; Mali "better hardware, worse software" pattern; HarmonyOS mmap cold-start bug
- index.md - source count 38→39; entity descriptions updated; new source-list entry
- overview.md - source count 38→39; frontmatter; opening paragraph rewritten; October 2024 → February 2026 timeline entry; ~10 new "Confirmed by sources" bullets covering Xiao 2026 findings
- log.md - this entry

Major editorial findings:

1. **First sourced parameter counts for Gemini Nano.** Resolves a long-standing wiki open question across all prior 38 sources. Verbatim from paper: "Google's Gemini Nano comes in 1.8B and 3.25B sizes, which have been integrated into Pixel 8 Pro." Likely correspondence: Nano 1 = 1.8B, Nano 2 = 3.25B (1.8 × ~1.8 ≈ 3.25 fits Oct 2024 launch blog's "nearly twice the size" framing). Caveat: third-party academic citation, not Google-confirmed in any source the wiki has direct access to. Filed with explicit caveat. nano-v3 / Nano 4 / E2B / E4B parameter counts still open.

2. **Most comprehensive cross-vendor on-device LLM benchmark in wiki.** 7 devices × 4 SoC vendors (Qualcomm, MediaTek, HiSilicon, Apple) × 6 LLMs (Llama 3.2-1B/3B, Llama2-7B, Qwen3-1.7B/4B, Gemma3-1B) × 2 frameworks (llama.cpp, MLC LLM) × 7 quantization schemes. First wiki cross-vendor LLM throughput numbers. Independent confirmation of SD8G3 ballpark from Yin et al. 2024 (~7 tok/s decode independently measured by both teams).

3. **First Apple silicon LLM benchmarks in wiki.** Apple M1 in iPad Pro tested directly alongside Snapdragon / Dimensity / Kirin SoCs. Apple M1 ~10 tok/s decode for Llama2-7B; Apple M1 GPU 92% ALU utilization vs Adreno 750's ~20% (~8× speedup). Out-of-default-scope per CLAUDE.md but contextual.

4. **Mali "better hardware, worse software" finding.** Mali-G720 Immortalis MP12 has 1.5× theoretical FP16 throughput vs Adreno 750 (6456 vs 4314 GFLOPS) but achieves only ~3% ALU utilization on LLM prefill - generic OpenCL kernels mismatched with Mali architecture. Generalizes Gherasim 2025's classical-ML observation to LLM workloads.

5. **Hybrid CPU+GPU within-device inference architectural pattern.** Paper's headline recommendation: GPU for prefill (compute-bound), CPU for decode (memory-bound). **Different "hybrid" from wiki's existing on-device + cloud hybrid** (Kakao Mobility's Nano + Gemini Flash routing). Same word, different scope. Concept-page candidate; flagged, NOT filed yet (1 substantive sourcing). Same editorial precedent as I/O 2025's hybrid AI cloud-fallback pattern.

6. **Many wiki-new chip / framework / technique first sourcings:**
- Chips: SD8+G1, SD870, Kirin 9000E, Kirin 985, Apple M1 + detailed SD8G3 / Dimensity 9300 CPU configurations.
- Frameworks: llama.cpp + GGUF format + K-quant variants (Q3_K_M / Q4_0 / Q4_K_M / Q5_K_M / Q6_K / Q8_0); MLC LLM + Apache TVM compiler + Qualcomm optimized fork; mnn-llm (Alibaba).
- Quantization / attention: AWQ, OdesseyLLM, MQA (Multi-Query Attention), FlashAttention.
- Models: Llama 3.2 family (1B / 3B), Qwen3 family (1.7B / 4B), Mistral-7B, Phi-3 mini (3.8B) / Phi-3 small (7B).
- ARM ISA: smmla, sdot, SVE / SVE2, SME (Scalable Matrix Extension).
- Profilers: Snapdragon Profiler, Arm Streamline, Xcode (as profiler), Perfetto, clpeak.
- System services: Apple Intelligence, Copilot+ PC as LLMaaS peers of AICore.

7. **Concrete DVFS / thermal data.** SD8G3 prime core frequency drops ~50% by inference round 9 under sustained load. Snapdragon DVFS more aggressive than Kirin. Apple GPU DVFS more conservative than Adreno. **HarmonyOS mmap cold-start bug** - 20+ seconds on Kirin 9000E (vs 1.2s warm). First sourced HarmonyOS-specific on-device inference bug.

8. **Concrete energy data.** GPU inference 88% lower energy per token than CPU prefill. INT8 instruction acceleration cuts CPU energy 64%. ~20 mAh per inference round.

9. **Concrete concurrent-execution data.** YOLOv11n + LLM at 8 threads = 90% decode collapse (memory bandwidth contention). Battery temperature 28°C → 47°C in 5 inference runs.

10. **Empirical case for LLMaaS strengthened.** Cross-source: Xiao 2026 (per-app path 2-4 tok/s decode on Armv8-A Android phones) + May 2025 launch blog (LLMaaS path 11 tok/s decode on Pixel 9 Pro) = LLMaaS-served Nano ~3-5× faster than developer-shipped 7B alternatives on equivalent silicon. Shared-LLM efficiency thesis (Yin et al. 2024 LLMaaS paradigm) holds empirically.

11. **NPU NOT evaluated in cross-vendor LLM benchmarks.** Paper explicitly notes vendor NPU SDKs are closed-source; despite vendor LLM-throughput claims (SD8G3 NPU 20 tok/s per Yin et al.), paper says "both solutions remain closed-source and have yet to be validated through real-world applications." Wiki gap reinforced.

12. **Citation-graph connection.** Xiao et al. cites Yin et al. 2024 LLMaaS paper at reference [9] - direct connection to wiki's most recent prior ingest. Chinese academic discourse on on-device LLMs is connecting to itself. Wiki source-region diversity: Switzerland (ETH Zurich) + Spain (UCM) + China (5 institutions, 2 papers) = 3 academic-region clusters across 4 academic papers.

Editorial precedent:
- **Treating third-party academic claims about Google products** - the 1.8B / 3.25B Nano parameter counts are cited from Google's gemini.google.com homepage by Xiao et al., not from a Google-published doc the wiki has direct access to. Filed with caveat: "(per Xiao et al. 2026, citing Google sources)" - not declarative as Google-confirmed. Resolves wiki's open question while preserving epistemic honesty about the citation chain.
- **"Hybrid" terminology disambiguation** - established two distinct "hybrid" inference patterns in the wiki: (a) on-device + cloud (Kakao Mobility, network boundary), (b) within-device CPU+GPU (Xiao et al., processor boundary). Both flagged as concept-page candidates; neither filed yet pending second source.

NNAPI absence pattern: paper does not mention NNAPI either (Ignatov 2018 remains the only NNAPI-discussing wiki source). Pattern continues across 39 sources (38 ex-Ignatov-2018).

Per no-stubs:
- No new entity for llama.cpp / MLC LLM / mnn-llm / TVM / GGUF / K-quant / AWQ / OdesseyLLM / MQA / FlashAttention - all inline mentions on litert.md and gemini-nano.md (research-side ecosystem).
- No new entity for Apple M1 / iPadOS / Apple Intelligence / Copilot+ PC - out of default scope per CLAUDE.md (mention only when contrasted with Android).
- No new entity for HarmonyOS - inline mention only.
- No new entity for Sun Yat-Sen University / Nanjing University / Xiao / Huang / Chen / Tian - inline citations per existing pattern.
- No new entity for Llama 3.2 / Qwen3 / Mistral / Phi-3 model families - inline mentions on gemini-nano.md (LLM family inventory).
- No new entity for Snapdragon 8+ Gen 1 / SD870 / Kirin 9000E / Kirin 985 - inline mentions (chip SKU first sourcings).
- No new concept page for hybrid CPU+GPU within-device inference - flagged as candidate, 1 substantive sourcing.

State of wiki after ingest: 39 sources (29 Google + 5 MLCommons + 2 ETH Zurich academic + 1 UCM Spain academic + 2 Chinese academic papers spanning Peking/BUPT/Tsinghua AIR/Sun Yat-Sen/Nanjing), 25 entity pages, 2 concept pages (LoRA, LLMaaS), 0 topic pages. Earliest source: Oct 2018 (Ignatov et al.). Latest source ingested: 2026-02-09 paper (filed 2026-05-03). Two concept-page candidates flagged: (a) hybrid CPU+GPU within-device inference, (b) hybrid on-device + cloud AI routing - both pending second substantive source before filing.

## [2026-05-03] ingest | Android Authority — Gemini Nano 4 benchmarks (Apr 11 2026)

Source: Robert Triggs / Android Authority, "Gemini Nano 4 benchmarks," published 2026-04-11 at https://www.androidauthority.com/gemini-nano-4-benchmarks-3655763/. Fetched via WebFetch.

Pages created (1):
- wiki/sources/2026-04-11-android-authority-nano-4-benchmarks.md - source page

Pages updated (4 = 2 entities + 2 wiki-meta):
- gemini-nano.md (major) - Nano 4 in dev preview Apr 11; Nano 4 Fast / Full variant naming + likely Gemma 4 E2B / E4B mapping; Gemma 4 parameter counts + memory footprints (resolves Apr 2 "B" open question); concrete Nano 3 + Nano 4 throughput; Tensor G5 TPU specifically; verbosity/time-to-completion caveat; thinking mode + tool calling + structured outputs + system prompts upcoming; Pixel 10 Pro XL device first sourcing; "60% less battery" refined as TPU-specific
- aicore-developer-preview.md (minor) - Apr 11 anchor that Nano 4 is benchmarkable in preview channel; preview-channel-mapping open question partially resolved (Apr 11 preview = Nano 4 Fast + Full); Gemma 4 E2B/E4B parameter detail propagated
- index.md - source count 39→40; entity descriptions updated for gemini-nano.md and aicore-developer-preview.md; new source-list entry; opening paragraph notes 6 source-type clusters
- overview.md - source count 39→40; frontmatter; opening paragraph notes 6 source-type clusters; April 2026 timeline entry; ~7 new "Confirmed by sources" bullets covering Apr 11 findings
- log.md - this entry

Major editorial findings:

1. **Wiki's first tech-press / journalism source.** Source-type clusters now 6: Google + Google product blogs + MLCommons + ETH Zurich academic + UCM Spain academic + Chinese academic (2 papers) + Android Authority tech-press. Sets editorial precedent: tech-press cited as journalism (different epistemic weight from Google blogs / academic papers); useful for early-availability data + reality-checking vendor claims; inline citations for journalists per existing pattern.

2. **Nano 4 in AICore Developer Preview as of Apr 11 2026 - 9 days after Apr 2 announcement.** Tightens Apr 2 forecast → real-and-benchmarkable arc dramatically. Google said "later this year" → tech press has Nano 4 benchmarks in 9 days. Implies Nano 4 was already in dev preview at the time of the Apr 2 announcement.

3. **NEW Nano 4 Fast / Nano 4 Full variant naming.** Wiki had Gemma 4 E2B / E4B from Apr 2. Fast / Full is the productized Nano-side equivalent. Likely correspondence: Fast ↔ E2B (smaller, faster), Full ↔ E4B (larger, more accurate). Article doesn't state explicitly - filed as inferred mapping with caveat. Notable architectural shift: prior Nano 1 → 2 → 3 followed single-line scaling; Nano 4 splits into a speed-vs-quality two-tier strategy.

4. **First sourced Gemma 4 parameter counts + memory footprints.** E2B = ~2B params / 4.2 GB; E4B = ~4B params / 5.9 GB. Resolves Apr 2 source's "B" suffix open question - confirms "B" = billion parameters.

5. **Cross-generation Nano parameter scaling pattern emerges.** Combining with Xiao et al. Feb 2026 Nano 1 = 1.8B / Nano 2 = 3.25B sourcing: Nano 1 = 1.8B, Nano 2 = 3.25B, Nano 4 Fast = ~2B, Nano 4 Full = ~4B. **Google's Nano parameter range stayed in 1.8 - 4B band across 4 generations.** Google has stopped strict upscaling and moved to two-tier speed-vs-quality split for Nano 4.

6. **First sourced concrete Nano 4 throughput.** Pixel 10 Pro XL Tensor G5 TPU: Nano 3 = 9.6 / Nano 4 Fast = 19.14 (~2×) / Nano 4 Full = 5.3 tok/s decode. **First sourced Nano 3 decode rate** (May 2025 had 11 t/s decode for nano-v2 on Pixel 9 Pro; Aug 2025 had 940 t/s prefix for nano-v3 on Pixel 10 Pro but no decode; Apr 11 article fills the Nano 3 decode gap).

7. **Tensor G5 TPU first sourced specifically.** Wiki's accelerator naming for Tensor was previously generic NPU / Tensor. TPU is the specific Google term. Apr 2 "60% less battery" claim now refined as TPU-specific (not generic across CPU / GPU paths).

8. **Verbosity / wall-clock time-to-completion caveat.** Nano 4 Fast produces 50%+ more text for same queries - wall-clock time-to-completion can be SLOWER than Nano 3 despite 2× tok/s decode. **Important caveat for wiki's existing throughput-as-metric framing.** Vendor metrics like "up to 4× faster" measure throughput, not user wall-clock latency.

9. **"Thinking mode" first sourcing for Nano.** Chain-of-thought reasoning capability planned. Plus tool calling, structured outputs, system prompts as Nano 4 upcoming features. Aligns with broader industry trend (DeepSeek-R1 reasoning model in MLPerf v5.1 Sept 2025).

10. **No Samsung Exynos in Nano 4 vendor list** - article explicitly notes Google + MediaTek + Qualcomm only. Reinforces wiki's existing Exynos-NPU gap (open question: how Samsung Galaxy phones with Exynos in some regions access AICore / Nano).

11. **Pixel 10 Pro XL device first sourced.** Wiki had Pixel 10 (generic) and Pixel 10 Pro from prior sources. Pixel 10 Pro XL is the larger variant - first specific sourcing.

Editorial precedent set:
- **First tech-press / journalism source.** Different epistemic weight than first-party docs (Google blogs) and peer-reviewed academic papers. Citations should use phrasing like "per Android Authority's testing" rather than declarative. Useful for: (a) early-availability data that hasn't reached Google's official docs yet (Apr 2 forecast → Apr 11 benchmark, 9-day gap); (b) reality-checking vendor claims (Google "up to 4× faster" → Android Authority concrete 2× decode rate measured); (c) practical-UX considerations Google blogs gloss over (verbosity / wall-clock time-to-completion).
- **Tech-press journalists get inline citations** like academic paper authors; no standalone entity per no-stubs.
- **Mapping inference** (Nano 4 Fast ↔ Gemma 4 E2B) flagged as inferred not stated. Same precedent as the Xiao 2026 Nano 1 = 1.8B / Nano 2 = 3.25B mapping.

Per no-stubs:
- No new entity for Robert Triggs / Android Authority - inline citations.
- No new entity for Tensor G5 / Pixel 10 Pro XL - inline mentions on gemini-nano.md (chip / device first sourcings).
- No new entity for "Nano 4 Fast" / "Nano 4 Full" - subsections on gemini-nano.md (variants, not standalone artifacts).
- No new concept page for two-tier on-device LLM strategy - 1 substantive sourcing; flag as candidate.
- No new concept page for "thinking mode" - 1 substantive sourcing for Nano specifically; flag as candidate (DeepSeek-R1 from MLPerf v5.1 source is adjacent context).

NNAPI absence pattern: article doesn't mention NNAPI either. Pattern continues across 40 sources (39 ex-Ignatov-2018).

State of wiki after ingest: 40 sources (29 Google + 5 MLCommons + 2 ETH Zurich academic + 1 UCM Spain academic + 2 Chinese academic papers + 1 Android Authority tech-press), 25 entity pages, 2 concept pages (LoRA, LLMaaS), 0 topic pages. Source-type clusters now 6. Earliest source: Oct 2018 (Ignatov et al.). Latest source ingested: 2026-04-11 article (filed 2026-05-03). Three concept-page candidates flagged: (a) hybrid CPU+GPU within-device inference, (b) hybrid on-device + cloud AI routing, (c) two-tier on-device LLM strategy (speed-vs-quality variants like Nano 4 Fast/Full) - all pending second substantive source before filing.

## [2026-05-03] ingest | Google Blog DeepMind "Gemma 4" announcement (Apr 2 2026)

Source: Clement Farabet (VP Research, Google DeepMind) + Olivier Lacombe (Group PM, Google DeepMind), "Gemma 4," published 2026-04-02 at https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/. Fetched via WebFetch. **Distinct from existing same-day Android Developers Blog Gemma 4 source** (different blog, different team, different scope).

Pages created (2):
- wiki/sources/2026-04-02-google-blog-gemma-4.md - source page (full Gemma 4 lineup, license, framework breadth, customer use cases, Gemini 3 lineage)
- **wiki/entities/gemma.md - NEW entity page (Gemma family)** — consolidates Gemma content previously scattered across 6+ sources

Pages updated (3 entities + 3 wiki-meta):
- gemini-nano.md (major) - Three-tier Gemini 3 → Gemma 4 → Nano 4 pipeline section; full Gemma 4 lineup (4 variants); "Effective parameters" semantic; **128K context window first sourced for Nano 4** (resolves long-standing open question); MoE first sourced; function calling + structured JSON + system instructions as base capabilities (refines Apr 11 "upcoming" framing); video + native audio in E2B/E4B; Open Questions section updated (parameters + context length largely resolved)
- aicore-developer-preview.md (minor) - Two coordinated Apr 2 2026 launches noted; Gemma 4 base capabilities clarification; Android Studio Agent Mode added
- litert.md (minor) - "Broader Gemma 4 framework ecosystem" subsection added (~17 frameworks including ~14 wiki-new first sourcings); "Gemma 4 hardware vendor support" subsection added (AMD ROCm + NVIDIA Blackwell + Google Trillium/Ironwood TPU first sourcings)
- index.md - source count 40→41; entities count 25→26 (new Gemma entry alphabetical between Gemini Flash and Gemini in Android Studio); entity descriptions updated for gemini-nano.md, aicore-developer-preview.md, litert.md; new source-list entry; opening paragraph updated
- overview.md - source count 40→41; entities 25→26; frontmatter; April 2 2026 timeline entry added (two coordinated same-day launches); ~12 new "Confirmed by sources" bullets covering Apr 2 Google Blog findings; Gemma entity page noted in state-of-wiki
- log.md - this entry

Major editorial findings:

1. **First wiki sourcing of Google DeepMind as a publication org.** Wiki's prior Google org names: Google AI Edge platform / Core Machine Learning / Google Silicon team / Android team / ML Kit team. DeepMind is the model-research org upstream of all of these. Authors Clement Farabet (VP Research) + Olivier Lacombe (Group PM) added to wiki's named-individuals inventory.

2. **Two coordinated same-day Apr 2 2026 launches** on different Google blogs:
- Android Developers Blog (Android team scope, AICore-specific)
- Google Blog (DeepMind team, full Gemma 4 lineup)
Same date, different audiences, different framings. Wiki now treats them as distinct sources with cross-references.

3. **Full Gemma 4 lineup is 4 variants, not 2.** Wiki had only E2B/E4B from the Android-team Apr 2 source. Adds: 26B MoE (26B total / 3.8B activated) + 31B Dense. **First wiki sourcing of MoE (Mixture of Experts) for Gemma family.**

4. **"E" = "Effective parameters" semantic first sourced.** Resolves the prefix-meaning ambiguity from Apr 2 Android source (which gave "B" suffix without explaining "E"). Now confirmed: E2B = 2B Effective parameters; E4B = 4B Effective parameters.

5. **128K context window for Gemma 4 edge variants first sourced** (256K for cloud variants). **Wiki's first sourced context window for any Google on-device LLM** — resolves a long-standing open question across all prior 39 sources. Likely Nano 4 inherits 128K from Gemma 4 E2B/E4B base. Caveat: inferred for Nano 4 via Gemma 4 E2B/E4B base; not directly Google-stated.

6. **Gemini 3 → Gemma 4 → Gemini Nano 4 upstream lineage made explicit.** "Built from same world-class research and technology as Gemini 3." Wiki's first end-to-end sourced model-family pipeline: cloud research → open weights → on-device productization. Implies Google uses Gemma as a "research distillation" of cloud Gemini that then gets productized as Nano.

7. **Function calling + structured JSON + system instructions are Gemma 4 BASE capabilities, not Nano 4 "upcoming."** Refines Apr 11 Android Authority framing — those were already shipped in the open Gemma 4 weights; the "upcoming" framing referred to AICore Dev Preview rollout schedule for the Android-developer API surface, not the model capabilities themselves.

8. **Multimodal expanded to video + native audio (E2B/E4B).** Wiki had image-input-only previously. Video processing AND native audio for "speech recognition and understanding" in E2B/E4B both first sourced. Implies Nano 4 has native speech baked into the base model.

9. **First sourced Gemma adoption metrics:**
- 400 million total Gemma downloads across all generations
- 100,000+ "Gemmaverse" community variants
- 31B Dense = #3 open model on Arena AI text leaderboard
- 26B MoE = #6 open model on Arena AI text leaderboard

10. **First sourced Apache 2.0 license for Gemma family** + **first sourced concrete Gemma customers** (INSAIT BgGPT Bulgaria; Yale Cell2Sentence-Scale cancer therapy).

11. **Massive framework compatibility sourcing.** ~17 frameworks listed; ~14 wiki-new first sourcings: TRL, Transformers.js, Candle, MLX (Apple), NVIDIA NIM, NVIDIA NeMo, LM Studio, Unsloth, SGLang, Cactus, Baseten, MaxText (JAX), Tunix (JAX), Keras. The breadth implies app developers have many alternatives to LiteRT-LM for Gemma 4 on-device deployment.

12. **Hardware vendor list expanded:**
- NVIDIA Blackwell GPUs (first wiki sourcing of Blackwell)
- NVIDIA Jetson Orin Nano (already mentioned in test devices)
- NVIDIA NIM (first sourcing)
- AMD ROCm (FIRST WIKI SOURCING of AMD AI compute path - wiki had no AMD before)
- Google Trillium TPU + Ironwood TPU (first wiki sourcings of datacenter TPU SKUs)
- Sovereign Cloud (first sourcing)

13. **Android Studio Agent Mode first sourced** — Gemma 4 supports Agent Mode beyond Gemini in Android Studio's existing AI coding companion. Suggests on-device agentic developer tooling.

14. **NEW Gemma entity page created.** Consolidates Gemma family content previously scattered across 6+ sources (Yin 2024, Mar 2026 MediaPipe LLM, Apr 2 Android Gemma 4, May 2026 Gallery, Apr 11 Android Authority, this source). Per no-stubs: substantive content backing it (400M downloads, 4-variant Gemma 4 lineup, Apache 2.0, Gemmaverse, customer use cases, full generation history Gemma 1/2/3/4, specialized fine-tunes FunctionGemma 270m + EmbeddingGemma + Gemma 7B + Gemma-3n).

Editorial precedent set:
- **Same-date / different-blog publishing pattern.** Two distinct sources on the same date (Apr 2 2026) covering related but not identical content (Android-team scope vs DeepMind broader scope). Wiki files them as separate sources with explicit cross-references.
- **Cloud-tier Gemma 4 variants** (26B MoE + 31B Dense) noted as inline mentions on Gemma entity but not a primary wiki focus per CLAUDE.md scope (out of default; mentioned for context).
- **DeepMind as a sourced publication org distinct from Google product orgs.** Wiki now distinguishes DeepMind (research) from Google AI Edge / ML Kit / Android (productization) in source attributions.

NNAPI absence pattern: this source doesn't mention NNAPI either. Pattern continues across 41 sources (40 ex-Ignatov-2018).

Per no-stubs:
- No new entity for Clement Farabet / Olivier Lacombe / Google DeepMind / INSAIT / Yale / Arena AI - inline citations.
- No new entity for individual frameworks (TRL / MLX / Candle / etc.) - inline mentions on litert.md.
- No new entity for 26B MoE / 31B Dense Gemma 4 variants - subsections on gemma.md (out of CLAUDE.md primary scope; cloud).
- No new entity for NVIDIA Blackwell / Jetson Orin Nano / AMD ROCm / Trillium / Ironwood - inline mentions on litert.md (cross-vendor hardware).
- No new entity for Android Studio Agent Mode - 1 mention; flag as candidate if more sources surface.
- No new entity for Gemini 3 - upstream cloud model; CLAUDE.md scope says cloud out-of-default; inline mentions only on gemma.md and gemini-nano.md.

State of wiki after ingest: 41 sources (30 Google including 1 Google DeepMind + 5 MLCommons + 2 ETH Zurich academic + 1 UCM Spain academic + 2 Chinese academic papers + 1 Android Authority tech-press), **26 entity pages** (added Gemma), 2 concept pages (LoRA, LLMaaS), 0 topic pages. Source-type clusters: 6. Earliest source: Oct 2018 (Ignatov et al.). Latest source ingested: 2026-04-02 Google Blog DeepMind (filed 2026-05-03). Three concept-page candidates still flagged: (a) hybrid CPU+GPU within-device inference, (b) hybrid on-device + cloud AI routing, (c) two-tier on-device LLM strategy (speed-vs-quality variants).

## [2026-05-03] ingest | Android Developers Blog "Gemma 4: A new standard for local agentic intelligence" (Apr 2 2026)

Source: Matthew McCullough (VP Product Management, Android Development), "Gemma 4: A new standard for local agentic intelligence," published 2026-04-02 at https://android-developers.googleblog.com/2026/04/gemma-4-new-standard-for-local-agentic-intelligence.html. Fetched via WebFetch. **Distinct from existing Apr 2 Android Developers Blog Gemma 4 source** (different post, different URL slug, different angle, different author).

Pages created (1):
- wiki/sources/2026-04-02-android-developers-gemma-4-agentic.md - source page (third Apr 2 2026 Gemma 4 source; second Android Developers Blog post same day)

Pages updated (4 entities + 3 wiki-meta):
- gemini-nano.md (minor) - **NEW Installed base section** (140+ million devices first sourcing); McCullough author credit; "local agentic intelligence" framing; Android Bench mention; cross-corroboration of Nano 4 GA destination
- aicore.md (minor) - **NEW Deployment scale section** (140+ million Nano-on-AICore deployments); reinforces hypothesis (B) Mainline-style distribution given 13 OEMs × 140M+ scale
- aicore-developer-preview.md (minor) - "Notable preview launches" section updated to reflect three coordinated Apr 2 launches (was two); McCullough VP authorship + agentic-intelligence positioning + Nano 4 GA destination noted
- gemma.md (minor) - "Marketing framing" section adds McCullough's "new standard for local agentic intelligence" framing; NEW "Three coordinated Apr 2 2026 Gemma 4 launches" table consolidating all three sources
- index.md - source count 41→42; entity descriptions updated for AICore (19 sources), AICore Dev Preview (6 sources), Gemini Nano (31 sources), Gemma (10 sources); new source-list entry; opening paragraph updated
- overview.md - source count 41→42; frontmatter; April 2 timeline entry refined ("three coordinated launches" not "two"); ~6 new "Confirmed by sources" bullets covering Apr 2 McCullough findings (140M+ installed base, 3-launch coordination, McCullough author, "local agentic intelligence" framing now ≥2-source threshold for concept-page candidacy, Android Bench, Nano 4 GA destination)
- log.md - this entry

Major editorial findings:

1. **MAJOR: First sourced concrete Gemini Nano installed base — 140+ million devices.** Past-tense framing implies cumulative across Nano 1/2/3 generations PRIOR to Nano 4 launch. **Wiki had no installed-base figure across all 41 prior sources.** This is the standout finding from this source. **Reinforces AICore deployment scale** since AICore is the Android-phone Nano substrate. **Reinforces hypothesis (B) Mainline-style distribution** since 140M+ × 13 OEMs requires platform-managed distribution at Play-services / Mainline scale (not Pixel-only OTA). For context: Pixel installed base is historically ~50-70M, so the bulk of 140M+ is non-Pixel OEMs across the 13-OEM list. **140M+ ≈ 5% of Android global installed base.**

2. **First wiki sourcing of Matthew McCullough** (VP Product Management, Android Development). VP-level executive at Android Development. Wiki's prior named individuals from Google product orgs were mostly engineering / DevRel / PM individual contributors. McCullough at VP Product Mgmt level signals Gemma 4 is a Google strategic priority, not just a feature launch.

3. **Three coordinated Apr 2 2026 Gemma 4 launches now confirmed** (was two before this ingest):
- (a) Android Developers Blog #1 - "Announcing Gemma 4 in the AICore Developer Preview" - AICore-specific scope, code samples
- (b) Google Blog DeepMind - "Gemma 4" - Farabet + Lacombe, broader scope
- (c) Android Developers Blog #2 (this source) - McCullough VP, "local agentic intelligence" positioning
**Two distinct Android Developers Blog posts on the same day** suggests Android team partitioned messaging by audience (technical onboarding vs product positioning).

4. **"Local agentic intelligence" framing now reaches ≥2-source threshold** for concept-page candidacy. Wiki has this framing across:
- Apr 2 Google Blog DeepMind: "agentic workflows" + function calling + structured JSON
- Apr 11 Android Authority: "agentic" upcoming features
- Apr 2 McCullough (this source): "local agentic intelligence" headline framing
**If a future source surfaces, "Agentic on-device" deserves a concept page.** Currently flagged as concept-page candidate.

5. **First wiki sourcing of "Android Bench"** - planned to include Gemma 4 in future release. Sparse - unclear whether Google-internal benchmark suite or public, what it benchmarks, how it relates to MLPerf Mobile / AI-Benchmark / other suites. Flagged as future-source candidate.

6. **Nano 4 GA destination clarified.** "New flagship Android devices later this year" implies Pixel 11 / equivalent late 2026 flagships ship with Nano 4 productized. Pattern matches prior Pixel-launch-as-Nano-version-anchor (Pixel 10 Aug 2025 = nano-v3 launch).

7. **Cross-corroborations (no new info, reinforces existing wiki claims):**
- "Up to 4× faster" + "up to 60% less battery" (matches Apr 2 + Apr 11)
- Gemma 4 → Gemini Nano 4 productization (matches Apr 2)
- Apache license (matches Apr 2 Google Blog)
- Android Studio Agent Mode (matches Apr 2 Google Blog)
- AICore Developer Preview availability (matches Apr 2 + Apr 11)

Editorial precedent set:
- **Multiple-post-same-day pattern from a single org.** Two distinct Android Developers Blog posts on the same date (Apr 2 2026) covering related but not identical Gemma 4 content (technical AICore-specific + positioning agentic-intelligence). Wiki files them as separate sources with explicit cross-references and treats audience-partitioning as the inferred reason.
- **VP-level Google authorship as significance signal.** Wiki's prior Google authors (Aaron Karp, Cormac Brick, etc.) were IC-level. McCullough at VP Product Management is the wiki's first VP-level Google author — flag as significance signal for the launch importance.

NNAPI absence pattern: this source doesn't mention NNAPI either. Pattern continues across 42 sources (41 ex-Ignatov-2018).

Per no-stubs:
- No new entity for Matthew McCullough - inline citation per existing precedent.
- No new entity for Android Bench - sparse 1-mention sourcing; flagged as future-source candidate.
- No new entity for "local agentic intelligence" - now ≥2-source threshold for concept-page candidacy; flag for future filing.
- No new concept page for "agentic on-device" yet - flag as candidate (3 substantive sourcings now: Apr 2 Google Blog, Apr 11 Android Authority, this Apr 2 McCullough source); pending one more substantive source before filing per existing precedent (LLMaaS concept-page filed at single-source threshold because it was a high-yield academic paradigm-naming source; this would be filing at 3-source threshold).

State of wiki after ingest: 42 sources (31 Google including 1 Google DeepMind + 5 MLCommons + 2 ETH Zurich academic + 1 UCM Spain academic + 2 Chinese academic papers + 1 Android Authority tech-press), 26 entity pages, 2 concept pages (LoRA, LLMaaS), 0 topic pages. Source-type clusters: 6. Earliest source: Oct 2018 (Ignatov et al.). Latest source ingested: 2026-04-02 Android Developers Blog McCullough post (filed 2026-05-03). Concept-page candidates flagged: (a) hybrid CPU+GPU within-device inference, (b) hybrid on-device + cloud AI routing, (c) two-tier on-device LLM strategy, (d) **"local agentic intelligence" / agentic-on-device pattern** (now ≥3 sourcings - actively monitoring for filing trigger).

## [2026-05-03] lint | Health-check pass (post-ingest backlog)

Ran lint health check after rapid Apr-May 2026 ingest velocity. Brent approved acting on all 6 prioritized findings.

Pages created (3):
- wiki/concepts/agentic-on-device.md - NEW concept page (third concept page after LoRA + LLMaaS); concept-page candidate threshold met (≥3 substantive sourcings: Apr 2 Google Blog DeepMind + Apr 11 Android Authority + Apr 2 McCullough)
- wiki/entities/tensor-g-series.md - NEW entity page; consolidates Tensor G3/G4/G5/G6 cross-generation lineage previously scattered; first sourced TPU naming (vs prior generic NPU/Tensor framing); throughput numbers across Pixel 9 Pro / 10 Pro / 10 Pro XL; Tensor → datacenter TPU sibling lineage (Trillium + Ironwood)
- wiki/entities/snapdragon.md - NEW entity page; consolidates Snapdragon 820/835/845 (2018) → 870 / 8+G1 / 8G2 / 8G3 / 8 Elite / 8 Elite Gen 5 lineage; Kryo CPU + Adreno GPU + Hexagon NPU subsystems; SNPE → QNN SDK lineage; Mali "better hardware, worse software" comparison context; Hexagon NPU + Dynamic Quantization incompatibility; vendor LLM throughput claims

Raw snapshots created (3 - filling pattern-consistency gap):
- raw/2026-04-11-android-authority-nano-4-benchmarks.md
- raw/2026-04-02-google-blog-gemma-4.md
- raw/2026-04-02-android-developers-gemma-4-agentic.md

Tag drift fixes (2):
- 2026-04-02-android-developers-gemma-4-agentic.md: tag `ai-core` → `aicore` (was 1 outlier; rest of wiki uses `aicore`)
- llmaas.md: added `concept` tag (was missing; lora.md had it; both concept pages now consistent)

Stale claim fixed (1):
- overview.md: "Mobile LLM performance numbers landscape" bullet refined - was "no neutral cross-vendor mobile LLM benchmark"; now distinguishes industry-standard (still no MLPerf Mobile LLM) from academic (Xiao et al. 2026 IS exactly that)

Gemma orphan fix (10 entity link additions):
- aicore.md, aicore-developer-preview.md, ai-edge-gallery.md, genai-apis.md, prompt-api.md, summarization-api.md, ml-kit.md, litert.md, litert-lm.md, mediapipe-tasks.md - all 10 now have Gemma link in See also section
- Gemma went from 1 inbound entity link → 11 inbound entity links

Wiki-meta updates:
- index.md - source count comment updated to reflect 28 entities + 3 concepts; added Snapdragon + Tensor G-series entity entries; added Agentic on-device concept entry
- overview.md - state-of-wiki table updated (entities 26→28, concepts 2→3); cross-vendor benchmark stale claim refined
- log.md - this entry

Lint findings backlog status:

ACTIONED (6 items):
1. ✅ Fix gemma.md orphan status (10 entity link refresh)
2. ✅ Create 3 missing raw snapshots
3. ✅ Fix ai-core and concept tag drifts
4. ✅ File "agentic on-device" concept page
5. ✅ Refine overview.md cross-vendor benchmark stale claim
6. ✅ Create Tensor G-series + Snapdragon family entity pages

NOT YET ACTIONED (lower-priority items from lint, deferred):
- Date-tag normalization (`apr-2-2026` / `april-2026` / `march-2024` etc.) - low-priority cleanup
- gemini-in-android-studio.md thinly linked (1 inbound) - could add link from gemma.md (Android Studio Agent Mode); minor
- non-google + third-party tag pair inconsistency - low-priority
- 18 entity pages with older `updated:` timestamps - no immediate stale claims spotted; periodic re-verification recommended
- FunctionGemma 270m / EmbeddingGemma future-source candidates - need more sourcing before filing
- Thinking mode / Android Bench / llama.cpp / MLC LLM as standalone entities - future-source candidates

State of wiki after lint pass: 42 sources (no new sources), **28 entity pages** (added Snapdragon + Tensor G-series), **3 concept pages** (added Agentic on-device + LLMaaS + LoRA), 0 topic pages. Source-type clusters: 6. **Gemma entity now well-linked** (1 → 11 inbound entity links). All 42 sources have raw snapshots (was 39/42 before pass). Tag drift on `ai-core` and `concept` resolved. Cross-vendor benchmark stale claim in overview refined.
