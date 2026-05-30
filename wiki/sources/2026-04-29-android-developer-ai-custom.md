---
title: "Use LiteRT on Android (developer.android.com)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://developer.android.com/ai/custom
fetched: 2026-05-02
publisher: Google (developer.android.com)
publication_date: 2026-04-29 (page-reported "last updated")
raw: ../../raw/2026-04-29-android-developer-ai-custom.md
tags: [google, android, litert, google-play-services, distribution, partial-yield]
---

# Use LiteRT on Android (developer.android.com)

Thin Android-developer-facing landing page for LiteRT. **The gem is one architectural fact**: LiteRT runtime + delegates ship via **Google Play services** on Android. First sourced confirmation of the LiteRT runtime distribution mechanism — closes a long-standing open question. Names the **Acceleration Service API** as a feature for automated accelerator selection. **Partial-yield** otherwise — no code, no Gradle, no decision framework, no NNAPI mention (across 15 sources now).

## Citation

- **URL:** https://developer.android.com/ai/custom
- **Page-reported "last updated":** 2026-04-29 UTC
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2026-04-29-android-developer-ai-custom.md](../../raw/2026-04-29-android-developer-ai-custom.md)

## TL;DR

Android-dev-side landing page for LiteRT, structured around three pillars: **LiteRT runtime via Google Play services**, **LiteRT Delegates via Google Play services**, and **Google Play services as the distribution mechanism**. Resolves the wiki's open question about LiteRT runtime distribution on Android: it's Play-services-distributed (not statically linked into apps), explicitly to "minimize impact to your app's binary size." Names the **Acceleration Service API** for automated accelerator selection. Defers all technical content (code, Gradle, deeper docs) to `ai.google.dev/edge/lite/...` paths — note the URL asymmetry with the wiki's existing LiteRT sources at `ai.google.dev/edge/litert/...`.

## Key claims

1. **LiteRT runtime ships via Google Play services on Android.** "Use LiteRT with Google Play services, Android's official ML inference runtime."
2. **LiteRT Delegates also ship via Google Play services.** "Use LiteRT Delegates distributed using Google Play services to run accelerated ML on specialized hardware such as GPUs or NPUs."
3. **Motivation for the Play services pattern:** "ensures use of the latest stable versions while minimizing impact to your app's binary size."
4. **Acceleration Service API** lets developers "safely pick the optimal hardware acceleration configuration at runtime without having to worry about the underlying device hardware and drivers."
5. **No code samples, no Gradle, no decision framework, no NNAPI mention, no migration guidance** on this landing page itself.
6. **URL asymmetry:** outbound links go to `ai.google.dev/edge/lite/...` (older path); the wiki's existing LiteRT sources are at `ai.google.dev/edge/litert/...` (post-rename path). Both exist on the same domain.

## Notable details

- Page last-updated **2026-04-29** (recent — same week as the GenAI hub and Summarization page Apr 30 dates).
- Same `github.com/google-ai-edge/litert-samples` repo referenced as sample-app source.
- Acceleration Service docs at `ai.google.dev/edge/lite/android/acceleration_service` — not yet ingested.

## Contradictions / agreements with other sources

vs. [LiteRT overview (Apr 2026)](./2026-04-21-litert-overview.md):

- **Agreement on the three-pillar concept.** Overview says "automated accelerator selection vs explicit delegate creation"; this page names the **Acceleration Service API** as the implementation.
- **Adds the Play services distribution mechanism** — overview deferred runtime distribution to per-platform sub-pages.

vs. [LiteRT for Android (Dec 2025)](./2025-12-24-litert-android.md):

- **Complementary content.** That page gave the Gradle artifact (`com.google.ai.edge.litert:litert:2.1.0`); this page explains why the artifact can be small (it's a Play-services facade).
- **Doc-cadence note:** that page is Dec 2025, this is Apr 2026. Consistent docs in different surfaces, slightly different dates.

vs. wiki's prior LiteRT entity:

- **Runtime distribution mechanism** is now sourced. The Gradle artifact is presumably a thin client that calls into Play services for the actual runtime/delegate code.
- **Explicit "binary size" framing** clarifies why apps would prefer the Play-services-distributed runtime over a static-linked alternative.

vs. [AICore](../entities/aicore.md) distribution-mechanism reconciliation:

- **Notable parallel.** LiteRT's Play-services distribution pattern (lightweight Gradle facade + runtime in Play services + auto-updates) is structurally similar to what hypothesis (B) "Mainline-style" predicts for AICore. The wiki's distribution-mechanism contradiction for AICore stands, but this source adds **architectural plausibility evidence** for the (B) reading: Google has a working pattern for distributing platform-style runtime components via Play services on Android, with explicit binary-size motivation. AICore could plausibly use a similar pattern. Doesn't resolve the AICore question, but the parallel is worth recording.

## Resolved / partially resolved open questions

- **LiteRT runtime distribution mechanism on Android** — resolved: Google Play services. Both the runtime and delegates distribute through Play services rather than being statically linked into the app.
- **Acceleration Service API** — first named.
- **`com.google.ai.edge.litert:litert` Gradle artifact role** — likely a thin facade calling into Play services (consistent with binary-size motivation).

## New / refined open questions

- **`ai.google.dev/edge/lite/...` vs `ai.google.dev/edge/litert/...`** — both URL patterns coexist. Are the `lite` paths older mirrors of the post-rename `litert` paths, or separate content? Worth checking if a side-by-side ingest reveals divergence.
- **What does the LiteRT runtime look like in Play services?** Specific Play services module name? Version coupling with the Gradle artifact? Not yet sourced.
- **Acceleration Service API surface** — class names, method signatures? Not on this page.
- **Fallback behavior** — what happens if the user's Play services version is older than what the LiteRT app needs? Or has Play services disabled?

## Pages updated

No new entity pages.

Major update:
- [LiteRT](../entities/litert.md) — new Distribution on Android section: runtime + delegates via Google Play services (not statically linked); binary-size motivation; thin Gradle facade interpretation. Acceleration Service API named. URL asymmetry note.

Minor updates:
- [Play for On-Device AI](../entities/play-for-on-device-ai.md) — clarification that **two distinct "Play distribution" mechanisms** exist in the wiki: Play services (for LiteRT runtime + delegates) and Play for On-Device AI (early-access program for app-specific model assets via App Bundles). Different scopes, easy to confuse.
- [AICore](../entities/aicore.md) — note LiteRT's Play services pattern as architectural-plausibility evidence for hypothesis (B) Mainline-style for AICore. Doesn't resolve the AICore distribution contradiction; adds context.

Other:
- [Overview](../overview.md) — Two parallel runtime paths section: LiteRT distribution mechanism is now sourced, contrasted with AICore (still open).
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: no new entity for Google Play services (existing Android platform component, in scope only as the LiteRT distribution channel). No new entity for Acceleration Service API (named feature with no API surface yet).
