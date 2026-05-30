---
title: MLCommons Releases New MLPerf Inference v6.0 Benchmark Results (Apr 2026)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [mlcommons, mlperf, inference, datacenter, edge, llm, speculative-decoding, gpt-oss, deepseek-r1, scope-adjacent, april-2026, third-party, non-google]
---

# MLCommons Releases New MLPerf Inference v6.0 Benchmark Results (Apr 2026)

## Citation

- **URL:** `https://mlcommons.org/2026/04/mlperf-inference-v6-0-results/`
- **Title (verbatim):** "MLCommons Releases New MLPerf Inference v6.0 Benchmark Results"
- **Publication date:** 2026-04-01
- **Author:** ML Commons (organizational; press release format)
- **Fetched:** 2026-05-03 via WebFetch extraction
- **Companion sources:** [MLPerf Inference Mobile benchmark page](./2026-05-03-mlperf-inference-mobile.md), [MLCommons Mobile Working Group page](./2026-05-03-mlperf-mobile-working-group.md), [`mlcommons/mobile_open` GitHub repo](./2026-05-03-github-mlcommons-mobile-open.md)
- **Raw snapshot:** [`raw/2026-04-01-mlperf-inference-v6-results.md`](../../raw/2026-04-01-mlperf-inference-v6-results.md)

## TL;DR

**Scope-adjacent source.** This is the broad **MLPerf Inference v6.0** announcement (datacenter + edge), NOT MLPerf Mobile v6.0 (Mobile category v6.0 results not published in this round). Filed because of three genuine first sourcings:

1. **Speculative decoding** first sourced (CLAUDE.md scope item, zero-sourced before this) — DeepSeek-R1's interactive scenario uses speculative decoding.
2. **MLPerf Inference broad suite has LLM workloads in v6.0**: GPT-OSS 120B and DeepSeek-R1. Refines wiki's prior unhedged "MLCommons has no LLM benchmarks" framing — they do, just not in the Mobile sub-track.
3. **Mobile-vendor absences explicit** — Qualcomm, MediaTek, Samsung, Apple, Arm did NOT submit to v6.0 datacenter/edge. Consistent with v6.0 being datacenter-focused.

Plus: ~6-month cadence confirmed for MLPerf Inference broad (v5.1 → v6.0); MLPerf Inference (broad) vs MLPerf Mobile (sub-track) distinction now explicit; Meta + Ultralytics added as industry partners (alongside Shopify).

## Filed thin (scope-adjacent)

This source is the broader MLPerf Inference suite, not directly Android on-device AI. Filed because of the speculative decoding + LLM-benchmark-existence findings, but kept brief on datacenter-scale numbers (72 nodes, 288 accelerators) which aren't relevant to Android on-device AI.

## Key claims

### Scope clarification (significant for wiki)

**MLPerf Inference is the broad benchmark suite.** It includes:
- **Datacenter** category
- **Edge** category
- **Mobile** category (separate sub-track; sourced via prior wiki MLCommons fetches)
- **Tiny** category (mentioned in nav only)

**This v6.0 announcement covers datacenter (11 tests, 5 new/updated) + edge (1 new YOLOv11 Large).** **Mobile category v6.0 results: NOT PUBLISHED** in this announcement. MLPerf Mobile v5.0 remains the latest visible Mobile-track version per prior wiki sourcing.

This refines the wiki's prior framing — the wiki had been treating "MLPerf Mobile v5.0" as the relevant benchmark; the broader **"MLPerf Inference v6.0"** is a different (and more advanced) artifact that doesn't include the Mobile sub-track in this round.

### LLM workloads in v6.0 (datacenter / edge)

Two new LLM workloads in v6.0 (datacenter):

- **GPT-OSS 120B** — LLM for math, reasoning, coding. **First wiki sourcing of GPT-OSS as a model family.** "OSS" likely indicates open-source, but exact provenance not detailed in the announcement.
- **DeepSeek-R1** — advanced reasoning LLM. **First wiki sourcing of DeepSeek-R1.** Interactive scenario uses **speculative decoding**.

**Notable LLM absences:** No Llama (Meta), Gemma (Google), Mistral, Phi (Microsoft), Mixtral, or GPT-J in the cited v6.0 LLM workloads. Surprising given Meta is named as an industry partner; their Llama family isn't in v6.0.

**Mobile category LLM benchmarks: still none** per prior wiki sourcing (MLPerf Mobile v5.0 had none; v6.0 Mobile not in this announcement). The `llm/` directory in `mlcommons/mobile_open` repo is still the only signal of LLM-benchmark activity for the Mobile track.

### Speculative decoding — first sourced (CLAUDE.md scope item)

DeepSeek-R1's interactive scenario uses **speculative decoding**. **First wiki sourcing of speculative decoding** — this is a CLAUDE.md domain technique that was zero-sourced before this fetch. Currently inline mention only; future deeper sourcing would justify a concept page.

### Other new v6.0 workloads (NOT directly mobile-relevant)

- **DLRMv3** — recommender systems; first sequential recommendation benchmark in MLPerf history.
- **Text-to-video generation** — first text-to-video benchmark in MLPerf Inference suite.
- **Vision-language model (VLM) from Shopify product catalog** — VLM workload sourced from a real industry partner.
- **YOLOv11 Large** — object detection, edge category.

### Submitters (24 organizations)

Verbatim list:
AMD, ASUSTeK, Cisco, CoreWeave, Dell, GATEOverflow, GigaComputing, Google, Hewlett Packard Enterprise, Intel, Inventec Corporation, KRAI, Lambda, Lenovo, MangoBoost, MiTAC, Nebius, Netweb Technologies India Limited, NVIDIA, Oracle, Quanta Cloud Technology, Red Hat, Stevens Institute of Technology, Supermicro.

**Mobile-relevant analysis:**
- **Present:** Google, Intel, NVIDIA (also have datacenter products).
- **Absent (mobile vendors):** Qualcomm, MediaTek, Samsung, Apple, Arm. None submitted to v6.0 datacenter/edge.

The mobile-vendor absence is itself a data point — these vendors presumably reserve their submissions for MLPerf Mobile rounds rather than the broader Inference rounds.

### Cadence

> "30% increase in multi-node submissions vs. v5.1 (6 months prior)"

Implies MLPerf Inference v5.1 → v6.0 was ~6 months apart. Aligns with the working-group-stated ~6-month cadence (per the [MLCommons Mobile Working Group source](./2026-05-03-mlperf-mobile-working-group.md)). Cadence applies to the broad Inference suite; Mobile sub-track may have its own cadence.

### Industry partners

- **Meta** — first wiki mention (in MLCommons context).
- **Shopify** — already in wiki context as early-access AI Edge Torch partner from May 2024 I/O 2024.
- **Ultralytics** — first wiki mention.

### Datacenter scale numbers (NOT Android-on-device-AI relevant)

Press release cites:
- Largest system: 72 nodes, 288 accelerators (4× prior round's max).
- 10% of submissions exceeded 10 nodes (vs 2% previously).

These are datacenter scales. The wiki should NOT confuse these with mobile-relevant numbers.

## Notable details

- **Speculative decoding** is the most wiki-relevant first sourcing here. CLAUDE.md scope explicitly lists it; the wiki had zero sourcing on it before this. Even one mention warrants noting.
- **GPT-OSS 120B and DeepSeek-R1** are datacenter-class LLMs (120B parameters; DeepSeek-R1 typical sizes are 7B-671B), not on-device. Inline-mention-only on Gemini Nano is the right scope.
- **Llama / Gemma / Mistral / Phi absent** from MLPerf Inference v6.0 LLM workloads is itself notable — these are the open-weight model families the wiki has previously sourced (Gemma family extensively; Phi via deprecated MediaPipe LLM Inference; Qwen/Phi as LiteRT-LM models; TinyLlama from I/O 2024 demo). MLPerf Inference v6.0 chose GPT-OSS 120B and DeepSeek-R1 as the LLM workloads, not the wiki-tracked open-weight families. Possible reason: GPT-OSS and DeepSeek-R1 are larger/more challenging benchmarks suitable for datacenter contexts.
- **No mobile vendors submitted to v6.0** — Qualcomm/MediaTek/Samsung/Apple/Arm absence in datacenter/edge round. Reinforces the MLPerf Inference broad / MLPerf Mobile sub-track distinction.
- **April 1, 2026 publication date** — coincidentally April Fool's Day, but content is genuinely a real benchmark release (not satirical).

## Contradictions / agreements with other sources

- **Refines wiki's MLPerf-LLM framing.** Prior wiki sourcing (Mobile-track-focused) had implied "MLCommons has no LLM benchmarks." Reality: MLCommons has LLM benchmarks in MLPerf Inference broad (GPT-OSS 120B, DeepSeek-R1), just not yet in the Mobile sub-track. Refinement: "MLPerf Mobile v5.0 has no public LLM workloads, but the broader MLPerf Inference v6.0 (datacenter/edge) does — and the `llm/` directory in `mlcommons/mobile_open` may eventually bring LLMs to Mobile."
- **Strengthens wiki's understanding of MLPerf Inference structure** — sub-tracks (datacenter/edge/mobile/tiny) on different cadences and workload sets.
- **No direct contradictions** with existing wiki claims. Adjacent / refining content.
- **Confirms ~6-month cadence** for MLPerf Inference broad (sourced separately from working group page).

## Pages updated

- [Gemini Nano](../entities/gemini-nano.md) — minor: refined LLM-benchmark callout to clarify MLPerf Inference broad has LLMs (GPT-OSS 120B, DeepSeek-R1) in datacenter/edge but Mobile sub-track still has none.
- [LiteRT](../entities/litert.md) — minor: clarified that LiteRT-as-MLPerf-reference-runtime is for the Mobile sub-track specifically; broader MLPerf Inference v6.0 (datacenter/edge) is a separate track.

## Inline mentions per no-stubs

New models / techniques sourced as inline mentions only:
- **GPT-OSS 120B** — datacenter LLM, out of wiki primary domain (not on-device).
- **DeepSeek-R1** — datacenter reasoning LLM with speculative decoding.
- **Speculative decoding** — CLAUDE.md scope item, first sourced; future concept-page candidate when more sources surface.
- **DLRMv3, YOLOv11 Large, text-to-video as benchmark category** — datacenter/edge workloads, not directly mobile-relevant.
- **Meta, Ultralytics** — industry partners; not Android-on-device-AI domain entities.

## Quotes (verbatim)

- **Title:** "MLCommons Releases New MLPerf Inference v6.0 Benchmark Results"
- **Cadence reference:** "30% increase in multi-node submissions vs. v5.1 (6 months prior)"
