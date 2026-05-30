---
title: "ML Kit GenAI — AICore Developer Preview"
type: source
created: 2026-05-01
updated: 2026-05-01
url: https://developers.google.com/ml-kit/genai/aicore-dev-preview
fetched: 2026-05-01
publisher: Google (developers.google.com / ML Kit)
publication_date: 2026-04-30 (page-reported "last updated")
raw: ../../raw/2026-05-01-aicore-dev-preview.md
tags: [google, android, aicore, gemini-nano, prompt-api, ml-kit, developer-preview, contradiction]
---

# ML Kit GenAI — AICore Developer Preview

Signup-and-enrollment tutorial for Google's pre-release Gemini Nano models on Android. The page describes how a developer opts into a preview channel via Play Store, downloads a "preview" Gemini Nano variant inside the AICore app, and tests it through the Prompt API. **Materially changes the wiki's understanding of AICore's distribution model** — see the contradiction note below.

## Citation

- **URL:** https://developers.google.com/ml-kit/genai/aicore-dev-preview
- **Fetched:** 2026-05-01
- **Page-reported "last updated":** 2026-04-30 (one day before fetch — freshest source so far).
- **Snapshot:** [raw/2026-05-01-aicore-dev-preview.md](../../raw/2026-05-01-aicore-dev-preview.md)

## TL;DR

Developers can opt into a preview Gemini Nano build by joining the `aicore-experimental` Google Group, then enrolling in the Play Store beta testing program for **`com.google.android.aicore`** (app name "Android AICore (Beta)"). The AICore app has a user-facing Settings surface and an in-app model picker that distinguishes a "preview" Nano from a "stable" Nano — first confirmation that **multiple Nano builds exist concurrently**. **First-inference latency is ~1 minute**; production has runtime quota limits ("BUSY" error) with a Pixel-only developer bypass. The page is signup chrome — no code, no Gradle, no API surface — but it surfaces a significant fact: **AICore appears to ship as a Play Store app, not exclusively via Android OTA**, which apparently conflicts with the prior wiki claim (sourced from `developer.android.com/ai/gemini-nano`) that AICore is modifiable "only via a full Android OTA" under Restricted Package Binding.

## Key claims

1. **AICore is distributed as a Play Store app**: `com.google.android.aicore`, listing name "Android AICore (Beta)" — opt-in via Play Store testing program at `play.google.com/apps/testing/com.google.android.aicore`.
2. **AICore has a user-facing app surface** with Settings and an in-app model picker. Not strictly headless.
3. **Multiple Nano builds exist concurrently**: the model picker offers a "preview version of Gemini Nano" alongside the "stable model."
4. **Developer enrollment requires the `aicore-experimental` Google Group** (`groups.google.com/g/aicore-experimental`) for the testing account.
5. **Per-API device support is enumerated** at `/ml-kit/genai#prompt-device` (not on this page).
6. **First-inference latency: ~1 minute** (model initialization). Subsequent inferences faster; the response carries a "total inference time in milliseconds" field.
7. **Models are "relatively large" and require Wi-Fi for download.** Confirms the size-pressure motivation behind [Play for On-Device AI](../entities/play-for-on-device-ai.md).
8. **Production quota limits are runtime-real**: rapid concurrent requests get a "BUSY" error. **Pixel-only developer bypass** via "Bypass quota limits" toggle in AICore Settings.
9. **Privacy reaffirmation**: "AICore does not store any data after a request is processed... each prompt will be treated independently from previous interactions." Consistent with prior source.
10. **Preview only covers the Prompt API** at this stage. Other GenAI APIs (Summarization, Proofreading, Rewriting, Image Description, Speech Recognition) are not enrolled in this preview channel as described here.
11. **No code-level details** at all — defers to `/ml-kit/genai/prompt/android/select-model` for code mechanics.

## Contradictions / agreements with other sources

### The big contradiction (unresolved)

vs. [Android developer — Gemini Nano deep-dive page](./2026-05-01-android-developer-gemini-nano.md):

- **Prior page asserted:** AICore implements Restricted Package Binding under Private Compute Core, meaning "modifications can only be delivered via a full Android OTA."
- **This page asserts:** AICore is a Play Store app (`com.google.android.aicore`); developers enroll in a Play Store testing program to receive Beta builds.

These are facially incompatible. Three plausible reconciliations, none yet sourced:

- **(A) Channel split.** Production stable AICore ships in the Android system image and updates via OTA; the Beta channel is a Play override that supplements/replaces it for opt-in users only. The Restricted Package Binding guarantee continues to apply to production users.
- **(B) Mainline module.** AICore is delivered via Play Store but treated as system (the Mainline pattern, like Play Services modules). "OTA-only" was loose phrasing for "Mainline-channel only," and Mainline does in fact go through Play.
- **(C) Doc imprecision.** The earlier "OTA only" claim was overstated, or describes a security-isolation property at runtime that the wiki conflated with the distribution mechanism.

**Wiki's stance:** record both claims with their source citations; flag the open question prominently on the [AICore](../entities/aicore.md) page; do not silently overwrite either claim. The reconciliation is the next-source priority.

### Smaller agreements / extensions

- **Privacy claim** ("AICore does not store any data after a request is processed") agrees with the prior source verbatim.
- **Multimodality / six-API catalog** — not contradicted; just out of scope here (this preview is Prompt-API-only).
- **Cross-app integration** ("all apps on the device that use AICore") aligns with the prior framing of AICore as a shared substrate.
- **Model size pressure** — confirms the architectural motivation behind [Play for On-Device AI](../entities/play-for-on-device-ai.md): models are "relatively large" and need careful distribution.

## Resolved open questions

- **Nano versioning:** confirmed multiple builds exist concurrently (preview, stable). Specific version numbers still unknown.
- **First-inference latency:** ~1 minute (concrete number).
- **Quota model:** runtime-enforced (BUSY error), Pixel-only developer bypass.
- **AICore app surface:** has user-facing Settings and a model picker.

## New open questions seeded

- **Distribution mechanism reconciliation** (the big one above).
- **Specific Nano version numbers** — still unknown despite confirming versioning exists.
- **Per-API device list** — referenced at `/ml-kit/genai#prompt-device`; high-priority next-source.
- **Model selection in code** — `/ml-kit/genai/prompt/android/select-model` is the obvious follow-on source; would finally give code mechanics.
- **Other GenAI APIs preview status** — only Prompt API covered here. Are the others on a different schedule? Different preview channel?
- **Quota numbers** — what are the actual rate limits in production?
- **AICore app distribution outside the testing program** — when not enrolled in the preview, where does the production AICore live? In the system image? On Play Store as the non-Beta version of the same package? Mainline?

## Pages updated

New entity pages:
- [AICore Developer Preview](../entities/aicore-developer-preview.md) — the preview program (Google Group, Play Store testing channel, Beta app, enrollment flow).

Major updates to existing entity pages:
- [AICore](../entities/aicore.md) — **prominent reconciliation callout at top of page** for the Play-Store-vs-OTA contradiction; added Play Store app facts, model picker UI, app-surface detail.
- [Gemini Nano](../entities/gemini-nano.md) — added concurrent preview/stable versions, ~1 min first inference, Wi-Fi requirement for model download.
- [GenAI APIs](../entities/genai-apis.md) — added to Prompt API sub-section: developer-preview channel exists; runtime quota limits are real; model-selection page reference.

Other:
- [Overview](../overview.md) — added contradiction flag to the privacy-architecture section.
- [Index](../index.md) — added the new page and this source.
- [Log](../log.md) — appended ingest entry with explicit contradiction notice.

Per the no-stubs rule: no separate Prompt API entity page (this source motivates the preview-program page, not a Prompt API page; that page will be born when `/ml-kit/genai/prompt/android/select-model` is ingested). No separate page for the "Android AICore (Beta)" app — it's a channel of the same AICore entity, not a distinct thing.
