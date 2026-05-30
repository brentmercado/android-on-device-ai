---
title: Gherasim & García Sánchez, "Hardware optimization on Android for inference of AI models" (Nov 2025)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [academic, paper, arxiv, ucm, complutense, spain, gherasim, garcia-sanchez, snapdragon, snapdragon-8-gen-2, adreno-740, hexagon, kryo, samsung-tab-s9, litert, litert-next, quantization, resnet, yolo, yolo11, nov-2025, third-party, non-google]
---

# Gherasim & García Sánchez, "Hardware optimization on Android for inference of AI models" (Nov 2025)

## Citation

- **Title:** "Hardware optimization on Android for inference of AI models"
- **arXiv:** 2511.13453v1
- **Publication date:** 2025-11-17
- **Authors:** Iulius Gherasim, Carlos García Sánchez (Department of Computer Architecture and Automation, **Complutense University of Madrid (UCM)**, Spain)
- **Funding:** EU FEDER + Spanish MINECO (PID2021-126576NB-I00, PID2024-158311NB-I00) + NextGenerationEU/PRT
- **Provided as:** PDF pasted by Brent (2026-05-03)
- **Raw snapshot:** [`raw/2025-11-17-gherasim-android-hw-optimization-paper.md`](../../raw/2025-11-17-gherasim-android-hw-optimization-paper.md)

## TL;DR

**Wiki's third academic-origin source.** UCM (Complutense University of Madrid) joins ETH Zurich; source-type diversity now: Google (29) + MLCommons (5) + ETH Zurich (2) + UCM (1).

**Empirical study on Samsung Galaxy Tab S9 (Snapdragon 8 Gen 2)** evaluating ResNet (image classification) and YOLOv8 + YOLO11 (object detection) across CPU (Kryo) / GPU (Adreno 740) / NPU (Hexagon) with 7 quantization schemes. **NPU dominant** — up to 298× speed-up on YOLOv8x INT8 vs CPU-SC.

**Multiple wiki-significant first sourcings:**

1. **LiteRT Next** — Google's planned next iteration of LiteRT, explicitly named (focus on native accelerator offloading)
2. **LiteRT 2.0.2 NPU bug** — concrete version-specific issue (NPU pipeline broken; references `google-ai-edge/LiteRT` issue 3360); LiteRT 1.4.0 required for NPU work
3. **LiteRT INT16 kernel limitation** — no optimized implementations of 16-bit integer ops
4. **LiteRT's 7 quantization schemes** by name (float32, float16, int_quant, int_quant_int16_act, full_int_quant, full_int_quant_int16_act, dynamic_range_quant)
5. **`onnx2tf` package** (Katsuya Hyodo) — alternative PyTorch→TFLite conversion path
6. **Framework-conversion accuracy loss** — PyTorch → LiteRT: 0.83-1.77% on ResNet, 0.2-0.4 mAP on YOLO11. Important caveat: prior wiki framing of "INT8 quantization accuracy loss" includes both quantization AND format conversion.
7. **`ai_edge_torch` status confirmation** (Nov 2025: still early-development, lacks broad model support) — corroborates wiki's open question.
8. **Snapdragon 8 Gen 2 / SM8550-AC** SKU + **Adreno 740** GPU + **Micro Tile Inferencing** (Hexagon NPU technique) + **Samsung Galaxy Tab S9** device — all first wiki sourcings.
9. **Industry energy framings** (Google AI: 10-15% energy / 60% from inference; Meta: 10:20:70 experimentation:training:inference).
10. **NPU + Dynamic Quantization (DYN) incompatibility** — concrete on-device technical limitation.

Paper does NOT mention AICore or ML Kit GenAI APIs at all — pure LiteRT-based custom-ML evaluation track. Reinforces wiki's pattern that academic / third-party benchmarking lives on LiteRT, not AICore.

## Key claims

### Test hardware: Samsung Galaxy Tab S9 (Snapdragon 8 Gen 2)

- **Device:** Samsung Galaxy Tab S9 — first wiki sourcing of specific Samsung tablet
- **SoC:** Qualcomm Snapdragon SM8550-AC = **Snapdragon 8 Gen 2 Mobile Platform** — first wiki sourcing of this SKU. Fills gap between Ignatov 2018 paper's Snapdragon 845/835/820 and AI-Benchmark.com's Snapdragon 8 Elite / 8 Elite Gen 5.
- **CPU (Kryo, asymmetric big.LITTLE):** 3× Cortex-A510 (2.016 GHz) + 2× Cortex-A710 (2.803 GHz) + 2× Cortex-A715 (2.803 GHz) + 1× Cortex-X3 (3.36 GHz). First sourced specific Cortex-A510/A710/A715/X3 cores in a single Snapdragon SoC.
- **GPU:** Adreno 740 — 12 Shader Processors @ 719 MHz. First wiki sourcing of Adreno 740 SKU. Supports FP32 + FP16 modes.
- **NPU:** Hexagon Processor with tensor/scalar/vector units + shared internal memory. **Micro Tile Inferencing** technique partitions AI model layers and dispatches operations (tensor/scalar/vector) to dedicated execution units. **First wiki sourcing of "Micro Tile Inferencing"** as a Hexagon NPU architectural technique.

### LiteRT Next — forthcoming Google framework

> "in the near future it will be renewed again to LiteRT Next as Google keeps adding functionality to the framework, with the main focus being native support for accelerator offloading of model operations."

**First wiki sourcing of LiteRT Next.** Notable: paper actually USES LiteRT Next API for CPU+GPU workloads as of Nov 2025 (using version 2.0.2), so "LiteRT Next" is already a real (if early-stage) API surface. Falls back to standard LiteRT 1.4 for NPU due to bug.

### LiteRT 2.0.2 NPU bug — concrete version-specific issue

> "As of version 2.0.2 of LiteRT, the pipeline to run models in the NPU does not work properly, so for this paper version 1.4 was also needed to be able to use this accelerator."

**First sourced LiteRT version-specific bug** in the wiki. References `google-ai-edge/LiteRT` issue 3360 (commit 34682d3). Concrete production-impact data point: as of Nov 2025, LiteRT 2.0.2 was unusable for NPU workloads.

### LiteRT INT16 kernel limitation

> "even though many integer widths can be used for operations, weights and activations when saving the model and are actually supported by the Tensor class in LiteRT, there are no optimized implementations of operations for 16 bit integers."

Cites LiteRT's own documentation. **First sourced concrete LiteRT performance limitation** in the wiki — INT16 paths exist but lack optimized kernels. Practical implication: INT16 quantization is dramatically slower than INT8 across all tested devices in the paper (e.g., ResNet18 INT16: 791-882ms across all devices vs ~5-23ms for FP16/INT8 across most devices).

### LiteRT 7-scheme quantization catalog (Table II)

| Scheme | I/O | Operation | Activation | Weight |
|---|---|---|---|---|
| float32 | FP32 | FP32 | FP32 | FP32 |
| float16 | FP32 | FP32 | FP32 | FP16 |
| int_quant | FP32 | INT8 | INT8 | INT8 |
| int_quant_int16_act | FP32 | INT8 | INT16 | INT16 |
| full_int_quant | INT8 | INT8 | INT8 | INT8 |
| full_int_quant_int16_act | INT16 | INT8 | INT16 | INT16 |
| dynamic_range_quant (DYN) | FP32 | Mixed | FP32 | Mixed |

**First wiki sourcing of LiteRT's quantization scheme catalog.** Adjacent to the wiki's existing quantization concept-page candidate (`ai-edge-quantizer` from May 2026 org page). Now sourced: LiteRT itself supports 7 named quantization schemes; the `ai-edge-quantizer` tool presumably maps to / generates these.

### Conversion pipeline + `onnx2tf`

- **PyTorch → ONNX → TFLite** via:
  1. PyTorch's built-in export utilities
  2. **`onnx2tf` package by Katsuya Hyodo** — first wiki sourcing
- LiteRT's `ai_edge_torch` package: paper notes "still in early development and lacks broad model support" — corroborates wiki's open question on `ai_edge_torch` vs `litert-torch` status as of Nov 2025.

This is wiki-significant for two reasons: (a) `onnx2tf` is a community-maintained alternative to Google's `ai_edge_torch`; (b) confirms `ai_edge_torch` was still maturing in Nov 2025 (~17 months after May 2024 I/O 2024 announcement).

### NPU + Dynamic Quantization (DYN) incompatibility

> "the NPU accelerator lacks native support for such dynamic data type conversion. Consequently, the model must rely on the CPU to perform casting operations, requiring costly data transfers between the NPU and CPU for each precision change. This overhead drastically increases the overall latency, negating the potential speed-up of the lower-precision operations on the accelerator."

> "the NPU is optimized for acceleration using data pre-calculated ahead of time, not for operations computed at runtime."

**First sourced concrete on-device NPU technical limitation.** Dynamic Quantization simply doesn't work on the Hexagon NPU. Practical implication: developers using the Hexagon NPU must use static quantization schemes (full INT8 or INT16, not DYN).

### Framework conversion accuracy loss — wiki-significant

**PyTorch → LiteRT conversion alone introduces accuracy loss BEFORE any quantization:**

| Model | Top-1 accuracy lost (PyTorch → LiteRT) |
|---|---|
| ResNet18 | 0.95% |
| ResNet34 | 0.83% |
| ResNet50 | **1.77%** |
| ResNet101 | 1.16% |
| ResNet152 | 0.98% |

Plus YOLO11: 0.2-0.4 mAP loss (PyTorch → LiteRT alone).

> "discrepancies in the inner workings and operation implementations across the frameworks prevent a perfect 1:1 conversion."

**First sourced concrete framework-conversion accuracy loss.** Important caveat for the wiki: existing framing of "INT8 quantization accuracy loss" actually includes both the quantization itself AND the format conversion. Conversion alone accounts for ~1% of typical losses.

### Headline benchmark results

**NPU speed-ups vs CPU-SC FP32 baseline:**

| Model | NPU INT8 speed-up |
|---|---|
| ResNet18 | 130× |
| ResNet50 | 121× |
| ResNet152 | 164× |
| YOLOv8n | 47× |
| YOLOv8m | 209× |
| YOLOv8x | **298×** (highest in study) |
| YOLO11x | 174× |

**GPU16 (FP16 mode) on Adreno 740 ~2× faster than GPU32.** Quantization barely affects GPU performance — variations in precision (FP32, FP16, INT8, DYN) have marginal impact. **First sourced concrete GPU FP16 vs FP32 finding on Adreno 740.**

**CPU multi-threading scalability poor** — max ~3.4× speed-up due to asymmetric big.LITTLE Kryo. INT8 best for multi-threading (10-15×); FP precisions only 2-3×.

### Quantization accuracy loss patterns

**ResNet INT8 Top-1 loss:** 0.01% to 2.94% (smaller models hurt more — ResNet18 worst at 2.94%; ResNet101 best at 0.01%)

**YOLOv8 INT8 mAP loss:** 6.1-7.5 (substantial for object detection)

**YOLO11 INT8 mAP loss:** 6.6-8.7 (slightly worse than YOLOv8)

**Dynamic Quantization (DYN) loss:** minimal (0.0-0.2 mAP for YOLO; <0.2% Top-1 for ResNet) — but DYN doesn't work on NPU, so it's CPU/GPU-only.

### Industry energy framing (paper's introduction)

Sustainability data cited:
- **Google AI:** 10-15% of total energy use 2019-2021; **inference consumed 60%** of that energy
- **Meta:** energy capacity distribution **10:20:70** for experimentation:training:inference
- Google energy growth: 21% annually past decade
- Meta energy growth: 32% annually

**First wiki sourcing of these macro-level industry energy patterns.** Out of CLAUDE.md primary scope but useful adjacent context for the "why on-device inference matters" framing.

### Cross-source person triangulation

Paper cites the MLPerf paper (Reddi et al., ISCA 2020), which is co-authored by **William Chou (Qualcomm)** — same person sourced as Qualcomm representative on the [Ignatov 2018 paper](./2018-10-15-ai-benchmark-paper.md). Wiki's named-person inventory now triangulates William Chou across two academic sources (one direct co-author, one cited).

## Notable details

- **Source-type diversity expansion.** UCM is the wiki's third academic institution after ETH Zurich (Andrey Ignatov / Radu Timofte / Luc Van Gool). Spanish academic source adds geographic + institutional diversity.
- **Date positioning.** Nov 17 2025 falls between the wiki's Sept 2025 (MLPerf v5.1) and Dec 2025 (LiteRT for Android v2.1.0) sources. Useful timeline anchor.
- **LiteRT Next is real.** Wiki's prior framing of LiteRT was as the current runtime; this paper sources Google's planned next iteration. The paper was actually using LiteRT Next API for CPU+GPU workloads in Nov 2025, suggesting it's at least partially in production-test state.
- **LiteRT 2.0.2 NPU bug** is concrete and version-specific. The paper had to use TWO LiteRT versions (2.0.2 for CPU+GPU; 1.4 for NPU) to complete the experiment — significant production friction in late 2025.
- **`onnx2tf` as community alternative** to `ai_edge_torch` — suggests Google's official PyTorch path wasn't mature enough for Nov 2025 academic work; community tooling (Hyodo's `onnx2tf`) filled the gap.
- **Framework conversion accuracy loss** is a meaningful new wiki framing. Roughly half of typical "INT8 quantization losses" might actually be conversion losses, not quantization losses per se.
- **NPU + DYN incompatibility** suggests architectural / programming-model implications for developers — must commit to static quantization schemes for Hexagon NPU deployment.
- **Snapdragon 8 Gen 2 fills a wiki gap.** Wiki had Snapdragon 8 Elite (newer, May 2026 AI-Benchmark) and 8 Gen 3 referenced indirectly, plus older Snapdragons (845/835/820 from 2018 paper). Now 8 Gen 2 is sourced — establishes the (older Snapdragons) → 8 Gen 2 → 8 Gen 3 → 8 Elite → 8 Elite Gen 5 progression.
- **Adreno 740** sourced. Wiki had Adreno 200/506/630 from 2018; 8 Gen 2's Adreno 740 fills the gap.
- **Hexagon "Micro Tile Inferencing"** is a wiki-new architectural detail. Adds depth to the wiki's prior generic "Hexagon NPU" framing.
- **Paper does NOT mention AICore or ML Kit GenAI APIs.** This is a pure LiteRT-based custom-ML evaluation. Reinforces the wiki's pattern that academic / third-party / custom-model work happens on LiteRT, while AICore is exclusively for Google's GenAI APIs on Android phones.

## Contradictions / agreements with other sources

- **Strengthens [Ignatov 2018 paper](./2018-10-15-ai-benchmark-paper.md)** on academic-source pattern. Both papers methodically benchmark on-device AI on a single device with multiple precisions/devices.
- **Confirms `ai_edge_torch` early-development framing** from the [Mar 2026 MediaPipe LLM Inference page](./2026-03-31-mediapipe-llm-inference.md) (which characterized `ai-edge-torch` as stable but the wiki later questioned this with the May 2026 org-page fetch). Nov 2025 paper independently confirms `ai_edge_torch` was still maturing.
- **Refines wiki's quantization framing** with the framework-conversion accuracy-loss caveat. Prior MLPerf "X% of FP32" methodology (May 2026 fetch) didn't separate conversion from quantization losses; this paper does.
- **No direct contradictions** with current wiki claims.
- **Adjacent to AI-Benchmark.com (May 2026)** — both are academic studies of mobile AI but on different chip generations (AI-Benchmark covers latest including Snapdragon 8 Elite Gen 5; this paper covers Snapdragon 8 Gen 2 specifically).

## Pages updated

- [LiteRT](../entities/litert.md) — major: LiteRT Next forthcoming framework; LiteRT 2.0.2 NPU bug; INT16 kernel limitation; 7 quantization schemes; `onnx2tf` alternative pipeline; `ai_edge_torch` Nov 2025 status; framework-conversion accuracy loss.
- [Gemini Nano](../entities/gemini-nano.md) — minor: Snapdragon 8 Gen 2 / Adreno 740 / Hexagon Processor + Micro Tile Inferencing.
- [AICore](../entities/aicore.md) — minor: paper doesn't mention AICore — reinforces wiki pattern that academic / custom-ML benchmarking happens on LiteRT, not AICore.

## Inline mentions per no-stubs

- Iulius Gherasim, Carlos García Sánchez (UCM authors)
- UCM (Complutense University of Madrid) as third academic institution
- Snapdragon 8 Gen 2 / SM8550-AC SKU
- Kryo CPU specific cores
- Adreno 740 GPU
- Hexagon Processor + Micro Tile Inferencing
- Samsung Galaxy Tab S9 device
- Katsuya Hyodo's `onnx2tf` package
- LiteRT Next forthcoming framework
- 7 LiteRT quantization schemes by name
- ResNet18/34/50/101/152 family sizes
- YOLOv8 n/s/m/l/x sizes
- YOLO11 n/s/m/l/x sizes (extends MLPerf v6.0's YOLOv11 Large)
- Industry energy framings (Google 10-15% / 60%; Meta 10:20:70)
- William Chou (Qualcomm) cross-reference (cited via MLPerf paper)
- `google-ai-edge/LiteRT` issue 3360 (LiteRT 2.0.2 NPU bug)

## Quotes (verbatim, short)

- **Title:** "Hardware optimization on Android for inference of AI models"
- **LiteRT Next:** "in the near future it will be renewed again to LiteRT Next as Google keeps adding functionality to the framework, with the main focus being native support for accelerator offloading of model operations."
- **LiteRT 2.0.2 NPU bug:** "As of version 2.0.2 of LiteRT, the pipeline to run models in the NPU does not work properly, so for this paper version 1.4 was also needed to be able to use this accelerator."
- **NPU dynamic-quant limitation:** "the NPU is optimized for acceleration using data pre-calculated ahead of time, not for operations computed at runtime."
- **Framework conversion loss:** "discrepancies in the inner workings and operation implementations across the frameworks prevent a perfect 1:1 conversion."
- **`ai_edge_torch` status:** "this feature is still in early development and lacks broad model support."
