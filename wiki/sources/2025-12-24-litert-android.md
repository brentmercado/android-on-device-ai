---
title: "LiteRT for Android (ai.google.dev / Google AI Edge)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://ai.google.dev/edge/litert/android
fetched: 2026-05-02
publisher: Google (ai.google.dev / Google AI Edge)
publication_date: 2025-12-24 (page-reported "last updated")
raw: ../../raw/2025-12-24-litert-android.md
tags: [google, litert, android, gradle, version-history, partial-yield]
---

# LiteRT for Android (ai.google.dev / Google AI Edge)

The Android-specific LiteRT integration page. Fills the **Gradle artifact** gap from the [LiteRT overview](./2026-04-21-litert-overview.md) and gives the wiki its first sourced LiteRT version history (v1.4.1, v2.0.3, v2.1.0). Confirms the `Interpreter` API is **CPU-only in v2.1.0** — significant new constraint. **Partial-yield** on per-delegate setup; defers GPU/NPU specifics to per-delegate sub-pages.

## Citation

- **URL:** https://ai.google.dev/edge/litert/android
- **Page-reported "last updated":** 2025-12-24 UTC (older than the cross-platform LiteRT overview at 2026-04-21)
- **Fetched:** 2026-05-02
- **Snapshot:** [raw/2025-12-24-litert-android.md](../../raw/2025-12-24-litert-android.md)

## TL;DR

LiteRT for Android ships as **`com.google.ai.edge.litert:litert:2.1.0`** (latest, released 2025-12-19), with min SDK 23. A parallel **v1.x line** (latest v1.4.1) supports back to Android 5 (API 21). NDK r26a required. The legacy `Interpreter` API is **CPU-only in v2.1.0**; hardware acceleration requires `CompiledModel`. Same `CompiledModel` Kotlin/C++ examples as the cross-platform overview. **No AndroidManifest entries required.** Per-delegate setup (GPU/NPU/vendor) is deferred to per-delegate sub-pages. **No NNAPI mention.**

## Key claims

1. **Gradle artifact:** `com.google.ai.edge.litert:litert:2.1.0` (latest, released 2025-12-19).
2. **Version history:**
   - v2.1.0: min SDK 23 (Android 6 Marshmallow). Latest 2.x.
   - v2.0.3: min SDK 26 (Android 8 Oreo). Legacy 2.x.
   - v1.4.1: min SDK 21 (Android 5 Lollipop). Latest 1.x.
3. **Two parallel branches** — v2.x for new development; v1.x for broader OS coverage.
4. **NDK requirement: r26a** for all versions.
5. **`Interpreter` API in v2.1.0 is CPU-only.** Hardware acceleration (GPU/NPU) requires migrating to `CompiledModel`.
6. **No AndroidManifest entries required** per this page.
7. **Per-delegate setup deferred** to:
   - `/edge/litert/next/gpu` (GPU)
   - `/edge/litert/next/npu` (NPU overview)
   - `/edge/litert/android/npu/qualcomm` (Android Qualcomm NPU)
8. **NNAPI: not mentioned** (continues the cross-source pattern).
9. **Same Kotlin / C++ `CompiledModel` examples** as the [LiteRT overview](./2026-04-21-litert-overview.md) — no Android-specific code variations on this page.

## Notable details

- **Page last-updated 2025-12-24**, ~4 months older than the cross-platform LiteRT overview (2026-04-21). Doc-update cadence asymmetry: the Android sub-page may be slightly stale relative to the overview.
- **Sample repos** unchanged: `google-ai-edge/litert-samples` and `google-ai-edge/LiteRT`.
- **MediaTek-specific Android sub-page** is not visible in the navigation here; the cross-platform LiteRT overview had `/edge/litert/next/mediatek`. Whether MediaTek has an Android-specific sub-page analogous to Qualcomm's `/edge/litert/android/npu/qualcomm` is unclear.

## Contradictions / agreements with other sources

vs. [LiteRT overview](./2026-04-21-litert-overview.md):

- **Agreement on `CompiledModel` vs `Interpreter` split.** This page sharpens the `Interpreter` constraint: v2.1.0 is CPU-only.
- **Agreement on hardware acceleration** scope (GPU/NPU/CPU) — though delegate specifics are deferred here.
- **Agreement on NPU vendor docs structure** — Qualcomm sub-page exists; MediaTek path may differ.
- **First sourcing of Gradle artifact** — overview deferred to per-platform sub-pages; this is that sub-page.

vs. wiki's prior LiteRT entity:

- **Adds Gradle artifact** (`com.google.ai.edge.litert:litert:2.1.0`) — the wiki's predicted namespace is confirmed.
- **Adds version history** — first sourced version numbers for LiteRT.
- **Refines `Interpreter` API characterization** — the legacy API is now CPU-only in v2.1.0.

## Resolved / partially resolved open questions

- **`com.google.ai.edge.litert:*` Gradle namespace** — fully resolved: `com.google.ai.edge.litert:litert:2.1.0`.
- **LiteRT version numbers** — first sourced (v1.4.1, v2.0.3, v2.1.0).
- **Min Android SDK for LiteRT** — sourced per version: 21 (v1.4.1), 23 (v2.1.0), 26 (v2.0.3).
- **`Interpreter` API hardware acceleration status** — CPU-only in v2.1.0. Hardware acceleration moved to `CompiledModel`.

## New / refined open questions

- **Per-delegate Android setup code** — defers to `/edge/litert/next/gpu`, `/edge/litert/next/npu`, `/edge/litert/android/npu/qualcomm`. Not yet ingested.
- **MediaTek Android-specific delegate sub-page** — not visible here; only Qualcomm has a confirmed Android-specific NPU sub-page link.
- **Native library `.so` ABIs and sizes** — defers to "Android build docs."
- **Reason for v1.x maintenance** — why keep a parallel branch for older Android? Specific use case (older devices, embedded Android, etc.)?
- **Subsequent v2.x versions beyond 2.1.0** — any v2.2.x in development?

## Pages updated

No new entity pages.

Major update:
- [LiteRT](../entities/litert.md) — added Gradle artifact (`com.google.ai.edge.litert:litert:2.1.0`), version history table (v1.4.1 / v2.0.3 / v2.1.0 with min SDK), `Interpreter` CPU-only constraint in 2.x, NDK r26a requirement.

Other:
- [Overview](../overview.md) — minor: LiteRT now has concrete Gradle and version data; doc-cadence asymmetry note.
- [Index](../index.md) — added this source; LiteRT entity source count incremented.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule: no new pages for the per-delegate sub-pages (referenced but not ingested), no new pages for v1.x or v2.x branches (those are versions of the same product).
