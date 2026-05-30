---
title: Xiao et al., "Understanding Large Language Models in Your Pockets" (Feb 2026)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [academic, paper, arxiv, sun-yat-sen, nanjing, china, mobile-llm, benchmark, llama-cpp, mlc-llm, gguf, k-quant, snapdragon, dimensity, kirin, apple-m1, mali, adreno, hybrid-inference, dvfs, thermal-throttling, third-party, non-google]
---

# Xiao et al., "Understanding Large Language Models in Your Pockets" (Feb 2026)

## Citation

- **Title:** "Understanding Large Language Models in Your Pockets: Performance Study on COTS Mobile Devices"
- **arXiv:** 2410.03613v5
- **Original v1:** October 3, 2024
- **v5 (latest revision):** February 9, 2026
- **Authors:** Jie Xiao, Qianyi Huang, Xu Chen (Sun Yat-Sen University), Chen Tian (Nanjing University)
- **Provided as:** PDF pasted by Brent (2026-05-03)
- **Raw snapshot:** [`raw/2026-02-09-xiao-mobile-llm-perf-paper.md`](../../raw/2026-02-09-xiao-mobile-llm-perf-paper.md)

## TL;DR

**Most comprehensive cross-vendor on-device LLM benchmark in the wiki.** 7 devices × 4 SoC vendors (Qualcomm, MediaTek, HiSilicon, Apple) × 6 LLMs × 2 frameworks (llama.cpp, MLC LLM) × 7 quantization schemes. **Two more Chinese academic institutions** added (Sun Yat-Sen University, Nanjing University) — wiki's Chinese academic cluster now spans 5 institutions across 2 papers. Cites Yin et al. 2024 LLMaaS paper at reference [9] — direct connection to wiki's most recent ingest.

**Major editorial outcomes:**

1. **First sourced parameter counts for Gemini Nano.** Paper cites Google as listing **1.8B and 3.25B** sizes for Nano. Likely Nano 1 (1.8B) and Nano 2 (3.25B) — Nano 2 was described in Oct 2024 as "nearly twice the size" of Nano 1, and 1.8 × ~1.8 ≈ 3.25 fits. Resolves a long-standing wiki open question. Caveat: third-party academic citation, not Google-confirmed in any source the wiki has direct access to.
2. **First Apple silicon LLM benchmarks in wiki.** Apple M1 in iPad Pro tested directly alongside Snapdragon / Dimensity / Kirin SoCs. Apple M1 ~10 tok/s decode for Llama2-7B; Apple M1 GPU achieves **92% ALU utilization** vs Adreno 750's ~20% (~8× speedup).
3. **Mali "better hardware, worse software" finding.** Mali-G720 Immortalis MP12 has 1.5× theoretical FP16 throughput vs Adreno 750 (6456 vs 4314 GFLOPS) but achieves only ~3% ALU utilization on LLM prefill — concrete software-hardware misalignment. Mali GPUs slower than CPUs on LLM prefill on Dimensity 9300 / Kirin 9000E.
4. **Hybrid CPU+GPU within-device inference architectural recommendation.** Paper advocates GPU for prefill (compute-bound) + CPU for decode (memory-bound). **Different "hybrid" from wiki's existing on-device + cloud hybrid** (Kakao Mobility — Nano + Gemini Flash routing). Same word, different scope. Concept-page candidate; flag, don't file yet (1 substantive sourcing).
5. **Many wiki-new chip / framework / technique first sourcings:** Snapdragon 8+ Gen 1 + Snapdragon 870 + Kirin 9000E + Kirin 985 + Apple M1; **mnn-llm (Alibaba)**, **TVM compiler**, **GGUF format**, **K-quant** (Q3_K_M / Q4_0 / Q4_K_M / etc.), **AWQ**, **OdesseyLLM**, **MQA**, **FlashAttention**; ARM **smmla / sdot / SVE / SVE2 / SME** instructions; profilers (Snapdragon Profiler / Arm Streamline / Xcode / Perfetto / clpeak).
6. **Apple Intelligence + Copilot+ PC** as system-service LLM peers of AICore — first wiki sourcing. Contextualizes AICore in the cross-OS LLMaaS landscape.

## Key claims

### Methodology

- **7 mobile devices, 4 SoC vendors:**
  - Xiaomi 14 Pro (Snapdragon 8 Gen 3, Adreno 750, 16GB)
  - Xiaomi Pad 6 Pro (Snapdragon 8+ Gen 1, Adreno 730, 16GB)
  - Huawei Matepad 11 Pro (Snapdragon 870, Adreno 650, 8GB)
  - Vivo Pad 3 Pro (Dimensity 9300, Mali-G720 Immortalis MP12, 16GB)
  - Huawei Matepad 12.6 Pro (Kirin 9000E, Mali-G78 MP22, 12GB)
  - Huawei Nova 7 (Kirin 985, Mali-G77 MP8, 8GB)
  - iPad Pro 11-inch 3rd gen (Apple M1, 8GB)
- **6 LLMs:** Llama 3.2-1B / 3B, Llama2-7B, Qwen3-1.7B / 4B, Gemma 3-1B
- **2 inference engines:** llama.cpp (CPU + some GPU), MLC LLM (GPU via OpenCL on Android, native on iOS)
- **7 quantization schemes:** Q3_K_M, Q4_0, Q4_K_M, Q5_K_M, Q6_K, Q8_0, F16

### Cross-vendor LLM throughput data (Llama2-7B 4-bit, llama.cpp CPU)

64-token prompt + 128-token generation:

| Device | Prefill tok/s | Decode tok/s |
|---|---|---|
| iPad Pro M1 | 20.2 | 10.3 |
| Vivo Pad 3 Pro (Dimensity 9300) | 13.2 | 9.3 |
| Xiaomi 14 Pro (SD8G3) | 11.5 | 7.5 |
| Xiaomi Pad 6 Pro (SD8+G1) | 7.0 | 3.4 |
| Huawei Matepad 12.6 Pro (Kirin 9000E) | 6.9 | 4.5 |
| Huawei Matepad 11 Pro (SD870) | 5.4 | 2.5 |
| Huawei Nova 7 (Kirin 985) | 5.6 | 3.0 |

**Wiki implications:**

- First sourced cross-vendor on-device LLM throughput numbers. Wiki's prior data was Google-controlled (Pixel 9 Pro Tensor G4 Nano 11 tok/s decode / 510 tok/s prefill from May 2025; SD8G3 Qualcomm vendor claim 20 tok/s from Yin et al.).
- Apple M1 ~10 tok/s decode aligns with the Yin et al. paper's earlier mention of llama.cpp on MI14 / SD8G3 (Llama2-7B 4-bit, ~7 tok/s decode at 64-token prompt). Cross-corroborates SD8G3 ballpark.
- **Dimensity 9300 outperforms SD8G3 on this benchmark** — Dimensity 9300's All-Big-Core architecture (no efficiency cores) gives more parallel CPU compute.
- **Kirin SoCs lag Snapdragon / MediaTek by 2-3×** even at the high end (Kirin 9000E).

### Apple silicon vs Android silicon

- **Apple M1 fastest among tested.** As laptop-grade silicon, paper acknowledges not directly comparable to phone SoCs.
- **Armv8-A (Cortex-A76 / A77) CPUs only 2-4 tok/s decode** for Llama2-7B 4-bit.
- **Armv9-A (Cortex-X4) with smmla / sdot specialized instructions closes the gap** with iOS — comparable throughput.
- The architectural transition from Armv8-A to Armv9-A is the key factor enabling Android phones to approach iOS LLM performance.

### Gemini Nano parameter counts (FIRST SOURCING)

Verbatim from paper:

> "Google's Gemini Nano [41], specifically designed for mobile devices, comes in **1.8B and 3.25B sizes**, which have been integrated into Pixel 8 Pro and can perform text summarization and provide intelligent responses locally."

**Wiki implication:** First sourced concrete parameter counts for Gemini Nano. Wiki had this as a long-standing open question across all prior 38 sources.

**Likely correspondence:**
- **Nano 1 = 1.8B**
- **Nano 2 = 3.25B**

Justification: Oct 2024 launch blog described Nano 2 as "nearly twice the size" of Nano 1. 1.8 × ~1.8 ≈ 3.25 fits. The 3.25B figure also explains the ~3.92 GB weight footprint observed for 7B models (Nano at half that = ~2 GB weights, plausible for AICore's claimed memory profile).

**Caveats:**
- Reference [41] is Google's gemini.google.com homepage — indirect citation, not first-party Google paper or doc.
- Paper does not specify which Nano version maps to 1.8B vs 3.25B.
- Nano 3 / Nano 4 parameter counts not addressed.
- Should be filed as "per Xiao et al. 2026, citing Google sources" — not declarative.

### Mali "better hardware, worse software" pattern

| GPU | Theoretical FP16 (GFLOPS) | Memory BW (GB/s actual) | ALU % (prefill) | LLM prefill rank |
|---|---|---|---|---|
| Mali-G720 Immortalis MP12 | **6456** (highest) | 23.7 (actual) / 77 (theo max) | **2.80%** (worst) | Last |
| Adreno 750 | 4314 | 34.13 | 19.20% | 2nd best |
| Apple M1 | (undisclosed) | 18.67 | **92.00%** (best) | Best |
| Adreno 730 | 3086 | (lower) | (lower) | 3rd |
| Mali-G78 MP22 | 2065 | 26 | (low) | Worst |

**Mali-G720 has highest theoretical compute but worst LLM prefill performance** due to ALU underutilization. Suggests generic OpenCL kernel implementations are mismatched with Mali architecture.

**Apple M1 GPU = 8× speedup over Adreno 750 in ALU utilization.**

Qualcomm's optimized MLC LLM fork demonstrates that careful data layout (32×16 tiles, contiguous addresses) achieves **6× prefill improvement on Adreno** over generic MLC LLM. **Software-hardware alignment is the dominant factor.**

### Hybrid CPU+GPU within-device inference (paper's headline architectural recommendation)

> "Hybrid execution, such as performing prefill with the GPU and decoding with the CPU, is an effective strategy."

Rationale:
- **Prefill is compute-bound** → GPU's parallel compute wins
- **Decode is memory-bound** → GPU's memory bandwidth doesn't help much; CPU access patterns more efficient

**This is a different "hybrid" from the wiki's existing on-device + cloud hybrid:**

| | Within-device CPU+GPU hybrid (this paper) | On-device + cloud hybrid (Kakao Mobility) |
|---|---|---|
| Scope | Across local processors | Across networks |
| Trigger | Stage of inference (prefill vs decode) | Quality threshold |
| Models | Same model, different processors | Different models (Nano vs Gemini Flash) |
| Frameworks involved | llama.cpp / MLC LLM | Prompt API + Firebase AI |

Concept-page candidate; recommend **flag, don't file yet** (1 substantive sourcing). Same precedent as I/O 2025's hybrid AI cloud-fallback pattern.

### Instruction acceleration (smmla / sdot Armv8.7+)

Recompiled llama.cpp with armv8.7 flag enabling INT8 matrix multiplication instructions:

| Model | Quant | Device | Speedup |
|---|---|---|---|
| Llama2-7B | Q4_0 | SD8G3 | **6.8×** prefill (8.3 → 56.5 tok/s) |
| Llama2-7B | Q4_K_M | SD8G3 | 2× prefill |
| Gemma3-1B | Q4_0 | SD8G3 | 5.9× prefill (79 → 463 tok/s) |
| Gemma3-1B | Q4_K_M | SD8G3 | 1.5× prefill |

**Q4_0 vs Q4_K_M:** Q4_0 optimizes weight layout by rearranging weights in blocks — eliminates pseudo-scalar operations, fully leverages parallel capabilities of specialized instructions. **Q4_0 is specifically designed to align with INT8 instruction acceleration; Q4_K_M is the better default for non-accelerated paths.**

### DVFS and thermal data

- **Snapdragon 8 Gen 3 prime core frequency drops ~50% by inference round 9** under sustained load.
- **Snapdragon DVFS more aggressive than Kirin** — comparison of two Huawei tablets with same Cortex-A77 cores: Snapdragon 870 keeps prime frequency lower than Kirin 9000E.
- **Apple GPU DVFS more conservative than Adreno** — Apple GPU performance degrades earlier than Adreno under sustained workload.
- **Sustained inference: 34°C → 42°C** over 1000 sec (long-prompt tests).
- **Higher starting temp (35°C+) reduces throughput** vs cool state (<30°C).

### HarmonyOS mmap cold-start bug

- **Huawei Kirin devices: 20+ second cold-start mmap times** (vs 1.2s warm).
- Specific to mmap function in Harmony OS — not the underlying UFS load.
- Other devices: ~9-10× warm-up speedup; Apple unified memory architecture wins for GPU cold start.
- **First sourced HarmonyOS-specific on-device LLM bug.**

### Concurrent execution penalties

- Background music (CPU < 10%): minor (< 5% prefill, ~10% decode at 8 threads)
- **YOLOv11n object detection + LLM at 8 threads: prefill drops ~60%, decode collapses > 90%** — memory bandwidth contention is the killer
- **Battery temperature 28°C → 47°C in 5 inference runs** with YOLO; severe thermal throttling

### Energy efficiency data (Llama2-7B, Xiaomi Pad 6 Pro, 6 threads)

| Mode | Prefill (mAh/token) | Decode (mAh/token) |
|---|---|---|
| CPU naive | 0.106 | 0.143 |
| CPU + Instruction Acceleration | 0.038 (-64%) | 0.117 (-18%) |
| GPU | **0.013 (-88%)** | 0.058 (-60%) |

**GPU 88% lower energy than CPU prefill; INT8 instruction acceleration cuts CPU energy 64%.** Reinforces hybrid CPU+GPU recommendation from energy-efficiency angle.

### Wiki-new framework / technique first sourcings

- **mnn-llm** — Alibaba's mobile LLM inference framework at `github.com/alibaba/MNN`.
- **TVM (Apache TVM)** — ML compiler that MLC LLM is built on. First wiki sourcing.
- **GGUF format** — llama.cpp's binary model serialization format.
- **K-quant** — group-quantization method (16×8 blocks, min-max per block). Llama.cpp's quant scheme family.
- **Q4_0 vs Q4_K_M** — distinct K-quant variants; Q4_0 specifically INT8-instruction-aligned.
- **AWQ (Activation-aware Weight Quantization)** — referenced. (Adjacent to NF4 / GPTQ scope items in CLAUDE.md.)
- **OdesseyLLM** — weight-activation co-quantization research system.
- **MQA (Multi-Query Attention)** — Shazeer 2019, fast transformer decoding.
- **FlashAttention** — Dao et al. NeurIPS 2022, IO-aware attention.

### ARM ISA evolution first sourcings

- **smmla** — Arm INT8 matrix multiplication instruction (Armv8.7+).
- **sdot** — Arm INT8 dot product instruction.
- **SVE / SVE2** — Scalable Vector Extension (Armv9), longer computation vectors.
- **SME (Scalable Matrix Extension)** — Arm matrix-multiplication-specific instructions.

### Mobile chip first sourcings

- **Snapdragon 8+ Gen 1** (Cortex-X2 + Adreno 730) — fills wiki Snapdragon lineage gap.
- **Snapdragon 870** (Cortex-A77 + Adreno 650) — older Qualcomm SoC.
- **Snapdragon 8 Gen 3 detailed CPU config** — wiki had SD8G3 from Yin et al., this adds the exact CPU configuration.
- **Dimensity 9300 detailed CPU** — All-Big-Core architecture (NO efficiency cores).
- **Kirin 9000E** + **Kirin 985** — fills Kirin lineage gap (wiki had Kirin 970 from Ignatov 2018).
- **Apple M1 in iPad Pro** — first wiki sourcing of Apple silicon LLM benchmarks.

### Adjacent system services context

Paper opens by citing:

- **Apple Intelligence** [1] — Apple's iOS 18+ on-device LLM system service.
- **Copilot+ PC** [2] — Microsoft's NPU-accelerated LLM PC platform (May 2024).

**First wiki sourcing of both as peers of AICore in the LLMaaS landscape.** Contextualizes AICore as one of multiple LLMaaS implementations — the paradigm (per Yin et al. 2024) is OS-neutral.

## Notable details

- **Paper's v1 was Oct 2024; v5 is Feb 9, 2026** — the paper has been updated through 5 revisions across ~16 months. Final version benchmarks Llama 3.2 (Sept 2024), Qwen3 (May 2025), Gemma 3 (2025) — models that didn't exist at v1.
- **Citation chain to wiki's most recent ingest:** Reference [9] is Yin et al. 2024 LLMaaS paper. Direct connection — Xiao et al. position their work as filling the gap Yin et al. identified ("LLMs differ significantly from traditional mobile applications in terms of computational complexity and memory demands [9]").
- **Cites Ignatov et al. 2019 follow-up paper** (arxiv reference [45], "AI Benchmark: All About Deep Learning on Smartphones in 2019") — wiki has the 2018 v2 version (Ignatov et al. 2018). The 2019 follow-up is a separate paper, not yet in wiki.
- **Qualcomm's optimized MLC LLM cited:** Qualcomm Feb 2025 blog "Harnessing Qualcomm Adreno GPU for Generative AI: Open-source Approach." First sourced concrete vendor-side optimization on top of MLC LLM.
- **NPU NOT evaluated in this paper** — paper explicitly notes vendor NPU SDKs are closed-source; no NPU benchmarks. Despite Qualcomm and MediaTek both claiming NPU LLM acceleration (Snapdragon 8 Gen 3 NPU 20 tok/s per Yin et al.; MediaTek Dimensity 9300+ Llama 2 GenAI), paper says "both solutions remain closed-source and have yet to be validated through real-world applications."
- **HuggingFace model versions specified:** `meta-llama/Llama-3.2-1B-Instruct`, `meta-llama/Llama-3.2-3B-Instruct`, `meta-llama/Llama-2-7b-chat-hf`, `Qwen/Qwen3-1.7B`, `Qwen/Qwen3-4B-Instruct-2507`, `google/gemma-3-1b-it`. First wiki sourcing of HuggingFace model paths for on-device LLMs.
- **Linear scaling of computational overhead:** Across all tested devices, throughput ratios mirror model size ratios within the same family. E.g., Qwen3-4B prefill is 0.3-0.5× Qwen3-1B prefill on the same device.

## Contradictions / agreements with other sources

- **Strengthens [Gemini Nano entity](../entities/gemini-nano.md)** with first sourced parameter counts (1.8B / 3.25B). Resolves a long-standing wiki open question.
- **Cross-corroborates [Yin et al. 2024 LLMaaS paper](2024-03-18-yin-llmaas-paper.md)** for Snapdragon 8 Gen 3 LLM throughput (Yin: ~7 tok/s decode for Llama2-7B 4-bit on MI14; Xiao: 7.5 tok/s decode for Llama2-7B Q4 on Xiaomi 14 Pro / SD8G3). Independent confirmation.
- **Agrees with [Gherasim & García Sánchez Nov 2025 paper](2025-11-17-gherasim-android-hw-optimization-paper.md)** on the importance of software-hardware alignment for mobile inference. Gherasim covered classical ML on Snapdragon 8 Gen 2; Xiao covers LLMs on broader cross-vendor SoCs. Same finding generalizes: theoretical hardware capacity is heavily underutilized by generic implementations.
- **Cross-corroborates [AI-Benchmark.com (May 2026)](2026-05-03-ai-benchmark-com.md)** on the cross-vendor mobile chip performance landscape. AI-Benchmark covers vision workloads + many SoC SKUs without exposing methodology; Xiao covers LLMs + 7 specific SoCs with exposed methodology. Complementary perspectives.
- **No direct contradictions** with any current wiki claim.
- **Adjacent to [LLMaaS concept](../concepts/llmaas.md):** Paper does not extend LLMaaS theoretical framing, but extensively benchmarks the per-app LLM deployment path (the "non-LLMaaS" path on Android — apps shipping their own LLMs via llama.cpp / MLC LLM). Sharpens the empirical case for why LLMaaS matters: a developer shipping their own LLM via llama.cpp gets 2-4 tok/s decode on most Android phones (Armv8-A); LLMaaS via AICore + Nano gets 11 tok/s decode on Pixel 9 Pro. The shared-LLM efficiency thesis holds empirically.

## Pages updated

- [Gemini Nano](../entities/gemini-nano.md) — major: **first sourced parameter counts (1.8B Nano 1 / 3.25B Nano 2 per Xiao et al., citing Google sources)**; cross-vendor LLM throughput context; HuggingFace model paths sourced; many adjacent first sourcings (Llama 3.2 / Qwen3 / Phi-3 / Mistral models).
- [LiteRT](../entities/litert.md) — major: expand "Adjacent LLM-serving framework ecosystem" section with mnn-llm + TVM + GGUF + K-quant + AWQ + OdesseyLLM + MQA + FlashAttention; concrete cross-vendor LLM benchmark numbers (Snapdragon vs MediaTek vs HiSilicon vs Apple) as adjacent context to the LiteRT path; Qualcomm optimized MLC LLM fork sourced.

## Inline mentions per no-stubs

- Jie Xiao, Qianyi Huang, Xu Chen, Chen Tian (paper authors)
- Sun Yat-Sen University, Nanjing University (institutions)
- llama.cpp framework (deeper depth than prior wiki sourcing)
- MLC LLM framework (deeper depth)
- mnn-llm (Alibaba)
- TVM (Apache TVM ML compiler)
- GGUF binary format
- K-quant family + Q3_K_M / Q4_0 / Q4_K_M / Q5_K_M / Q6_K / Q8_0
- AWQ, OdesseyLLM, MQA, FlashAttention quantization / attention techniques
- Llama 3.2 family, Qwen3 family, Mistral-7B, Phi-3 mini / Phi-3 small (wiki-new model families)
- Snapdragon 8+ Gen 1, Snapdragon 870, Kirin 9000E, Kirin 985 (chip first sourcings)
- Adreno 750 / 730 / 650, Mali-G720 Immortalis MP12 / G78 MP22 / G77 MP8 (GPU first sourcings)
- Apple M1 (in iPad Pro context — laptop-grade silicon caveat)
- Apple Intelligence, Copilot+ PC (LLMaaS peers of AICore)
- Snapdragon Profiler, Arm Streamline, Xcode (as profilers), Perfetto, ADB, clpeak (tools)
- smmla, sdot, SVE, SVE2, SME (ARM ISA)
- HarmonyOS (with the mmap cold-start bug noted)
- Hybrid CPU+GPU within-device inference (concept-page candidate, flag-don't-file)

## Quotes (verbatim, short)

- **Gemini Nano sizes:** "Google's Gemini Nano, specifically designed for mobile devices, comes in 1.8B and 3.25B sizes, which have been integrated into Pixel 8 Pro and can perform text summarization and provide intelligent responses locally."
- **Hybrid recommendation:** "Hybrid execution, such as performing prefill with the GPU and decoding with the CPU, is an effective strategy."
- **Software-hardware alignment finding:** "The current implementation does not fully explore the potential of most mobile processors. It only utilizes 5%–20% of the arithmetic units on mobile GPUs in the prefill stage."
- **NPU validation gap:** "Both solutions [Qualcomm Snapdragon 8 Gen3 NPU + MediaTek Dimensity 9300 plus APU for Llama 2] remain closed-source and have yet to be validated through real-world applications."
- **System-service framing:** "Several companies have begun integrating LLMs as system services (e.g., Apple Intelligence, Copilot+ PC), where these models assist users in organizing daily routines, summarizing emails and messages, and even generating automated replies."
