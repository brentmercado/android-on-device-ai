---
title: MLCommons Releases New MLPerf Inference v5.1 Benchmark Results (Sept 2025)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [mlcommons, mlperf, inference, datacenter, edge, llm, llama, whisper, deepseek-r1, scope-adjacent, sept-2025, third-party, non-google]
---

# MLCommons Releases New MLPerf Inference v5.1 Benchmark Results (Sept 2025)

## Citation

- **URL:** `https://mlcommons.org/2025/09/mlperf-inference-v5-1-results/`
- **Title (verbatim):** "MLCommons Releases New MLPerf Inference v5.1 Benchmark Results"
- **Publication date:** 2025-09-09
- **Author:** ML Commons (organizational; press release format)
- **Fetched:** 2026-05-03 via WebFetch extraction
- **Companion sources:** [MLPerf Inference v6.0 results (Apr 2026)](./2026-04-01-mlperf-inference-v6-results.md), [MLPerf Inference Mobile benchmark page](./2026-05-03-mlperf-inference-mobile.md), [MLCommons Mobile Working Group page](./2026-05-03-mlperf-mobile-working-group.md), [`mlcommons/mobile_open` GitHub repo](./2026-05-03-github-mlcommons-mobile-open.md)
- **Raw snapshot:** [`raw/2025-09-09-mlperf-inference-v5-1-results.md`](../../raw/2025-09-09-mlperf-inference-v5-1-results.md)

## TL;DR

**Scope-adjacent source** — MLPerf Inference v5.1 (Sept 2025), datacenter + edge only. Mobile sub-track not in v5.1. Same pattern as v6.0 (Apr 2026). Filed because of three first sourcings:

1. **Llama family first sourcing** — Llama 2 70B and Llama 3.1 8B in v5.1 datacenter. CLAUDE.md scope item ("small Llama variants") was zero-sourced before this. Llama 3.1 8B has 128K token context and is the new "small LLM" reference (replaces GPT-J).
2. **Whisper Large V3 first sourcing** — speech-to-text reference model. Relates to ML Kit Speech Recognition API context (Whisper is the open-source benchmark counterpart).
3. **GPT-J first sourcing** — historical predecessor, now displaced by Llama 3.1 8B.

Plus: 6-month cadence triangulated (v5.0 → v5.1 → v6.0 all 6 months apart); first sourced concrete year-over-year datacenter LLM gain (50% improvement on Llama 2 70B in v5.1 vs v5.0); 27 v5.1 submitters with 6 new; mobile-vendor absences (Qualcomm/MediaTek/Samsung/Apple/Arm) consistent across both broad rounds.

## Filed thin (scope-adjacent)

This source is the broader MLPerf Inference suite (datacenter + edge), not directly Android on-device AI. Filed because of CLAUDE.md-scope first sourcings (Llama family) and meaningful inventory expansion (Whisper, GPT-J, year-over-year datacenter gain). Datacenter scale numbers and accelerator details kept brief.

## Key claims

### Scope: datacenter + edge only (NO Mobile sub-track)

The page explicitly directs to only Datacenter and Edge results. **Same pattern as v6.0** — both broad rounds (v5.1, v6.0) skipped the Mobile sub-track. Strengthens the wiki's MLPerf Inference broad / MLPerf Mobile sub-track distinction across two consecutive rounds.

### LLM workloads in v5.1

| Workload | Status | Notes |
|---|---|---|
| **Llama 2 70B** | Continued (most popular) | 24 submitters in v5.1; "as much as 50% improvement vs v5.0 best system" |
| **Llama 3.1 8B** | NEW in v5.1 | Small LLM for text summarization; **128K token context**; replaces GPT-J |
| **DeepSeek-R1** | NEW in v5.1 | First "reasoning model" in MLPerf suite; math, QA, code generation; carried into v6.0 |
| **Whisper Large V3** | NEW in v5.1 | Speech-to-text (transformer encoder-decoder); multilingual transcription/translation |

**Notable LLM absences:** No Gemma, no Mistral, no Phi, no Mixtral cited.

### Llama family — first wiki sourcing

**Llama 2 70B** and **Llama 3.1 8B** are the wiki's first sourced Llama family members. CLAUDE.md scope explicitly lists "small Llama variants" as in-scope; this was zero-sourced before v5.1.

- **Llama 2 70B** is too large for mobile (70B parameters) — datacenter only.
- **Llama 3.1 8B** is in the small-LLM-on-device size class (8B), comparable to Gemma 7B (which the wiki has from May 2024 I/O 2024 transcript). Plausibly on-device-deployable in principle, though wiki has no on-device Llama 3.1 8B sourcing.
- 128K token context is large for an "8B" model — implies optimization beyond raw parameter count.
- **GPT-J replacement** — Llama 3.1 8B displaces GPT-J as the small-LLM reference. First sourcing of GPT-J as a historical MLPerf workload.

### Whisper Large V3 — first wiki sourcing

OpenAI's Whisper family for speech-to-text. Large V3 is the largest variant. **Multilingual transcription and translation.** Transformer encoder-decoder architecture.

Relates to wiki's [Speech Recognition API](../entities/genai-apis.md) tracking — Whisper is the open-source benchmark reference; Google's ML Kit Speech Recognition (Alpha) is the productized counterpart on Android. The two aren't directly compared in any wiki source, but Whisper as the industry-standard reference is useful context.

### Concrete year-over-year datacenter LLM improvement

> "Best Llama 2 70B improvement... as much as 50% over the best system in v5.0 release just six months ago."

**First sourced concrete year-over-year datacenter LLM performance gain in the wiki.** Useful as industry-trend context (datacenter LLM inference improving ~50% per 6-month round on best systems). Wiki's existing per-vendor Nano throughput numbers are vendor-controlled snapshots; this 50% YoY datacenter gain is a different (industry-wide, neutral) data point.

### Submitters (27 organizations)

Verbatim:
AMD, ASUSTek, Azure, Broadcom, Cisco, Coreweave, Dell, GATEOverflow, GigaComputing, Google, Hewlett Packard Enterprise, Intel, KRAI, Lambda, Lenovo, MangoBoost, MiTac, Nebius, NVIDIA, Oracle, Quanta Cloud Technology, Red Hat Inc, Single Submitter: Amitash Nanda, Supermicro, TheStage AI, University of Florida, Vultr.

**New v5.1 submitters:** MiTac, Nebius, Amitash Nanda (individual), TheStage AI, University of Florida, Vultr.

**Mobile-vendor absences (consistent with v6.0):** Qualcomm, MediaTek, Samsung, Apple, Arm — none submitted to v5.1 broad. The mobile-vendor absence pattern is now sourced across **two consecutive broad rounds** (v5.1 and v6.0).

### Cadence triangulation

- **v5.0 → v5.1:** 6 months (March 2025 → September 2025).
- **v5.1 → v6.0:** 6 months (September 2025 → April 2026).
- **6-month cadence** for MLPerf Inference broad now confirmed across **three data points**.
- This aligns with the working-group-stated cadence ("Publish mobile benchmark results every ~6 months") sourced from the [MLCommons Mobile Working Group page](./2026-05-03-mlperf-mobile-working-group.md).

### Hardware novelty in v5.1 (datacenter accelerators)

5 newly-available accelerators tested:
- AMD MI355X
- Intel Arc Pro B60
- NVIDIA GB300
- NVIDIA RTX 4000 Ada
- NVIDIA RTX Pro 6000 Blackwell

All datacenter; not directly mobile-relevant. Wiki should NOT extend Tensor/Snapdragon/Dimensity/Exynos coverage from this list.

### Other v5.1 highlights

- **First heterogeneous-systems submission** — software load-balancing across different accelerator types. Datacenter feature.
- **Interactive scenarios expanded** — tighter latency for "agentic LLM applications." Same expanded-interactive theme continues into v6.0.
- **Power submissions:** Lenovo (datacenter), GATEOverflow (edge). 2 new in v5.1.

## Notable details

- **Llama 3.1 8B's 128K token context** is impressive for an "8B" model — implies architectural improvements beyond parameter count. Useful context for thinking about on-device LLM context-window expansion.
- **Llama 2 70B 50% YoY improvement** is industry-trend data. Datacenter LLM inference improving ~50% per 6-month cycle on best systems.
- **27 v5.1 submitters** vs **24 v6.0 submitters** — slight decline. Possible: not all v5.1 submitters returned for v6.0; or some new v6.0 submitters offset.
- **Mobile vendors consistently absent** — the pattern is now firmly established across two broad rounds. Mobile-vendor MLPerf participation is reserved for the Mobile sub-track (v5.0 latest sourced).
- **GPT-J as historical predecessor** is wiki-new — implies LLMs were in MLPerf earlier than v5.1, just smaller / older models. The "Llama 3.1 8B replaces GPT-J" framing implies GPT-J was the prior small-LLM reference.

## Contradictions / agreements with other sources

- **Strengthens [MLPerf Inference v6.0 announcement source](./2026-04-01-mlperf-inference-v6-results.md)** — confirms broad-vs-Mobile distinction across two rounds; confirms ~6-month cadence.
- **Adds Llama 2 70B + Llama 3.1 8B as v5.1 LLM workloads** — v6.0 announcement only listed GPT-OSS 120B and DeepSeek-R1 as new LLM workloads; v5.1 brings Llama family into the MLPerf LLM benchmark inventory.
- **Whisper Large V3 first sourcing** — adjacent to wiki's existing [Speech Recognition API](../entities/genai-apis.md) tracking; not a direct contradiction or refinement.
- **No direct contradictions** with existing wiki claims.

## Pages updated

- [Gemini Nano](../entities/gemini-nano.md) — minor: extended LLM-benchmark callout with v5.1 workload list (Llama 3.1 8B, Llama 2 70B, Whisper Large V3, DeepSeek-R1); first sourced concrete YoY datacenter LLM gain (50%).
- [LiteRT](../entities/litert.md) — minor: broad-vs-Mobile distinction reinforced across v5.1 and v6.0; 6-month cadence triangulated.

## Inline mentions per no-stubs

- **Llama 2 70B** (datacenter LLM, out of mobile scope at 70B parameters)
- **Llama 3.1 8B** (small LLM, 128K context, plausibly on-device-deployable)
- **Whisper Large V3** (speech-to-text reference)
- **GPT-J** (historical predecessor, displaced by Llama 3.1 8B)
- 5 datacenter accelerators (out of wiki domain)
- New v5.1 submitters (MiTac, Nebius, etc. — datacenter, out of domain)

## Quotes (verbatim)

- **Title:** "MLCommons Releases New MLPerf Inference v5.1 Benchmark Results"
- **Llama 2 70B improvement:** "As much as 50% over the best system in v5.0 release just six months ago."
- **Mobile sub-track absence direction:** "To view the results for MLPerf Inference v5.1, please visit the Datacenter and Edge benchmark results pages."
