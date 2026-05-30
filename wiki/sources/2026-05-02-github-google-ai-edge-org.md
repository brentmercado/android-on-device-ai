---
title: google-ai-edge GitHub organization page
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-ai-edge, github, repo-inventory, meta]
---

# google-ai-edge GitHub organization page

## Citation

- **URL:** `https://github.com/google-ai-edge`
- **Fetched:** 2026-05-02 via WebFetch extraction (not full HTML)
- **Page type:** GitHub org overview page (continuously updated; metadata fluid)
- **Raw snapshot:** [`raw/2026-05-02-github-google-ai-edge-org.md`](../../raw/2026-05-02-github-google-ai-edge-org.md)

## TL;DR

Org-level inventory of the [Google AI Edge](../entities/google-ai-edge.md) GitHub presence: **12 public repos total, 10 visible in the listing** (2 are hidden / not shown in the extraction). Confirms the canonical homes of the org's main artifacts ([LiteRT](../entities/litert.md), [LiteRT-LM](../entities/litert-lm.md), [AI Edge Gallery](../entities/ai-edge-gallery.md), MediaPipe). Adds three new repo names to the wiki: **`ai-edge-quantizer`** (the wiki's first sourced quantization tool), **`litert-samples`** (Kotlin LiteRT samples), and **`mediapipe-samples-web`** (browser-targeted MediaPipe samples). Concrete star counts at fetch: `mediapipe` 35k⭐ (largest), `gallery` 22.5k⭐, `LiteRT-LM` 4.7k⭐ (notably 2× the LiteRT main repo's 2.3k⭐). All 10 visible repos active April-May 2026 — no archived/deprecated repos visible.

Refines the wiki's `ai-edge-torch` vs `litert-torch` reading: only `litert-torch` (1k⭐, "Support PyTorch model conversion with LiteRT") appears in the visible 10. `ai-edge-torch` is not visible — could be one of the 2 hidden repos, hosted under another org, or renamed. The wiki's prior characterization of `litert-torch` as "early development" (from the Mar 2026 MediaPipe LLM Inference source) is partially inconsistent with this fetch's signal of actively-maintained mid-popularity (1k⭐, May 2026 last update). Flagged as a refined open question rather than overwriting.

## Key claims

### Org-level

- Org page exists at `github.com/google-ai-edge` and rendered with substantive content.
- **12 total public repos**, 10 visible in the extraction listing ("Showing 10 of 12 repositories").
- One member visible (`sourcelite`); no full member list extracted.
- No location, website, or org-bio displayed in the extraction.

### Pinned / Popular repositories (6)

| # | Repo | Lang | Stars | Forks |
|---|---|---|---|---|
| 1 | `mediapipe` | C++ | 35,038 | 5,938 |
| 2 | `gallery` | Kotlin | 22,477 | 2,219 |
| 3 | `LiteRT-LM` | C++ | 4,661 | 454 |
| 4 | `mediapipe-samples` | Jupyter | 2,681 | 745 |
| 5 | `LiteRT` | C++ | 2,317 | 294 |
| 6 | `model-explorer` | JS | 1,458 | 150 |

### Full visible repository listing (10 of 12)

Same 6 above plus:

- `mediapipe-samples-web` — TypeScript, 17⭐, "Collection of examples for the MediaPipe Task APIs that can run fully inside your browser." Last updated 2026-05-02.
- `ai-edge-quantizer` — Python, 129⭐, "AI Edge Quantizer: flexible post training quantization for LiteRT models." Last updated 2026-05-01.
- `litert-torch` — Jupyter Notebook, 1,016⭐, "Support PyTorch model conversion with LiteRT." Last updated 2026-05-01.
- `litert-samples` — Kotlin, 294⭐, no description. Last updated 2026-04-30.

### Repo descriptions (verbatim where available)

- **`LiteRT`:** "On-device framework for high-performance ML & GenAI deployment on edge platforms, via efficient conversion, runtime, and optimization."
- **`LiteRT-LM`:** no description.
- **`mediapipe`:** "Cross-platform, customizable ML solutions for live and streaming media."
- **`mediapipe-samples-web`:** "Collection of examples for the MediaPipe Task APIs that can run fully inside your browser."
- **`gallery`:** "A gallery that showcases on-device ML/GenAI use cases and allows people to try and use models locally."
- **`ai-edge-quantizer`:** "AI Edge Quantizer: flexible post training quantization for LiteRT models."
- **`model-explorer`:** "A modern model graph visualizer and debugger."
- **`litert-torch`:** "Support PyTorch model conversion with LiteRT."
- **`litert-samples`:** no description.
- **`mediapipe-samples`:** no description.

## Notable details

- **2 repos hidden / not in the visible 10.** Could be archived, low-popularity, or pagination-related. Notable in the absence: `ai-edge-torch` (which the wiki's prior sources have referenced as a real repo URL) is NOT among the visible 10.
- **Three-tier informal repo structure** observed:
  - **Core runtime / infra:** `LiteRT`, `LiteRT-LM`, `ai-edge-quantizer`.
  - **Tooling / visualization:** `model-explorer`, `litert-torch`, `litert-samples`.
  - **Apps / samples / demos:** `gallery`, `mediapipe`, `mediapipe-samples`, `mediapipe-samples-web`.
- **`mediapipe` is hosted under `google-ai-edge` org** (35k⭐). Strengthens the wiki's existing framing of MediaPipe as part of the AI Edge brand. Not declarative — page doesn't state whether this is the canonical/primary home or a fork — but the 35k-star count is consistent with this being THE primary MediaPipe repo.
- **`LiteRT-LM` has 2× the stars of `LiteRT` main repo** (4.7k vs 2.3k). Noteworthy — the LLM specialization is more popular than the classical-ML runtime. Possible interpretation: open-weight LLM users (Gemma 3, Qwen, Phi) are a larger community than classical-ML LiteRT users. Speculative.
- **All 10 visible repos active April-May 2026** — `mediapipe-samples` was the oldest update (2026-04-09); everything else was within the prior week of fetch.
- **No vendor delegate repos visible** (no Qualcomm AI Engine Delegate, no MediaTek Neuron Delegate as separate repos under this org). Vendor NPU integration presumably lives inside `LiteRT` itself rather than as separate repos.
- **No archived/deprecated repos visible** in the 10.
- **`ai-edge-torch` absent from the visible 10.** Wiki's prior source (Mar 2026 MediaPipe LLM Inference page) named `ai-edge-torch` as the stable PyTorch conversion path and `litert-torch` as early-development. This fetch's signals on `litert-torch` (1,016⭐, "Support PyTorch model conversion with LiteRT" — bland production-style description, May 2026 active) are inconsistent with "early development." Three plausibilities for the wiki to hold:
  - (a) `ai-edge-torch` is one of the 2 hidden repos; both still exist as separate paths.
  - (b) `ai-edge-torch` was renamed or merged into `litert-torch`; the Mar 2026 source's distinction is now stale.
  - (c) `ai-edge-torch` lives under a different GitHub org (e.g., `google/`).
  - The wiki should not overwrite the prior distinction silently — flag as a refined open question.

## Contradictions / agreements with other sources

- **Agrees with the [LiteRT main repo](./2026-05-02-github-litert-repo.md) ingest** on the canonical repo URL (`github.com/google-ai-edge/LiteRT`) and the 2.3k-star metric (`2,317⭐` vs the prior fetch's `2.3k`).
- **Agrees with the [Jan 2026 LiteRT Universal Framework post](./2026-01-28-litert-universal-framework-blog.md)** on the existence of LiteRT-LM as a separate repo at `github.com/google-ai-edge/LiteRT-LM`.
- **Refines the [Mar 2026 MediaPipe LLM Inference source](./2026-03-31-mediapipe-llm-inference.md)** on the `ai-edge-torch` vs `litert-torch` distinction: this fetch's signals on `litert-torch` (production-style description, 1k⭐, actively maintained) are partially inconsistent with the prior source's "early development" framing. Could indicate evolution between Mar 2026 and May 2026, or a different reading of the original source.
- **Strengthens the [Apr 2026 Gemma 4 source](./2026-04-02-gemma-4-aicore-dev-preview.md)'s** AI Edge Gallery framing — confirms `github.com/google-ai-edge/gallery` as the canonical repo (22.5k⭐).
- **Adds `ai-edge-quantizer`** as a new sourced artifact — quantization tooling has been in CLAUDE.md scope but unsourced before this fetch. The repo description ("flexible post training quantization for LiteRT models") gives one wiki-current data point.

## Pages updated

- [Google AI Edge](../entities/google-ai-edge.md) — major: added Repository inventory section (12 public repos, 10 visible, three-tier breakdown).
- [LiteRT](../entities/litert.md) — minor: refreshed Tooling section with org-page-sourced star counts and dates for `ai-edge-quantizer`, `litert-samples`, `litert-torch`. Added refined-open-question on `ai-edge-torch` absence.
- [LiteRT-LM](../entities/litert-lm.md) — minor: 4,661⭐ star count noted; LiteRT-LM is more popular than LiteRT main repo.
- [MediaPipe Framework](../entities/mediapipe-framework.md) — minor: canonical GitHub repo URL (`google-ai-edge/mediapipe`, 35k⭐).
- [AI Edge Gallery](../entities/ai-edge-gallery.md) — minor: 22.5k⭐ Play Store + GitHub.

## Quotes

(Org-page extraction did not surface verbatim quotable text beyond the per-repo descriptions enumerated above. Most extraction value is in repo names + star counts + last-update windows.)
