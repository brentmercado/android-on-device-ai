---
title: mlcommons/mobile_open GitHub repo
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [mlcommons, mlperf, mobile, github, repo, benchmark, llm, stable-diffusion, tflite, litert, may-2026, third-party, non-google]
---

# mlcommons/mobile_open GitHub repo

## Citation

- **URL:** `https://github.com/mlcommons/mobile_open`
- **Repo description (verbatim):** "MLPerf Mobile benchmarks"
- **License:** Apache-2.0
- **Latest release at fetch:** v4.1 (2025-01-07) — "TFLite models for Stable Diffusion"
- **Fetched:** 2026-05-03 via WebFetch extraction (file tree + README; specific `.adoc` files and `llm/` directory contents NOT extracted at this depth)
- **Companion sources:** [MLPerf Inference Mobile benchmark page](./2026-05-03-mlperf-inference-mobile.md) and [MLCommons Mobile Working Group page](./2026-05-03-mlperf-mobile-working-group.md)
- **Raw snapshot:** [`raw/2026-05-03-github-mlcommons-mobile-open.md`](../../raw/2026-05-03-github-mlcommons-mobile-open.md)

## TL;DR

Third MLCommons source in the wiki (sister to the benchmark-page + working-group fetches). Repo holds MLPerf Mobile rules, reference models, and benchmark code — NOT the submissions database.

**One significant refinement to a prior wiki claim:**

- **`llm/` directory exists** in the repo top-level structure. The wiki's prior unhedged claim ("MLPerf Mobile v5.0 has no LLM benchmarks") was based on the public benchmark-overview page. The `llm/` directory's existence in the upstream repo implies **active LLM-benchmark development at the repo level**, even though no public v5.0 LLM workloads exist yet. Refined wiki framing: "no public-facing v5.0 LLM workloads; `llm/` directory in upstream repo suggests active development."

**One significant first sourcing:**

- **TFLite/LiteRT confirmed as MLPerf Mobile reference runtime** for at least the Stable Diffusion 1.5 workload — via v4.1 release "TFLite models for Stable Diffusion" (2025-01-07). Prior wiki sourcing had only inferred LiteRT participation in MLPerf Mobile.

Plus: README explicitly mentions "phones, laptops" — second confirmation of notebook/laptop scope (working group page was the first).

## Filed thin (file-tree + README only)

The actual `.adoc` rules content and `llm/` directory contents weren't extracted. Per the established low-yield-deep-dive editorial precedent, this source page captures repo-level data + structural observations without speculating about gated content (specific LLM workload names, rules text).

## Key claims

### Repo metadata

- **License:** Apache-2.0 (consistent with prior MLCommons fetches).
- **Primary language:** C++ (91.5%) — implies the reference models are C++ implementations.
- **Stars / forks:** 15 / 3 — small repo, narrow audience. Note: low star count for the upstream code of an industry-standard benchmark suggests the actual benchmark adoption is broader than the repo's GitHub visibility.
- **87 total commits** on main; **3 tagged releases** (v4.1 + 2 earlier).
- **Latest release: v4.1** dated 2025-01-07 with title "TFLite models for Stable Diffusion."

### Versioning observation

The MLPerf Mobile benchmark suite has version history v5.0 / v4.0 / v2.1 / v0.7 (per the [benchmark-page source](./2026-05-03-mlperf-inference-mobile.md)). This repo's release tags include v4.1 (Jan 2025), which suggests **the repo's release tags don't 1:1 map to the benchmark suite versions.** Likely: the repo tags follow incremental updates to reference models; the benchmark suite versions follow major rounds.

Wiki should NOT assume `mobile_open` v5.0 release tag exists or that the repo tag maps 1:1 to the benchmark version.

### Top-level directory structure

| Directory | Purpose |
|---|---|
| `.github/` | CI / workflows |
| `_other/` | misc |
| `_tools/` | tooling |
| `calibration/` | calibration data |
| **`language/bert/`** | BERT-class language workloads (Mobile-BERT in v5.0) |
| **`llm/`** | LLM workloads — first wiki sourcing of LLM directory in MLPerf Mobile repo |
| `rules/` | MLPerf Mobile rules (`.adoc` files per prior fetches) |
| `vision/` | vision workloads (MobileNet family, MOSAIC, DeepLabV3+, etc.) |

**Files:** `CONFIDENTIALITY.md`, `CONTRIBUTING.md`, `LICENSE.md`, `README.md`.

### `llm/` directory — significant for the wiki

The directory's mere existence is a refinement to wiki's prior unhedged claim. Three plausibilities for what's inside:

- (a) Active LLM workload proposals / specs being drafted for v6.0.
- (b) Reference implementations of LLM workloads not yet released as official benchmark workloads.
- (c) Placeholder / scaffolding for future LLM benchmarks.

Wiki cannot distinguish these without fetching the `llm/` directory contents. Refined claim:

> "MLPerf Mobile v5.0 has no public-facing LLM workloads; however, the upstream `mlcommons/mobile_open` repo has an `llm/` top-level directory implying active LLM-benchmark development at the repo level. Whether this represents v6.0 roadmap, preview workloads, or scaffolding is not sourced."

### `language/bert/` vs `llm/` separation

The repo distinguishes BERT-class language workloads (in `language/bert/`) from LLM workloads (in `llm/`). **Implies BERT and LLMs are separately-tracked workload classes** in MLPerf Mobile's taxonomy. Wiki had treated Mobile-BERT and LLMs in a similar bucket; this distinction is worth preserving.

### v4.1 release: TFLite models for Stable Diffusion

**First sourced confirmation that TFLite/LiteRT is a reference runtime for an MLPerf Mobile workload.** Prior wiki content had this as inferential ("LiteRT submissions presumably participate"). This v4.1 release explicitly bundles **TFLite models for Stable Diffusion 1.5** — confirming LiteRT/TFLite is THE reference runtime path for at least the Stable Diffusion workload.

Implications:
- LiteRT is the canonical reference runtime for at least Stable Diffusion 1.5 in MLPerf Mobile.
- Other workloads may use other reference runtimes (not yet sourced).
- Confirms LiteRT is benchmarked at industry-standard level, not just per Google's claims.

### README content (verbatim)

> "MLPerf Mobile Inference Benchmark is an open-source benchmark suite for measuring how fast mobile devices (e.g. phones, laptops) can run AI tasks."

Repo provides:
- Computer vision models
- Language understanding models (BERT)
- Guiding rules
- Reference to mobile app at separate `mlcommons/mobile_app_open` repo

**Notable:** "phones, laptops" — second sourcing of notebook/laptop scope (first was the [working group page mission statement](./2026-05-03-mlperf-mobile-working-group.md)). Wiki's pre-2026-05-03 framing of MLPerf Mobile as smartphone-only is now doubly refuted.

## Notable details

- **Repo is small (15 stars, 87 commits, 3 forks)** despite being upstream for an industry-standard benchmark. Suggests benchmark adoption / submitter activity is broader than the repo's GitHub footprint.
- **C++ as primary language (91.5%)** for reference implementations — implies MLPerf Mobile reference models are C++ implementations, distinct from the typical Python ML ecosystem.
- **`llm/` directory contents weren't extracted.** Future fetch of `https://github.com/mlcommons/mobile_open/tree/main/llm` would surface what's actually there.
- **`rules/` directory contents weren't extracted.** Future fetch of the `.adoc` rules files would surface methodology depth.
- **Three repos in MLCommons Mobile family:** `mobile_open` (this — rules + reference models), `mobile_models` (per prior fetches — reference implementations), `mobile_app_open` (per working group fetch — Android/iOS app source). Three-repo structure now fully sourced.
- **No vendor submission directories visible** in this repo's main tree — confirms submissions live elsewhere (separate database or repos). Vendor-specific results not accessible from this fetch.

## Contradictions / agreements with other sources

- **Refines [MLPerf Inference Mobile benchmark page](./2026-05-03-mlperf-inference-mobile.md)** — that page's framing of "no LLM benchmarks in v5.0" is technically still correct (there are no public LLM workloads in v5.0) but should be hedged with "but `llm/` directory exists in upstream repo, implying active development."
- **Strengthens [MLCommons Mobile Working Group page](./2026-05-03-mlperf-mobile-working-group.md)** — confirms the three-repo structure (`mobile_open` + `mobile_models` + `mobile_app_open`) sourced from the working group page.
- **Confirms LiteRT/TFLite as MLPerf Mobile reference runtime** — wiki had inferred this from working-group governance + Play Store availability; v4.1 release title makes it explicit.
- **No direct contradictions** with existing wiki claims.

## Pages updated

- [LiteRT](../entities/litert.md) — minor: TFLite-as-MLPerf-Mobile-reference-runtime sourced explicitly via the v4.1 release. First sourced confirmation that LiteRT participates in MLPerf Mobile (not just inferred).
- [Gemini Nano](../entities/gemini-nano.md) — minor: refine the "no LLM benchmarks in MLPerf Mobile v5.0" claim with the `llm/` directory caveat (active development at repo level even if no public v5.0 workloads exist).

## Quotes (verbatim)

- **Repo description:** "MLPerf Mobile benchmarks"
- **README first sentence:** "MLPerf Mobile Inference Benchmark is an open-source benchmark suite for measuring how fast mobile devices (e.g. phones, laptops) can run AI tasks."
- **Latest release title:** "v4.1: TFLite models for Stable Diffusion"
