---
title: AI Benchmark academic paper (Ignatov et al., Oct 2018)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [ai-benchmark, eth-zurich, qualcomm, huawei, mediatek, arm, academic, paper, arxiv, nnapi, snpe, hiai, neuropilot, armnn, pixel-visual-core, oct-2018, historical, multi-vendor, third-party, non-google]
---

# AI Benchmark academic paper (Ignatov et al., Oct 2018)

## Citation

- **Title:** "AI Benchmark: Running Deep Neural Networks on Android Smartphones"
- **arXiv:** 1810.01109v2
- **Publication date:** 2018-10-15
- **Authors:** Andrey Ignatov, Radu Timofte (ETH Zurich); William Chou (Qualcomm); Ke Wang (Huawei); Max Wu (MediaTek); Tim Hartley (Arm); Luc Van Gool (ETH Zurich)
- **Provided as:** PDF pasted by Brent (2026-05-03)
- **Companion source:** [AI-Benchmark.com homepage (May 2026 fetch)](./2026-05-03-ai-benchmark-com.md)
- **Raw snapshot:** [`raw/2018-10-15-ai-benchmark-paper.md`](../../raw/2018-10-15-ai-benchmark-paper.md)

## TL;DR

**Wiki's earliest sourced document and most multi-vendor source.** Published Oct 2018, ~5.5 years before the wiki's next-earliest source (May 2024 I/O 2024 transcript). Co-authored by **5 organizations**: ETH Zurich (academic) + Qualcomm + Huawei + MediaTek + Arm (all 4 major mobile silicon vendors except Samsung). Google acknowledged for editing TF Mobile/TF Lite sections.

**Three major editorial outcomes:**

1. **NNAPI absence pattern broken.** Wiki had tracked "NNAPI unmentioned across 35 sources" as a strong implicit-supersession pattern. This paper has Section 2.7 dedicated to NNAPI — comprehensively documented. New entity page `nnapi.md` justified.
2. **Pixel Visual Core (Pixel 2, 2017)** — Google's pre-Tensor-G AI chip. Section 2.5 has substantive content. New entity page `pixel-visual-core.md` justified. Completes Google's Tensor lineage history (Pixel Visual Core 2017 → Tensor G3 2024 → Tensor G4 2025).
3. **First named individuals from Qualcomm, Huawei, Arm** — completes the major mobile silicon vendor people inventory in the wiki (combined with prior MediaTek + Samsung from MLCommons working group).

Plus extensive vendor SDK history (SNPE 2016, HiAI 2017, NeuroPilot 2018, Arm NN), specific 2018 chipset detail (Hexagon DSP family, Adreno evolution, Mongoose CPU generations, Cambricon NPU IP), TF Mobile vs TF Lite (2018 perspective), Caffe2 first sourcing, 9 benchmark test architectures (SRCNN/VDSR/SRGAN/ICNet/DPED first sourced), and concrete quantization trade-off (FP32 → INT8: ~1.0pp accuracy drop, 2× speed, 4× size).

## Author affiliations (multi-vendor)

| Author | Affiliation | First wiki sourcing? |
|---|---|---|
| Andrey Ignatov | ETH Zurich | Yes (AI-Benchmark lead author) |
| Radu Timofte | ETH Zurich | Yes (AI-Benchmark co-lead) |
| William Chou | Qualcomm | **Yes — first named Qualcomm individual** |
| Ke Wang | Huawei | **Yes — first named Huawei individual** |
| Max Wu | MediaTek | Second (after Koan-Sin Tan from MLCommons WG) |
| Tim Hartley | Arm | **Yes — first named Arm individual** |
| Luc Van Gool | ETH Zurich | Yes (senior author) |
| Przemyslaw Szczepaniak | Google | Acknowledged for TF Mobile/TF Lite section editing |

## Key claims

### NNAPI (Section 2.7) — comprehensively documented

Wiki's prior framing across 35 sources: "NNAPI unmentioned across all sources." This paper changes that — Section 2.7 has substantive coverage:

- **Android Neural Networks API.** Available Android 8.1+ (API level 27+). C API serving as intermediate layer between higher-level ML framework and device hardware acceleration.
- **Architecture:** Apps → ML framework → Android NN API → NN Runtime → NN HAL → Vendor NN drivers → Hardware (DSP / GPU / Specialized Processor).
- **Vendor driver requirement:** CPU fallback if absent.
- **Documented Android 8.1 NNAPI bug:** convolutional operations 2× slower than when drivers disabled.
- **Driver release timeline:**
  - Qualcomm: first NNAPI driver in Android O-MR1, initially in OnePlus 6 + Xiaomi Mi8.
  - Huawei: NNAPI drivers from Android 8.1 (EMUI 8.1) for Kirin 970/980.
  - MediaTek: for Helio P60; Vivo V11 first commercial device.
  - Samsung: Note 9 + Tab S4 used Google's default NNAPI drivers (CPU only).
  - Pixel Visual Core: NOT exposed via NNAPI.

**Implication for wiki framing:** The "NNAPI absence" pattern across post-2024 sources isn't because NNAPI never existed — it's because by 2024 NNAPI had been functionally superseded by LiteRT delegates + AICore. The wiki should now treat NNAPI as a historical Android API that was active 2018-2024 (roughly) and is now superseded.

### Pixel Visual Core (Section 2.5) — Google's pre-Tensor-G AI chip

- **Pixel 2 (XL), late 2017** — Google's first dedicated AI chip in a smartphone.
- Developed in collaboration with **Intel**.
- Architecture: 1 Arm Cortex-A53 (communications) + LPDDR4 RAM + 8 custom IPU cores.
- Each IPU: 512 ALUs, 256 processing elements as 16×16 array, custom VLIW.
- Native 8-bit and 16-bit integer support.
- **Up to 3.2 TFLOPS.**
- **NOT exposed via NNAPI** — Google didn't release SDK or drivers.
- Primarily used for HDR+ image processing (Google's camera pipeline).

**Wiki implication:** Google's AI chip lineage now extends back to 2017. Pixel Visual Core (2017, Pixel 2) → eventually Tensor G3 (Pixel 8, 2023) → Tensor G4 (Pixel 9, 2024-2025). The Pixel Visual Core was specifically a Google-internal accelerator (not exposed to developers); Tensor G-series became developer-accessible via AICore + ML Kit GenAI APIs.

### Vendor SDK history (Sections 2.1–2.6)

#### Qualcomm SNPE (Snapdragon Neural Processing Engine)
- Announced **May 2016** (10 years before this fetch — Qualcomm's pre-QNN AI SDK).
- Supported 17 Snapdragon SoCs at time of paper.
- Supports Caffe/Caffe2, TensorFlow, PyTorch, Chainer, MxNet, CNTK, PaddlePaddle (via ONNX).
- Vision Intelligence Platform (QCS603, QCS605) for IoT.

#### Huawei HiAI Mobile Computing Platform SDK
- Released late 2017.
- Kirin's NPU access.
- Caffe + TensorFlow Mobile/Lite.
- 16-bit float, 8-bit, 1-bit quantized models.
- Sparse-model speed-up (skip multiply-add for zero variables).
- HiAI Engine: ready-to-use vision algorithms (image categorization, face/facial attribute detection, document detection/correction, image super-resolution, QR code detection).
- NPU IP licensed from **Cambricon Technologies** (Cambricon-1A chip), peak 1.92 TFLOPs INT8 — first wiki sourcing of Cambricon.

#### MediaTek NeuroPilot SDK
- Launched early 2018 with Helio P60.
- Constructed around TensorFlow Lite + Android NNAPI.
- 4 components: TOCO-based quantization tools, extended TF Lite operator list, APU+GPU NNAPI drivers, profiling/debugging facilities.
- APU drivers: INT8 only.
- GPU drivers: FP16/32.

#### Arm NN SDK
- TensorFlow / Caffe / ONNX / TFLite parsers.
- Both CPU and GPU paths.
- CPU: Armv7+ with NEON.
- GPU: Mali Midgard (T6xx+) or Bifrost (G71/G51+) with OpenCL drivers.
- Supports FP32 and quantized INT8.

### Chipset historical detail (2018)

| Vendor | First mobile SoC | Latest 2018 high-end | Market share | First AI HA |
|---|---|---|---|---|
| Qualcomm | QSD8250 (2007) | Snapdragon 845 | ~55% | Snapdragon 820 (May 2015) |
| HiSilicon | K3V1 (2008) | Kirin 970/980 | ~10% | Kirin 970 NPU (2017) |
| MediaTek | (mobile div 2004) | Helio P60 | ~20% | Helio P60 APU (2018) |
| Samsung | S3C44B0 (2000) | Exynos 9810 | ~10% | (none publicly accessible — Exynos 8895 VPU was undocumented) |

**Detail:**
- **Hexagon DSP family in 2018:** 680 (Snapdragon 636/660/820/821), 682 (Snapdragon 835), 685 (Snapdragon 670/710/845).
- **Adreno GPU evolution:** 2.1 GFLOPS (Adreno 200) → 727 GFLOPS (Adreno 630).
- **Samsung Mongoose CPU generations:** M1 → M2 (~50% boost) → M3 (similar to M2).
- **Cambricon Technologies:** NPU IP source for Kirin 970 (1.92 TFLOPs INT8 peak).

### TensorFlow Mobile vs TF Lite (2018 perspective)

**TF Mobile:**
- More mature in 2018, broad operator support.
- **NO NNAPI integration** — CPU-only via Arm NEON.
- Vendor SDKs (SNPE/HiAI/NeuroPilot/ArmNN) provided partial HA.
- Deprecation announced.

**TF Lite (developer preview at time of paper):**
- .tflite format (FlatBuffers serialization).
- Limited operators (no image resizing, batch/instance normalization, LSTM, exponentiation, argmax).
- Only Inception-V3 + MobileNet + Smart Reply guaranteed to work.
- NNAPI compatible.
- ByteBuffer for output not supported (2× RAM/inference time for image-to-image).
- Migration from TF Mobile: relatively easy (similar Java APIs).

This is the wiki's first clear "TF Mobile vs TF Lite developer-experience" content. Wiki has TF Lite history from 2017 launch onward (per [I/O 2024 transcript](./2024-05-io-google-ai-edge-session-transcript.md)); this adds the 2018 transitional state.

### Caffe2 (Section 3.3)

**First wiki sourcing of Caffe2.**

- Caffe original 2013 by **Yangqing Jia** at UC Berkeley.
- Caffe2 2017 with Facebook's release; mobile version for iOS+Android.
- Comparable speed to TFLite (175ms vs 158ms for SqueezeNet on Snapdragon 821).
- HA via SNPE/HiAI/NeuroPilot/ArmNN.
- NNAPI support in development at time of paper (2018).

### AI Benchmark v2.0.0 — 9 deep learning tests (Section 4.1)

| Test | Task | Architecture | Size | Quantized | NNAPI |
|---|---|---|---|---|---|
| 1 | Image Classification | MobileNet-V1 | 4.3MB | yes | yes |
| 2 | Image Classification | Inception-V3 | 96MB | no | yes |
| 3 | Face Recognition | Inception-ResNet-V1 | 92MB | no | no |
| 4 | Image Deblurring | SRCNN | 0.3MB | no | yes |
| 5 | Super-Resolution (3×) | VDSR | 2.7MB | no | yes |
| 6 | Super-Resolution (4×) | SRGAN (ResNet-16) | 6.2MB | no | no |
| 7 | Semantic Segmentation | ICNet | 27MB | no | no |
| 8 | Image Enhancement | DPED (ResNet-4) | 1.6MB | no | yes |
| 9 | Memory Limits | SRCNN (escalating) | 0.3MB | no | yes |

**First wiki sourcing of:** SRCNN, VDSR, SRGAN, ICNet, DPED architectures used in mobile benchmarks. (MobileNet-V1, Inception-V3 were already inline-mentioned via MLPerf Mobile.)

### Concrete quantization trade-off (first sourced)

> "MobileNet... can be optimized further for mobile usage by quantization — converting its weights and activations from FLOAT32 to INT8 8-bit fixed point representation. Though this leads to an accuracy drop to 69.7%, the speed is simultaneously more than doubled and the size is reduced (by a factor of 4) to 4.3MB."

**FP32 → INT8 on MobileNet-V1:**
- Accuracy: 70.6% → 69.7% (~1.0pp drop)
- Speed: ~2× faster
- Size: ~4× smaller

**First sourced concrete quantization impact** in the wiki. Adjacent to the May 2026 MLPerf Mobile sourcing of "X% of FP32" quality methodology — together they establish wiki framing on quantization trade-offs.

### Selected 2018 benchmark results

| Device | SoC | AI-Score |
|---|---|---|
| Huawei P20 Pro | Kirin 970 | 6519 |
| OnePlus 6 | Snapdragon 845/DSP | 2053 |
| HTC U12+ | Snapdragon 845 | 1708 |
| Samsung Galaxy S9+ | Exynos 9810 Octa | 1628 |
| Google Pixel 2 | Snapdragon 835 | 1293 |

**2018 result observations:**
- Kirin 970 NPU dominant (~5× faster than next chipset).
- Float models on tests 2/4/5/8 (NNAPI-enabled): Kirin 970 NPU averages 132/274/240/193 ms.
- Snapdragon 845/DSP: 24ms quantized MobileNet (vs ~60-65ms CPU).
- Helio P60 dev with APU+GPU: 21ms quantized MobileNet.
- Tested 10,000+ smartphones and 50+ SoCs in the wild.

These are 2018 historical baseline numbers — not comparable to current AI-Benchmark scores (different test version, different chipsets, 8 years of evolution).

## Notable details

- **Earliest sourced wiki document.** Pushes wiki timeline back ~5.5 years.
- **Most multi-vendor authorship in the wiki.** ETH Zurich + Qualcomm + Huawei + MediaTek + Arm + Google (acknowledgment).
- **NNAPI gets its first comprehensive wiki source.** The "NNAPI absence" framing is now refined to "NNAPI was active 2018-2024 then functionally superseded by LiteRT delegates + AICore."
- **Pixel Visual Core surfaces.** Google's AI chip lineage now extends back to 2017 (Pixel 2). Pixel Visual Core was Google-internal-only (no SDK); Tensor G-series became developer-accessible.
- **Vendor SDKs predate AICore by 6-8 years.** SNPE (2016), HiAI (2017), NeuroPilot (2018) all predate Google's AICore (~2023). The wiki's prior framing of AICore as the canonical Android AI runtime should be tempered with this history.
- **Cambricon Technologies** as the NPU IP provider for Kirin 970 — first wiki sourcing of an external IP licensor for Android mobile NPU. Suggests other chipset NPUs may have similar IP-licensing structures.
- **2018 SoC market shares** suggest Qualcomm dominance is long-standing (~55%). MediaTek (~20%) and HiSilicon (~10%) and Samsung (~10%) round out the major players.
- **AI Benchmark tested 10,000+ devices in the wild by 2018** — establishes AI-Benchmark as a long-running benchmark with substantial reach.
- **Documented Android 8.1 NNAPI bug** (2× slower convolutions) is concrete; affects wiki's historical understanding of when NNAPI was truly performant.
- **Quantization trade-off (1.0pp / 2× / 4×)** is the wiki's first sourced concrete impact.
- **9 benchmark test architectures** are now sourced as specific models. Useful inventory.

## Contradictions / agreements with other sources

- **Refines wiki's NNAPI framing.** Prior wiki framing: "NNAPI absent across 35 sources." Refined: NNAPI was a major Android API documented in 2018-2019 era; functionally superseded by LiteRT delegates + AICore by 2024 era. **Major correction.**
- **Adds Pixel Visual Core to Tensor lineage.** Wiki had Tensor G3/G4; this surfaces the 2017 Pixel Visual Core as predecessor.
- **Establishes vendor SDK predecessors:** SNPE (Qualcomm 2016) is predecessor to current Qualcomm QNN delegate (May 2024) and Qualcomm AI Hub. HiAI (Huawei 2017) predates AICore. NeuroPilot (MediaTek 2018) is the same brand but presumably evolved.
- **Cambricon Technologies as NPU IP source** for Kirin 970 — wiki had Kirin generally; IP origin is wiki-new context.
- **Consistent with [AI-Benchmark.com homepage source (May 2026)](./2026-05-03-ai-benchmark-com.md)** on author institutional affiliations (ETH Zurich) — the 2026 homepage didn't show authors; this 2018 paper does.
- **No direct contradictions** with current wiki claims — paper is historical context for the modern wiki content.

## Pages updated

- **NEW:** [`nnapi.md`](../entities/nnapi.md) — Android Neural Networks API entity page. Documents NNAPI history (Android 8.1+, vendor driver requirement, system architecture), the wiki's "absence pattern" across modern sources (functional supersession by LiteRT + AICore), and chipset-specific NNAPI driver history.
- **NEW:** [`pixel-visual-core.md`](../entities/pixel-visual-core.md) — Google's pre-Tensor-G AI chip in Pixel 2 (late 2017). Documents the architecture, intentional non-exposure to developers, primary HDR+ use case, and lineage to Tensor G-series.
- [Gemini Nano](../entities/gemini-nano.md) — minor: Pixel Visual Core (2017) added to Tensor lineage as predecessor; concrete quantization trade-off (1pp/2×/4×) added; Cambricon Technologies as Kirin 970 NPU IP source.
- [AICore](../entities/aicore.md) — minor: NNAPI as historical predecessor pattern (vendor SDKs SNPE/HiAI/NeuroPilot predate AICore by 6-8 years; AICore is the latest in a long line of attempts to provide unified mobile AI runtime); first sourced SDK ecosystem context.
- [LiteRT](../entities/litert.md) — minor: TF Mobile vs TF Lite (2018 perspective); SNPE/HiAI/NeuroPilot/Arm NN historical SDK ecosystem; Caffe2 first sourcing.

## Inline mentions per no-stubs

- Andrey Ignatov, Radu Timofte, William Chou, Ke Wang, Max Wu, Tim Hartley (named individuals)
- Cambricon Technologies (NPU IP licensor)
- SNPE, HiAI, NeuroPilot, Arm NN SDKs (vendor SDK ecosystem)
- Hexagon DSP family (680/682/685)
- Adreno 506/630 GPU SKUs
- Mali-G72 MP3 GPU
- Samsung VPU in Exynos 8895
- Mongoose M1/M2/M3 CPU generations
- VDSR, SRGAN, ICNet, DPED, SRCNN benchmark architectures
- Caffe2 (Facebook's 2017 mobile ML framework)

## Quotes (verbatim)

- **Title:** "AI Benchmark: Running Deep Neural Networks on Android Smartphones"
- **MobileNet quantization (Section 4.1, Test 1):** "MobileNet... can be optimized further for mobile usage by quantization — converting its weights and activations from FLOAT32 to INT8 8-bit fixed point representation. Though this leads to an accuracy drop to 69.7%, the speed is simultaneously more than doubled and the size is reduced (by a factor of 4) to 4.3MB."
- **NNAPI Android 8.1 bug (Section 5.2):** "due to a bug in Android 8.1 with default NNAPI drivers, the performance of (convolutional) operations is twice as slow as when these drivers are disabled."
- **Reach:** "the in-the-wild performance of about 200 Android devices and major mobile chipsets, as collected with our AI Benchmark, for over 10,000 smartphones and tablets."
