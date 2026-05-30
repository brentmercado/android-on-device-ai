---
title: MLPerf Inference Mobile (MLCommons benchmark page)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [mlcommons, mlperf, benchmark, mobile, third-party, non-google, standards-body, stable-diffusion, mobilebert, vision, may-2026]
---

# MLPerf Inference Mobile (MLCommons benchmark page)

## Citation

- **URL:** `https://mlcommons.org/benchmarks/inference-mobile/`
- **Governing org:** MLCommons / MLPerf
- **Latest benchmark version:** v5.0 (visible on page); version history v5.0 / v4.0 / v2.1 / v0.7
- **Fetched:** 2026-05-03 via WebFetch extraction (overview only; interactive results table did NOT render)
- **Raw snapshot:** [`raw/2026-05-03-mlperf-inference-mobile.md`](../../raw/2026-05-03-mlperf-inference-mobile.md)

## TL;DR

**The wiki's first non-Google source.** Until this ingest, all 29 wiki sources were Google (developer docs, blog posts, GitHub repos under Google orgs, Google I/O sessions). MLCommons is a neutral cross-vendor standards body — opens the door to broader sourcing.

The page itself is **overview-level** — defines the benchmark suite (9 workloads, 4 scenarios, "X% of FP32" quality methodology, submission categories) but does NOT include actual performance numbers, vendor SKUs, or specific runtime names. Those live in the dynamic results table that didn't render in WebFetch.

**Two significant industry-context data points** for the wiki:

1. **MLPerf Mobile v5.0 has NO LLM benchmarks.** Stable Diffusion 1.5 (text-to-image) is the only generative AI workload. Means the wiki's existing per-vendor LLM throughput numbers (Pixel 9 Pro 11 tok/s decode etc.) are **vendor-controlled benchmarks** — there is no neutral cross-vendor mobile LLM benchmark yet.
2. **Stable Diffusion 1.5 is benchmarked on-device** at industry-standard level — wiki has previously framed image generation only as cloud (Imagen / Nano Banana). On-device text-to-image has neutral benchmarking.

Plus: 7 vision/image-processing workloads + 1 BERT-class language workload sourced as benchmarked at industry-standard level. Quantization-quality methodology ("X% of FP32") first sourced.

## Filed thin (overview-only fetch)

The dynamic results table didn't render. Per the established low-yield-deep-dive editorial precedent, this source page captures what's actually in the fetch (benchmark structure, workload list, methodology) without speculating about results-table content. Future fetches into `mlcommons/mobile_open` repo or the arXiv paper would provide the deeper data.

## Key claims

### Benchmark identity

- **Name:** MLPerf Inference: Mobile.
- **Latest version:** v5.0.
- **Version history visible:** v5.0, v4.0, v2.1, v0.7.
- **Governing org:** MLCommons (the consortium that maintains MLPerf).

### Benchmark workloads (v5.0)

Nine workloads:

**Generative AI (1):**
- **Stable Diffusion 1.5** — text-to-image, MS-COCO 2014. Only GenAI workload.

**Language (1):**
- **Mobile-BERT** — language processing, SQUAD 1.1. F1 score 94 baseline; quality target 87.4% ~ 93% of FP32.

**Vision (5):**
- **MobileDETs** — object detection, MS-COCO 2017. Quality target 27.075 ~ 95% of FP32.
- **MOSAIC** — segmentation, ADE20K (32 classes).
- **MobileNetV4** — image classification, ImageNet.
- **MobileNetEdge TPU** — image classification, ImageNet.
- **DeepLabV3+ (MobileNetV2)** — segmentation, ADE20K.
- **SSD-MobileNetV2** — object detection, MS-COCO 2017.

**Image Processing (1):**
- **EDSR F32B5** — super resolution, OpenSR.

### Scenario types and metrics

Four execution scenarios:

| Scenario | Metric |
|---|---|
| Single stream | 90th-percentile latency |
| Multiple stream (v1.1 and earlier) | Max inferences per query |
| Multiple stream (v2.0+) | 99th-percentile latency |
| Server | Max Poisson throughput parameter |
| Offline | Measured throughput |

### Quality-target methodology

Quality targets expressed as percentage of FP32 baseline:

> "Mobile-BERT: 87.4% ~ 93% of FP32 (F1 score: 94)"
> "MobileDETs: 27.075 ~ 95% of FP32"

**First sourced quantization-quality methodology in the wiki.** Specific bit-widths (int8, int4) NOT enumerated on the overview page.

### Submission categories

Per the page:
- **Available** — production-quality submissions.
- **Preview** — pre-production / preview submissions.
- **RDI (Research, Development, Internal)** — research / experimental category. First wiki sourcing of this category framing.

### Submission metadata

Submissions record "ML framework and primary ML hardware library used" — confirms each submission is tagged with framework + hardware library. Implies the results table (which didn't render) has runtime / vendor specifics.

### Linked resources

- **Rules:** `github.com/mlcommons/mobile_open` (`rules/mobile_inference_rules.adoc`)
- **Reference implementations:** `github.com/mlcommons/mobile_models`
- **Messaging guidelines:** `github.com/mlcommons/policies` (`MLPerf_Results_Messaging_Guidelines.adoc`)
- **Mobile working group:** join link provided
- **Academic paper:** arXiv `2012.02328` ("MLPerf Mobile Inference Benchmark")

## Notable details

- **First non-Google source.** Editorial precedent for the wiki. Future neutral / third-party / vendor / community sources fit naturally now.
- **MLPerf Mobile has no LLM benchmarks (v5.0).** The industry-standard mobile inference benchmark hasn't yet incorporated on-device LLMs. Means:
  - Wiki's existing Pixel 9 Pro 510 tok/s prefill / 11 tok/s decode numbers (May 2025 launch blog) are Google-internal / vendor-controlled benchmarks, not neutral cross-vendor.
  - No way to compare Tensor G5 vs Snapdragon NPU vs Dimensity APU vs Exynos NPU on LLM throughput at industry-standard level.
  - Future MLPerf Mobile rounds may add LLM workloads — worth re-checking.
- **Stable Diffusion 1.5 as benchmarked on-device workload** — wiki has had image generation only as cloud (Imagen, Nano Banana / Gemini Flash). On-device text-to-image is benchmarked at industry-standard level — implies real on-device deployment paths for SD 1.5 exist (likely via LiteRT or vendor SDKs).
- **Mobile-BERT inclusion** confirms BERT-class language models have a benchmarked on-device path. Wiki previously had no BERT-on-device sourcing.
- **MobileNetEdge TPU** workload — implies Google Tensor's TPU has a benchmarked path (the "Edge TPU" naming).
- **Page is dynamic / interactive** — the actual results table is rendered client-side and didn't appear in WebFetch's static-HTML extraction. To get specific performance numbers would need either: (a) interactive UI access, (b) `mlcommons/mobile_open` repo metadata, or (c) the arXiv paper.

## Contradictions / agreements with other sources

- **Refines wiki's existing performance-number framing** — Pixel 9 Pro throughput numbers from May 2025 launch blog are now contextualized as vendor-controlled (no neutral comparison exists). Adds a hedge to the wiki's existing performance numbers.
- **Adds new model architectures** to the wiki's vocabulary that weren't previously sourced: Stable Diffusion 1.5, Mobile-BERT, MobileDETs, MOSAIC, EDSR, MobileNetV4, MobileNetEdge TPU.
- **No direct contradictions** with existing wiki claims. Different domain (third-party benchmark vs Google product/runtime documentation).
- **Adjacent to wiki's existing quantization framing.** Wiki has "PT to E" PyTorch quantization (May 2024 transcript) and `ai-edge-quantizer` tool (May 2026 org page) but no quality-impact methodology. MLPerf's "X% of FP32" framing is the first sourced quality methodology.

## Pages updated

- [LiteRT](../entities/litert.md) — minor: MLPerf Mobile noted as the industry-standard mobile inference benchmark; LiteRT submissions presumably participate (specific results not yet sourced).
- [Gemini Nano](../entities/gemini-nano.md) — minor: existing Pixel 9 Pro throughput numbers contextualized as vendor-controlled (no neutral cross-vendor mobile LLM benchmark exists per MLPerf Mobile v5.0).

## Quotes

- **Mobile-BERT quality target (verbatim):** "Mobile-BERT: 87.4% ~ 93% of FP32 (F1 score: 94)"
- **MobileDETs quality target (verbatim):** "MobileDETs: 27.075 ~ 95% of FP32"
- **Submission metadata field (verbatim):** "ML framework and primary ML hardware library used"
- **Results table reference (verbatim):** "MLCommons results are shown in an interactive table"
