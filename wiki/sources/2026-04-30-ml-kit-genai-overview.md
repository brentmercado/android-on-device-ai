---
title: "Overview of the ML Kit GenAI APIs (developers.google.com hub)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developers.google.com/ml-kit/genai
fetched: 2026-05-02
publisher: Google (developers.google.com / ML Kit)
publication_date: 2026-04-30 (page-reported "last updated")
raw: ../../raw/2026-04-30-ml-kit-genai-overview.md
tags: [google, android, ml-kit, genai-apis, gemini-nano, devices, oems, samsung, oneplus, xiaomi, vivo, oppo, runtime-constraints, error-model]
---

# Overview of the ML Kit GenAI APIs (developers.google.com hub)

The ML Kit GenAI APIs hub page. Highest-yield source so far for **breadth**: status labels per API (5 Beta + 1 Alpha), per-API device support across 13 OEMs (breaks the Pixel-exclusive sourced state), runtime error model (`ErrorCode.BUSY` / `PER_APP_BATTERY_USE_QUOTA_EXCEEDED` / `BACKGROUND_USE_BLOCKED`), foreground-only execution constraint, and `getBaseModelName()` runtime version-detection API. Still does not address Gradle artifact coordinates, AICore distribution mechanism, or AI Edge SDK rename.

## Citation

- **URL:** https://developers.google.com/ml-kit/genai
- **Page-reported "last updated":** 2026-04-30
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-04-30-ml-kit-genai-overview.md](../../raw/2026-04-30-ml-kit-genai-overview.md)

## TL;DR

Hub / inventory page for the ML Kit GenAI APIs. Six APIs confirmed (Prompt, Summarization, Proofreading, Rewriting, Image Description — all **Beta**; Speech Recognition — **Alpha**). **Pixel-exclusive sourced state ends here:** 13 OEMs run the feature APIs (Google, Honor, iQOO, Motorola, OnePlus, OPPO, POCO, realme, Samsung, vivo, Xiaomi). The Prompt API is split by Nano version (nano-v2 cohort vs nano-v3 cohort). Speech Recognition has a **Basic mode** (Android API 31+, broad device support) and an **Advanced mode** (Pixel 10 only, "more devices in development"). Runtime constraints: foreground-only execution, per-app inference quota, per-app battery quota, all surfaced via concrete error codes. `getBaseModelName()` returns the on-device Nano version. **AICore distribution mechanism still not addressed; current Gradle coordinates still not given; AI Edge SDK rename still not declared.**

## Key claims

1. **Six GenAI APIs with status labels** — Beta: Prompt, Summarization, Proofreading, Rewriting, Image Description. Alpha: Speech Recognition. None GA.
2. **Feature APIs run on 13 manufacturers:** Google (Pixel 9, Pixel 10), Honor, iQOO, Motorola, OnePlus, OPPO, POCO, realme, Samsung (Galaxy S25, S26, Z Fold7), vivo, Xiaomi.
3. **Prompt API splits by Nano version:**
   - nano-v2: Pixel 9, plus select OnePlus / OPPO / realme / Samsung / Xiaomi.
   - nano-v3: Pixel 10, Honor Magic 8 Pro, OnePlus 15, Samsung Galaxy S26, vivo X200 series.
4. **Speech Recognition Basic mode** — "available on most Android devices with **API level 31 and higher**." First sourced minimum Android version.
5. **Speech Recognition Advanced mode** — Pixel 10 only; "more devices in development."
6. **Runtime error model (first enumerated):**
   - `ErrorCode.BUSY` — short-period rate limit. Recommendation: exponential backoff.
   - `ErrorCode.PER_APP_BATTERY_USE_QUOTA_EXCEEDED` — long-duration / daily battery quota.
   - `ErrorCode.BACKGROUND_USE_BLOCKED` — background use blocked.
7. **Foreground-only execution.** "GenAI API inference is permitted only when the app is the top foreground application." No background-service exception.
8. **`getBaseModelName()`** — first sourced runtime API for reading the on-device Nano version.
9. **AICore characterization confirmed:** "an Android system service" enabling "on-device execution of GenAI foundation models."
10. **Same privacy framing** as prior sources: "Input, inference, and output data is processed locally"; "no additional server cost incurred for each API call"; "Developers are solely responsible for the safety…"
11. **Per-API doc URLs:** `/ml-kit/genai/<api>/android` for each, plus Prompt-API-specific deep dives at `/get-started`, `/evaluate-prompt`, `/select-model`.
12. **No Gradle artifact coordinates.** No code snippets on the hub. No package names.
13. **No AICore distribution mechanism** statement.
14. **No "AI Edge SDK" mention.**

## Notable details

- **Sample repos:** `github.com/googlesamples/mlkit/tree/master/android/genai` (ML Kit GenAI quickstart), `github.com/android/ai-samples` (Android AI Catalog).
- **`com.google.ai.edge.aicore:aicore:0.0.1-exp01`** (the Oct 2024 launch artifact) is **not** referenced on this page — neither confirmed maintained nor deprecated.
- **Per-API doc structure** is inverted from what one might expect: the hub has the device support and runtime constraints; per-API pages have the implementation details (Gradle, code, error handling specifics).

## Contradictions / agreements with other sources

vs. [Aug 2025 update post](./2025-08-22-latest-gemini-nano-blog.md):

- **Device-list expansion confirms** the prior open question. Aug 2025 was Pixel-only in concrete naming; this hub shows substantial OEM breadth as of Apr 2026. The expansion happened sometime in those eight months but isn't dated.
- **API set is consistent.** Aug 2025 highlighted four (Summarization, Proofreading, Rewriting, Image Description); this hub confirms all six. The Aug 2025 omissions of Prompt and Speech Recognition were highlight choices, not status indicators.

vs. [Apr 2026 Gemma 4 announcement](./2026-04-02-gemma-4-aicore-dev-preview.md):

- **Hardware vendor scope is consistent.** Apr 2026 named Google/MediaTek/Qualcomm as accelerator vendors; this hub names 13 OEMs that ship those accelerators. Together they paint the supply chain.
- **API surface continuity:** Apr 2026 source shows `GenerativeModel.getClient(...)`. This hub mentions `getBaseModelName()` as another method on the same surface. Both are consistent with the post-rename API.

vs. [Android dev Gemini Nano deep-dive](./2026-05-01-android-developer-gemini-nano.md):

- **AICore "system service" characterization** is identical. Agreement.
- **Privacy claims** are identical. Agreement.
- **Developer-responsibility-for-safety language** is identical. Agreement.
- **Foreground-only constraint is new** — not surfaced on the deep-dive page. Hub adds this.

vs. [AICore Developer Preview](./2026-05-01-aicore-dev-preview.md):

- **`ErrorCode.BUSY`** matches the "BUSY" error mentioned on the preview page. Same constraint, more explicit code identifier here.
- **Per-app battery quota** is new and adds a second quota dimension beyond the rate-limit BUSY error.

## Resolved / partially resolved open questions

- **Per-API device list** — fully sourced for the first time. 13 OEMs for feature APIs; per-Nano-version split for Prompt API.
- **Non-Pixel device support** — fully sourced. Samsung S25/S26/Z Fold7, OnePlus, OPPO, Xiaomi, vivo, Honor, Motorola, iQOO, POCO, realme.
- **Status of the six APIs** — five Beta, one Alpha. None GA.
- **Minimum Android version** — first sourced: API level 31+ for Speech Recognition Basic mode.
- **Runtime error model** — three concrete error codes, foreground-only constraint, recommended backoff strategy.
- **API-set discrepancy from Aug 2025** — clarified as highlight choice, not status reflection.

## Open questions still standing

- **Current Gradle artifact coordinates** for ML Kit GenAI APIs — hub doesn't say. Per-API guides probably do.
- **AICore distribution mechanism** — still unaddressed. Reconciliation callout on AICore page stays.
- **AI Edge SDK rename declaration** — still unsourced. Class-name-continuity reading (rename + code-level continuity) is best inference but no source declares it.
- **Per-OEM device specifics** — brand list is given, but specific device models are listed only sparsely (Galaxy S25/S26/Z Fold7 explicit; "Honor Magic 8 Pro," "OnePlus 15," "vivo X200 series" for nano-v3 only).
- **Per-OEM chip specifics** — Apr 2026 source named MediaTek and Qualcomm as accelerator vendors; this hub names OEMs but not specific chips. Samsung uses both Exynos and Snapdragon; Xiaomi uses MediaTek and Qualcomm; etc.
- **GA timeline** — five Beta APIs and one Alpha. No timeline for GA.
- **Speech Recognition Basic mode implementation** — works on "most Android devices with API 31+" without AICore. Is it CPU-based? Cloud-fallback? Different model? Not addressed.
- **AICore on non-Pixel devices** — feature APIs run on Samsung etc. Implies AICore (or an AICore-equivalent) ships on those devices. The wiki has been treating AICore as Google-platform-managed; non-Pixel availability raises the question of how OEMs deliver it.

## Pages updated

No new entity pages. The breadth of new info is concentrated on existing pages.

Major updates:
- [GenAI APIs](../entities/genai-apis.md) — canonical home for status labels, per-API device support, runtime constraints (foreground-only, error codes, exponential backoff), Speech Recognition Basic vs Advanced modes, `getBaseModelName()`.
- [Gemini Nano](../entities/gemini-nano.md) — Devices section reflects the OEM expansion with summary linking to GenAI APIs for canonical per-API breakdown; first sourced minimum Android version (API level 31+ for Speech Recognition Basic).
- [AICore](../entities/aicore.md) — confirms "system service" characterization; foreground-only constraint and per-app inference + battery quotas are runtime-real, with concrete error codes.

Other:
- [Overview](../overview.md) — Pixel-exclusive framing breaks; status labels added; foreground-only / quota error model surfaced; next-source priorities updated.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No per-API entity pages yet.** Per-API content here is still mostly status + device list. When the per-API ML Kit doc pages get ingested (e.g., `/ml-kit/genai/prompt/android`), each API gets a substantive page.
- **No OEM entity pages.** Each is named with no description.
- **No specific-device entity pages** (Samsung Galaxy S25, OnePlus 15, etc.). Each is one mention.
- **No Speech Recognition split into separate "Basic" and "Advanced" pages.** They're modes of one API, lives in the API sub-section.
