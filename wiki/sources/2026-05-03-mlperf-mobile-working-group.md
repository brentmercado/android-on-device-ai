---
title: MLCommons Mobile Working Group page
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [mlcommons, mlperf, mobile, working-group, governance, mediatek, samsung, non-google, third-party, may-2026]
---

# MLCommons Mobile Working Group page

## Citation

- **URL:** `https://mlcommons.org/working-groups/benchmarks/mobile/`
- **Governing org:** MLCommons / MLPerf
- **Fetched:** 2026-05-03 via WebFetch extraction (governance / public-page content; member-only docs gated behind Google Drive folder)
- **Companion source:** [MLPerf Inference Mobile benchmark page](./2026-05-03-mlperf-inference-mobile.md)
- **Raw snapshot:** [`raw/2026-05-03-mlperf-mobile-working-group.md`](../../raw/2026-05-03-mlperf-mobile-working-group.md)

## TL;DR

Governance / community view of the MLPerf Inference: Mobile benchmark suite. Sister source to the [MLPerf benchmark-page fetch](./2026-05-03-mlperf-inference-mobile.md).

**Three wiki-new findings:**

1. **Two non-Google chairs sourced:** Koan-Sin Tan (MediaTek) and Mostafa El-Khamy (Samsung). **First wiki sourcing of named individuals from MediaTek and Samsung.** Wiki had been Google-heavy on named-people inventory.
2. **MLPerf Mobile app launched on Google Play Store 2025-07-10.** Public-access benchmarking — any Android device can install the app and run industry-standard benchmarks.
3. **Submission cadence: ~6 months** between rounds. First sourced cadence; recent milestones April 2022, April 2023, May 2024 (v4.0 app), July 2025 (Play Store launch).

Plus: third GitHub repo (`mlcommons/mobile_app_open` — the app code), MLCommons Discord as community channel, working-group scope explicitly including notebooks (not just smartphones/tablets).

**What's gated:** member roster, roadmap docs, meeting notes — all in MLCommons-members-only Google Drive folder. Public page is governance-overview-only.

## Filed thin (governance-page yields limited content)

Per the established low-yield-deep-dive editorial precedent, this source page captures what's actually in the public fetch (chairs, cadence, repos, channels) without speculating about gated content (member roster, LLM roadmap).

## Key claims

### Working group identity

- **Name:** Mobile (MLPerf Mobile inference benchmark working group within MLCommons).
- **Mission (verbatim):** "Create a set of fair and representative inference benchmarks for mobile consumer devices such as smartphones, tablets, and notebooks."
- **Notebooks** explicitly in scope — wiki had implicitly framed MLPerf Mobile as smartphone-focused.

### Chairs

- **Koan-Sin Tan** — Senior Technical Manager, MediaTek Inc. Performance engineering background. PhD Information Management, National Chiao-Tung University.
- **Mostafa El-Khamy** — Senior Principal Engineer, Samsung Device Solutions Research America. Caltech PhD; Alexandria University.

**First wiki sourcing of any individual from MediaTek or Samsung by name.** Both vendors had been mentioned at brand level only across prior wiki sources (MediaTek Dimensity / NeuroPilot / NPU; Samsung Galaxy S25/S26 / Z Fold7 / Exynos NPU).

### Meeting cadence

- Weekly, Wednesdays 15:05–15:45 Pacific Time.
- Next listed meeting on the page: April 29, 2026.

### Communication channels

- Mailing list (subscription form on `mlcommons.org/community/subscribe/`).
- **MLCommons Discord** with `#mobile` channels (`discord.gg/dEnuCKj4SQ`). First sourced Discord usage as a community channel for any wiki-domain group.
- Three GitHub repositories:
  - `mlcommons/mobile_app_open` — mobile benchmark app for Android and iOS. **NEW to wiki.**
  - `mlcommons/mobile_models` — reference implementations. Already sourced from prior fetch.
  - `mlcommons/mobile_open` — rules and definitions. Already sourced.

### Submission cadence

- "Publish mobile benchmark results every ~6 months" (stated goal).
- **Sourced milestone timeline:**
  - April 2022: prior inference performance announcement.
  - April 2023: prior inference performance announcement.
  - 2024-05-20: MLPerf Mobile v4.0 app released.
  - 2025-07-10: **MLPerf Mobile app launched on Google Play Store.**
- Confirms a roughly yearly-or-faster cadence.

### MLPerf Mobile on Google Play Store (significant)

The 2025-07-10 Play Store launch means **any Android user can install the MLPerf Mobile app and run industry-standard benchmarks on their device.** Connects MLPerf Mobile directly to the wiki's Android-on-device-AI domain in a developer-and-end-user-accessible way (not just submitter-only). Distinct from Google AI Edge tooling like [Model Explorer](../entities/model-explorer.md) (developer tool) — MLPerf Mobile app is end-user / device-benchmarking tool.

The app's source is at `github.com/mlcommons/mobile_app_open` (open-source).

## Notable details

- **Non-Google governance.** Both chairs from non-Google vendors. Wiki had been implicitly Google-centric in framing; the industry-standard mobile inference benchmark being MediaTek+Samsung-led is a useful counterweight. Google may be a member but doesn't lead the group.
- **First non-Google individuals sourced.** Until this fetch, the wiki's named-people inventory was Google-only: Aaron Karp / Cormac Brick / Sachin Kotwani / Caren Chang / Taj Darra / Sa-ryong Kang / "Google AI Edge team" (Sep 2024 byline) / Mustafa at Shopify (named partner, not a wiki-tracked person). Now Koan-Sin Tan and Mostafa El-Khamy are the first non-Google named individuals in wiki-tracked governance roles.
- **MLPerf Mobile app has been publicly downloadable for ~10 months** (July 2025 → May 2026 fetch). Wiki should track this as a public-benchmarking resource.
- **Working-group scope explicitly includes notebooks.** Wiki's prior framing of MLPerf Mobile was implicitly smartphone-only. Notebooks (laptops, Chromebooks?) being in scope suggests cross-platform benchmark intent.
- **Member-only content** is significant: roadmap docs, meeting notes, slide decks all gated behind MLCommons membership in a private Google Drive folder. Public page is overview-only by design — explains why the wiki can't source LLM-benchmark-roadmap or member-roster details from public fetches alone.
- **Discord as the working-group community channel** is wiki-significant. Previously the wiki had no Discord references in any source.

## Contradictions / agreements with other sources

- **Strengthens** the [MLPerf benchmark-page source](./2026-05-03-mlperf-inference-mobile.md) on the working group's existence, governance, and repo inventory.
- **Adds new repo:** `mlcommons/mobile_app_open` (the app) wasn't visible in the benchmark-page fetch (which had only `mobile_open` and `mobile_models`).
- **No direct contradictions** with existing wiki claims. Adjacent governance-side content.
- **Adds non-Google individuals** — opens the wiki to multi-vendor people-tracking.

## Pages updated

- [LiteRT](../entities/litert.md) — minor: MLPerf Mobile app on Google Play Store since 2025-07-10 noted as a public benchmarking option.
- [Gemini Nano](../entities/gemini-nano.md) — minor: any Android user can install MLPerf Mobile app from Play Store and benchmark Pixel devices on industry-standard vision/BERT/Stable-Diffusion workloads (LLM benchmarks still absent in v5.0).

## Quotes (verbatim)

- **Mission statement:** "Create a set of fair and representative inference benchmarks for mobile consumer devices such as smartphones, tablets, and notebooks."
- **Submission cadence goal:** "Publish mobile benchmark results every ~6 months."
- **Working group focus (paraphrased):** mobile SoC vendors, ML framework providers, and model producers.
