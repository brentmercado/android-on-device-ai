---
title: LiteRT
type: entity
created: 2026-05-01
updated: 2026-05-03
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-05-01-android-developer-ai-landing.md, sources/2026-04-21-litert-overview.md, sources/2025-12-24-litert-android.md, sources/2026-04-29-android-developer-ai-custom.md, sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2026-05-02-github-litert-repo.md, sources/2026-03-31-mediapipe-llm-inference.md, sources/2026-05-02-github-google-ai-edge-org.md, sources/2024-05-io-google-ai-edge-session.md, sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2026-05-03-mlperf-inference-mobile.md, sources/2026-05-03-mlperf-mobile-working-group.md, sources/2026-05-03-github-mlcommons-mobile-open.md, sources/2026-04-01-mlperf-inference-v6-results.md, sources/2025-09-09-mlperf-inference-v5-1-results.md, sources/2026-05-03-ai-benchmark-com.md, sources/2018-10-15-ai-benchmark-paper.md, sources/2025-11-17-gherasim-android-hw-optimization-paper.md, sources/2024-03-18-yin-llmaas-paper.md, sources/2026-02-09-xiao-mobile-llm-perf-paper.md, sources/2026-04-02-google-blog-gemma-4.md]
tags: [google, google-ai-edge, runtime, litert, tflite, ml-drift, qualcomm, mediatek, google-play-services, apache-2-0]
aliases: [TensorFlow Lite, TFLite, Lite Runtime]
---

# LiteRT

The runtime layer of [Google AI Edge](./google-ai-edge.md). Executes ML models on CPU, GPU, or NPU across mobile, web, IoT, and desktop platforms. **Original launch year: 2017** (as TensorFlow Lite, per the [Google I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md)). **Stack scale (May 2024, TFLite-era):** 100,000+ Android apps, 2.7B devices, 1T+ daily interpreter invocations. Per the [LiteRT overview](../sources/2026-04-21-litert-overview.md): "LiteRT is Google's on-device framework for high-performance ML & GenAI deployment on edge platforms, using efficient conversion, runtime, and optimization." On Android specifically, positioned as the **"more control / your own ML models" tier** beneath [ML Kit](./ml-kit.md). See ["Custom models with LiteRT"](https://developer.android.com/ai/custom) on the [Android dev AI landing page](../sources/2026-05-01-android-developer-ai-landing.md).

> **Naming:** LiteRT stands for **"Lite Runtime."** The name was announced on **2024-09-04** (per the [canonical Google Developers Blog post](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md), authored by the "Google AI Edge team"). Per the announcement: the new name "reflects the legacy of TensorFlow Lite, a pioneering 'lite', on-device runtime, plus Google's commitment to supporting today's thriving multi-framework ecosystem." Older documentation, third-party tutorials, and codebases still use "TensorFlow Lite" or "TFLite." The legacy `Interpreter` API is kept "for backward compatibility"; the new `CompiledModel` API is the recommended path going forward.

## Migration from TensorFlow Lite

Per the [Sep 2024 rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md), migration is **package-update-only**:

| Scenario | Action |
|---|---|
| Apps using packaged dependencies (Maven, PyPi, Cocoapods) | "Update any dependencies to use the new LiteRT" |
| Apps using LiteRT via Google Play Services | "no change is necessary at this time" |
| Apps building from source | Continue from the TensorFlow repo until "code has been fully moved to the new LiteRT repo later this year" (i.e. by end of 2024) |

Code-level guarantee: **"Aside from package names, you won't have to change any code you've written for now."** File format guarantee: **"No changes are being made to the .tflite file extension or format."**

This is the explicit migration story for Android/iOS apps that were on TensorFlow Lite at the time of the rename.

## PyTorch conversion tool

**Timeline:**

- **2024-05 (Google I/O 2024):** **`ai-edge-torch` launched as public beta.** Per the [Google I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Cormac Brick: "PyTorch support for TFLite is publicly available today in beta. And it's also on GitHub at AI Edge Torch." Full support promised "later this year" (2024). **70+ popular PyTorch models tested at launch.** Built on PyTorch native features:
  - **Torch Export** — "consistent way to export models." First wiki sourcing.
  - **PT to E** — "for quantization." First wiki sourcing.
  - **Core A10** — "for operator expression in PyTorch." First wiki sourcing.

  Replaces the prior multi-step community paths (PyTorch → ONNX → TensorFlow → TFLite). Co-launched with the Qualcomm QNN TFLite delegate (which "supports most models in our PyTorch test set").

- **2024-05 (Google I/O 2024):** **AI Edge Torch Generative API launched as initial alpha.** Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md): "Today, we're releasing an initial alpha version of this." Performance benchmark: **"within 10% of a handwritten C++ implementation."** CPU + PyTorch only at launch; "GPU quantization, MPU support coming along later this year, as well as an equivalent API for Jax." Output models compatible with both MediaPipe LLM Inference (high-level) and TFLite runtime (low-level). TinyLlama used in the I/O 2024 demo for paraphrasing.

- **2024-09-04 (LiteRT rename):** `ai-edge-torch` re-mentioned in the [rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) — consistent with the May 2024 launch.

- **2026-03-31:** characterized as "stable" (vs `litert-torch` "early development") per [MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md). At this point ~22 months into production maturity.

- **2026-05-02:** `ai-edge-torch` not visible in the [google-ai-edge org page](../sources/2026-05-02-github-google-ai-edge-org.md)'s 10 visible repos (org has 12 total) — re-opened question on whether the tool was renamed/merged or lives elsewhere. See `litert-torch` discussion in the Tooling section below.

The repo `github.com/google-ai-edge/litert-torch` (the Apr 2026 LiteRT overview links to this) is the wiki's currently-best-evidence canonical home for the PyTorch conversion tool, though the historical `ai-edge-torch` URL has not been declaratively retired.

## Jax authoring framework support

Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Jax has been Google-internal heavy use throughout: "All of the generative models that you've heard about today and yesterday, like Gemini and Gemma, are trained in Jax. And we also use Jax for lots and lots of on-device use cases internally." Public Jax support for TFLite was refreshed at I/O 2024 with updated documentation: "We've updated support and documentation to make this path easier for the wider community to bring Jax models on device." Code is "a few lines" — `jax_module(...)` then export to TFLite file.

## CPU acceleration via XNNPACK

Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), **XNNPACK** is Google's "highly optimized library for CPU" used as TFLite/LiteRT's CPU acceleration backend. **First sourced concrete speedup metric:** Aaron's Model Explorer demo showed MobileNetV3 inference dropping from ~20ms to ~2ms (~10× speedup) when XNNPACK is enabled. The hardware acceleration matrix already lists XNNPACK across all platforms; this transcript adds the per-model speedup data.

## Production use cases (May 2024, sourced)

Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md):

- **Google Photos photo unblur** — uses MediaPipe + TensorFlow Lite, "entire feature runs on device, taking advantage of GPU and TPU accelerators where available."
- **YouTube Shorts effects** — running on device.
- **Shopify** (early-access partner) — **on-device background removal for product images** in the Shopify app, using PyTorch via TFLite. **First sourced shipping production use of the PyTorch path.** Mustafa named as Shopify partner contact.
- **Niantic, Adobe** — also early-access partners, specific use cases not detailed.

## Android Gradle artifact

Per the [LiteRT for Android page](../sources/2025-12-24-litert-android.md):

```gradle
dependencies {
    implementation 'com.google.ai.edge.litert:litert:2.1.0'
}
```

- **Artifact:** `com.google.ai.edge.litert:litert`
- **Latest version:** `2.1.0` (released 2025-12-19)
- **NDK requirement:** r26a for all versions

### Android version history

| LiteRT version | Min Android SDK | Released | Status |
|---|---|---|---|
| **v2.1.4** | 23 (Android 6 Marshmallow, presumed unchanged from v2.1.0) | 2026-04-13 | **Latest 2.x** (per [GitHub repo](../sources/2026-05-02-github-litert-repo.md)) |
| v2.1.0 | 23 | (in 2025) | First v2.1.x release |
| v2.0.3 | 26 (Android 8 Oreo) | — | Legacy 2.x |
| **v1.4.1** | 21 (Android 5 Lollipop) | — | Latest 1.x |

**Two parallel maintained branches.** v2.x is the new development line; v1.x is kept for broader OS coverage (back to Android 5). The v2.1.x line has been actively patched — v2.1.0 → v2.1.4 is 4 point releases over ~4 months. Earlier versions: v2.1.0 lowered the v2.x min SDK from 26 (in v2.0.3) to 23.

### Repository

- **GitHub:** `github.com/google-ai-edge/LiteRT` ([source](../sources/2026-05-02-github-litert-repo.md)).
- **License:** Apache-2.0.
- **Languages:** C++ (71.2%), MLIR (7.5%), HTML (5.5%), Python (4.6%), Starlark (4.0%), C (2.0%).
- **Build:** Bazel primary; CMake secondary; Docker container available.
- **Repo metrics at fetch (2026-05-02):** 2.3k stars, 294 forks, 4,650 commits on main, 85 open issues, 1.6k open PRs.
- **Source-tree note:** `litert/` (new code) and `tflite/` (legacy code) **directories coexist** in the repo — concrete evidence of the [Sep 2024 rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md)'s "code unchanged for backward compatibility" guarantee. Apps using the legacy `Interpreter` API still resolve to code under `tflite/`; new apps use `litert/`.

### Distribution mechanism on Android

Per the [Android dev /ai/custom page](../sources/2026-04-29-android-developer-ai-custom.md):

> "Use Google Play services to access the LiteRT runtime and delegates. This ensures use of the latest stable versions while minimizing impact to your app's binary size."

**LiteRT runtime + delegates ship via Google Play services on Android**, not statically linked into the app's APK. Implications:

- The `com.google.ai.edge.litert:litert:2.1.0` Gradle artifact is presumably a **thin facade** that calls into Play services for the actual runtime/delegate code.
- Apps don't bundle the LiteRT `.so` libraries themselves — explicit binary-size motivation in the source.
- LiteRT runtime updates ship via Play services, decoupled from app updates.
- Hardware-accelerator delegates (GPU, NPU) also distribute via Play services.

This is a parallel architectural pattern to the [AICore](./aicore.md) distribution model — both are runtime components delivered through Play-services-style channels rather than statically linked. The AICore distribution-mechanism reconciliation (still leaning hypothesis B Mainline-style) gains plausibility from this confirmed LiteRT pattern.

### Acceleration Service API

Per the [/ai/custom page](../sources/2026-04-29-android-developer-ai-custom.md):

> "The Acceleration Service API lets you to safely pick the optimal hardware acceleration configuration at runtime without having to worry about the underlying device hardware and drivers."

Doc: `ai.google.dev/edge/lite/android/acceleration_service` (not yet ingested). This is the API surface for the "automated accelerator selection" mode the [LiteRT overview](../sources/2026-04-21-litert-overview.md) referenced. Distinct from the explicit-delegate-creation mode where developers select an accelerator themselves.

### URL pattern asymmetry

LiteRT documentation lives under two URL patterns on `ai.google.dev`:

- **`ai.google.dev/edge/litert/...`** — post-rename pattern (e.g., `/edge/litert/overview`, `/edge/litert/android`).
- **`ai.google.dev/edge/lite/...`** — older pattern (e.g., `/edge/lite/android`, `/edge/lite/android/play_services`, `/edge/lite/android/acceleration_service`).

Both coexist. The `lite` paths likely shadow / redirect to the `litert` paths post-rename, but some (Acceleration Service) are linked from the Android dev page using the `lite` URL. Worth checking if these are distinct content or aliases.

## LiteRT Next (forthcoming framework)

Per the [Gherasim & García Sánchez 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md), Google has a planned next iteration of LiteRT named **LiteRT Next**, with focus on "native support for accelerator offloading of model operations." As of Nov 2025, the LiteRT Next API was already real (paper used it for CPU+GPU workloads via LiteRT 2.0.2). API change implies migration friction for apps using current LiteRT.

## Quantization scheme catalog (per Nov 2025)

Per the [Gherasim & García Sánchez 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md), LiteRT supports 7 named quantization schemes:

| Scheme | I/O | Operation | Activation | Weight |
|---|---|---|---|---|
| float32 | FP32 | FP32 | FP32 | FP32 |
| float16 | FP32 | FP32 | FP32 | FP16 |
| int_quant | FP32 | INT8 | INT8 | INT8 |
| int_quant_int16_act | FP32 | INT8 | INT16 | INT16 |
| full_int_quant | INT8 | INT8 | INT8 | INT8 |
| full_int_quant_int16_act | INT16 | INT8 | INT16 | INT16 |
| dynamic_range_quant (DYN) | FP32 | Mixed | FP32 | Mixed |

**LiteRT lacks optimized INT16 kernels** — INT16 operations exist in the Tensor class but have no optimized implementations per LiteRT documentation. Practical implication: INT16 quantization runs dramatically slower than INT8 on all device types tested (Snapdragon 8 Gen 2: ~800ms+ for ResNet18 INT16 vs ~5-23ms for FP16/INT8).

## Known LiteRT version-specific issues

Per the [Gherasim & García Sánchez 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md):

- **LiteRT 2.0.2 NPU pipeline broken** (as of Nov 2025) — references `google-ai-edge/LiteRT` issue 3360. Authors had to use LiteRT 1.4.0 for NPU workloads while using 2.0.2 (with LiteRT Next API) for CPU+GPU. Concrete production-friction data point.

## Framework conversion accuracy loss

Per the [Gherasim & García Sánchez 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md), **PyTorch → LiteRT conversion alone introduces accuracy loss before any quantization**:

| Model | Top-1 accuracy lost (PyTorch → LiteRT) |
|---|---|
| ResNet18 | 0.95% |
| ResNet34 | 0.83% |
| ResNet50 | 1.77% |
| ResNet101 | 1.16% |
| ResNet152 | 0.98% |

Plus ~0.2-0.4 mAP loss on YOLO11. Attributed to "discrepancies in the inner workings and operation implementations across the frameworks." **Important wiki caveat:** prior framing of "INT8 quantization accuracy loss" in the wiki includes BOTH the format conversion AND the quantization itself. Conversion alone accounts for ~1% of typical accuracy losses.

## Conversion pipeline alternatives

- **Google's official path:** `ai_edge_torch` package (PyTorch → TFLite directly). Per the [Nov 2025 paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md), still "in early development and lacks broad model support" as of Nov 2025 — corroborates wiki's open question on `ai_edge_torch` vs `litert-torch` status.
- **Community alternative:** Katsuya Hyodo's **`onnx2tf` package** as PyTorch → ONNX → TFLite intermediate path. First wiki sourcing; preferred by some academic users due to broader model support.

## Adjacent LLM-serving framework ecosystem (sourced)

LiteRT/LiteRT-LM is one of several frameworks for on-device or shared LLM serving. The broader research-and-deployment-side ecosystem (sourced across Yin et al. 2024 + Xiao et al. 2026):

### Research / community LLM inference frameworks

- **llama.cpp** (Gerganov, `github.com/ggerganov/llama.cpp`) — community-standard pure-C LLM inference for LLaMA-family models on-device. Uses **GGUF** binary format for serialized weights. Supports CPU primarily, with some GPU paths (Snapdragon, Apple). **Wiki's most-detailed framework sourcing outside Google's own runtimes** (per [Xiao et al. 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md)).
- **MLC LLM** (`github.com/mlc-ai/mlc-llm`) — high-performance LLM deployment engine built on the **Apache TVM** machine learning compiler. Targets mobile GPUs via OpenCL on Android (and native paths on iOS). TVM auto-generates and optimizes operators per model + backend. **Qualcomm maintains an optimized fork** of MLC LLM with custom Adreno data layouts (32×16 tiles, contiguous addresses) achieving **6× prefill improvement** over generic MLC LLM (per Qualcomm Feb 2025 blog "Harnessing Qualcomm Adreno GPU for Generative AI").
- **mllm** (`github.com/UbiquitousLearning/mllm`) — lightweight LLM framework for smartphone deployments. Used by Yin et al. 2024 for MI14 / Snapdragon 8 Gen 3 LLM testing.
- **mnn-llm** (Alibaba, `github.com/alibaba/MNN`) — Alibaba's mobile LLM inference framework. CPU-optimized.
- **vLLM** (Kwon et al., SOSP 2023) — state-of-the-art datacenter LLM serving with **PagedAttention** chunk-based KV cache management.
- **LMDeploy** — LLM inference framework with INT8 KV cache quantization.
- **PowerInfer**, **LLMCad** — additional research/community LLM-serving systems.

### Quantization and attention techniques (research-side)

- **GPTQ** (Frantar et al. 2023) — post-training weight-only quantization for LLMs.
- **SmoothQuant** (Xiao et al. 2023) — state-of-the-art LLM activation quantization.
- **AWQ (Activation-aware Weight Quantization)** (Lin et al. 2023) — alternative to GPTQ.
- **K-quant** (Gerganov, llama.cpp) — group-quantization method dividing weight matrix into 16×8 blocks; min-max quantization within each block. **K-quant variants:** Q3_K_M / Q4_0 / Q4_K_M / Q5_K_M / Q6_K / Q8_0 / F16. **Q4_0 is specifically optimized for INT8 instruction acceleration via weight rearrangement** (per Xiao et al. 2026).
- **OdesseyLLM** (Li et al. 2023) — weight-activation co-quantization research system.
- **MQA (Multi-Query Attention)** (Shazeer 2019) — fast transformer decoding via shared key/value heads.
- **FlashAttention** (Dao et al., NeurIPS 2022) — IO-aware attention with GPU memory hierarchy optimization.
- **1-bit BitNet b1.58** — referenced in Yin et al. 2024.

These sit adjacent to LiteRT/LiteRT-LM in the per-app LLM deployment path on Android (vs the [AICore](./aicore.md) + [LLMaaS](../concepts/llmaas.md) path for Google's platform-managed Gemini Nano).

### Broader Gemma 4 framework ecosystem (Apr 2 2026 Google Blog)

Per the [Apr 2 2026 Google Blog Gemma 4 announcement](../sources/2026-04-02-google-blog-gemma-4.md), Gemma 4 ships with **~17 frameworks** of compatibility — wiki's broadest framework support sourcing in a single source. LiteRT-LM is one of these; the rest are wiki-new first sourcings:

| Framework | Vendor / Org | Wiki context |
|---|---|---|
| **LiteRT-LM** | Google | Wiki-canonical |
| **vLLM** | UC Berkeley + community | Already in wiki (Yin et al. 2024) |
| **llama.cpp** | Gerganov + community | Already in wiki (Xiao et al. 2026) |
| **mllm** | UbiquitousLearning | Already in wiki (Yin et al. 2024) |
| **mnn-llm** | Alibaba | Already in wiki (Xiao et al. 2026) |
| **Transformers** | HuggingFace | First sourcing |
| **TRL** (Transformer Reinforcement Learning) | HuggingFace | First sourcing |
| **Transformers.js** | HuggingFace | First sourcing |
| **Candle** (Rust ML) | HuggingFace | First sourcing |
| **MLX** | Apple | First sourcing |
| **NVIDIA NIM** | NVIDIA | First sourcing |
| **NVIDIA NeMo** | NVIDIA | First sourcing |
| **LM Studio** | Community | First sourcing |
| **Unsloth** | Community | First sourcing |
| **SGLang** | Community | First sourcing |
| **Cactus** | Community | First sourcing |
| **Baseten** | Baseten | First sourcing |
| **MaxText** (JAX) | Google | First sourcing |
| **Tunix** (JAX) | Google | First sourcing |
| **Keras** | Google / community | Already mentioned in wiki |

LiteRT-LM is positioned alongside this broader ecosystem as Google's on-device runtime for Gemma 4 deployment. The framework breadth implies app developers have many alternatives to LiteRT-LM for Gemma 4 on-device deployment — LiteRT-LM's competitive position is via Google's hardware integration (Pixel Tensor TPU + Qualcomm/MediaTek delegates) rather than framework exclusivity.

### Gemma 4 hardware vendor support (Apr 2 2026 Google Blog)

Per [Apr 2 2026 Google Blog](../sources/2026-04-02-google-blog-gemma-4.md), Gemma 4 hardware partners go beyond the Apr 2 Android Developers Blog vendor list (Google + MediaTek + Qualcomm):

- **NVIDIA Jetson Orin Nano** — edge (also mentioned in Yin et al. 2024 + Xiao et al. 2026 as test devices)
- **NVIDIA Blackwell GPUs** — datacenter (first wiki sourcing of Blackwell)
- **NVIDIA NIM** — deployment runtime (first wiki sourcing)
- **AMD ROCm™ stack** — datacenter (**first wiki sourcing of AMD AI compute path**)
- **Google Trillium TPU** — datacenter (first wiki sourcing of datacenter TPU SKU)
- **Google Ironwood TPU** — datacenter (first wiki sourcing of datacenter TPU SKU)
- **Raspberry Pi** — edge (already mentioned in wiki LiteRT GitHub repo as "coming-soon NPU vendor")

**Wiki implication:** AMD path is first sourced (wiki had no AMD before). Datacenter TPU SKUs (Trillium / Ironwood) first sourced — these are the cloud counterparts to Pixel's Tensor G-series TPU. Whether LiteRT specifically supports any of these (vs Gemma 4 being deployable via other frameworks on these vendors) is not directly sourced — LiteRT's Hardware Acceleration Matrix above remains the canonical wiki view of LiteRT-specific vendor support.

### Cross-vendor LLM throughput on the per-app path (Xiao et al. 2026)

Per [Xiao et al. Feb 2026](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md), wiki's most comprehensive cross-vendor on-device LLM benchmark — Llama2-7B 4-bit on llama.cpp CPU, 64-token prompt + 128-token generation:

| Device | Prefill tok/s | Decode tok/s |
|---|---|---|
| iPad Pro M1 | 20.2 | 10.3 |
| Vivo Pad 3 Pro (Dimensity 9300) | 13.2 | 9.3 |
| Xiaomi 14 Pro (Snapdragon 8 Gen 3) | 11.5 | 7.5 |
| Xiaomi Pad 6 Pro (SD8+G1) | 7.0 | 3.4 |
| Huawei Matepad 12.6 Pro (Kirin 9000E) | 6.9 | 4.5 |

**Wiki implications for LiteRT specifically:**

- **Independent confirmation of Snapdragon 8 Gen 3 LLM ballpark.** Xiao SD8G3 7.5 tok/s decode ≈ Yin et al. SD8G3 ~7 tok/s decode. Different teams, different test methodology, same number.
- **Mali "better hardware, worse software" finding generalizes.** Mali-G720 Immortalis MP12 in Dimensity 9300 has 1.5× theoretical FP16 throughput vs Adreno 750 (6456 vs 4314 GFLOPS) but achieves only ~3% ALU utilization on LLM prefill via generic MLC LLM OpenCL kernels. Adreno 750 hits ~20% ALU; Apple M1 GPU 92%. **Suggests LiteRT delegates to Mali NPUs face similar per-vendor optimization needs** — generic implementations leave most compute on the table.
- **Hybrid CPU+GPU within-device inference** as architectural pattern (paper's headline recommendation): GPU for prefill (compute-bound), CPU for decode (memory-bound). LiteRT's current `CompiledModel` API uses **one accelerator per model** (`Accelerator.CPU` / `Accelerator.GPU` / NPU); the cross-stage hybrid pattern would require either developer-orchestrated multi-runtime usage or new LiteRT API support. Concept-page candidate; flag, don't file yet.
- **HarmonyOS mmap cold-start bug** — Huawei Kirin devices show 20+ second cold-start mmap times (vs 1.2s warm). Specific to Harmony OS mmap function. **First sourced HarmonyOS-specific on-device inference bug** — relevant to any LiteRT/LiteRT-LM deployment on Huawei devices.

## API surface (Apr 2026)

LiteRT now exposes two APIs, per the [LiteRT overview](../sources/2026-04-21-litert-overview.md):

- **`CompiledModel`** — current recommended API. Accelerator-explicit configuration; supports the new delegate framework.
- **`Interpreter`** — legacy API, "formerly TensorFlow Lite," kept for backward compatibility. **In v2.1.0 the `Interpreter` API is CPU-only** (per the [Android page](../sources/2025-12-24-litert-android.md)). Hardware acceleration (GPU/NPU) requires migrating to `CompiledModel`.

### Kotlin example (`CompiledModel`)

```kotlin
val compiledModel = CompiledModel.create(
    "/path/to/mymodel.tflite",
    CompiledModel.Options(Accelerator.CPU))
val inputBuffers = compiledModel.createInputBuffers()
val outputBuffers = compiledModel.createOutputBuffers()
inputBuffers.get(0).writeFloat(input0)
compiledModel.run(inputBuffers, outputBuffers)
val output = outputBuffers.get(0).readFloat()
```

### C++ example (`CompiledModel`)

```cpp
LITERT_ASSIGN_OR_RETURN(auto compiled_model,
    CompiledModel::Create(env, "/path/to/mymodel.tflite", options));
LITERT_ASSIGN_OR_RETURN(auto input_buffers,
    compiled_model.CreateInputBuffers(signature_index));
LITERT_ABORT_IF_ERROR(compiled_model.Run(
    signature_index, input_buffers, output_buffers));
```

Migration guide for `Interpreter` → `CompiledModel`: `ai.google.dev/edge/litert/migration` (not yet ingested).

### C++ — GPU-targeted with zero-copy OpenGL interop

Per the [Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md):

```cpp
// 1. Create a compiled model targeting GPU.
auto compiled_model = CompiledModel::Create(env, "mymodel.tflite",
    kLiteRtHwAcceleratorGpu);

// 2. Create an input TensorBuffer that wraps the OpenGL buffer (i.e. from
//    image pre-processing) with zero-copy.
auto input_buffer = TensorBuffer::CreateFromGlBuffer(env, tensor_type,
    opengl_buffer);
std::vector<TensorBuffer> input_buffers{input_buffer};
auto output_buffers = compiled_model.CreateOutputBuffers();

// 3. Execute the model.
compiled_model.Run(inputs, outputs);

// 4. Access model output, i.e. AHardwareBuffer.
auto ahwb = output_buffer[0]->GetAhwb();
```

API surface elements:
- `kLiteRtHwAcceleratorGpu` — accelerator-target enum constant for GPU.
- `TensorBuffer::CreateFromGlBuffer(env, type, gl_buffer)` — zero-copy interop with OpenGL buffers.
- `output_buffer[0]->GetAhwb()` — AHardwareBuffer access on Android.

## Model formats

LiteRT supports two output formats per the [overview page](../sources/2026-04-21-litert-overview.md):

- **`.tflite`** — classical ML.
- **`.litertlm`** — Generative AI models. See [LiteRT-LM](./litert-lm.md) for the GenAI specialization.

## Authoring frameworks (Apr 2026)

Per the [LiteRT overview](../sources/2026-04-21-litert-overview.md):

- **PyTorch** (Hugging Face, Torchvision)
- **TensorFlow** (Kaggle, Hugging Face)
- **JAX** (Hugging Face models)

> **Keras framing evolved over time:** the [Sep 2024 rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) listed Keras as a first-class authoring framework (alongside PyTorch, JAX, TensorFlow). The [Google AI Edge landing page](../sources/2026-05-01-google-ai-edge-landing.md) (May 2026) still lists "JAX, Keras, PyTorch, TensorFlow." The dedicated [LiteRT overview](../sources/2026-04-21-litert-overview.md) (Apr 2026) lists only PyTorch / TensorFlow / JAX — Keras absent. **Reading:** Keras was first-class at rename and was demoted/folded by Apr 2026, likely to flow through the TensorFlow path (`Keras → SavedModel → .tflite`). The exact demotion date is not pinpointed.

> **ONNX:** not mentioned in any source so far. The wiki should not assume ONNX is a first-class authoring path.

## Cross-platform support

| Platform | Languages / bindings |
|---|---|
| Android | C++, Kotlin |
| iOS / macOS | C++, Swift |
| Web | JavaScript (**LiteRT.js**) |
| Linux / Windows | C++, Python |
| Embedded / IoT | C++ |

> "LiteRT runs inferences completely on-device on Android, iOS, Web, IoT, and on desktop/laptop."

## Hardware acceleration matrix

Per the [LiteRT overview](../sources/2026-04-21-litert-overview.md):

| Platform | CPU | GPU | NPU |
|---|---|---|---|
| Android | XNNPACK | OpenGL, OpenCL | **MediaTek, Qualcomm** |
| iOS / macOS | XNNPACK | Metal, WebGPU | (Core ML delegate) |
| Web | XNNPACK | WebGPU | — |
| Linux | XNNPACK | WebGPU, OpenCL | **Qualcomm** |
| Windows | XNNPACK | WebGPU, OpenCL | — |
| IoT | XNNPACK | WebGPU | **Qualcomm** |

### Vendor NPU support

**Qualcomm QNN delegate launch event:** **2024-05 (Google I/O 2024)** — co-announced with PyTorch beta support. Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md): "Today, we're thrilled to co-announce Qualcomm's new TFLite delegate. A delegate is an add-on to TFLite that enables accelerated compute. And the Qualcomm delegate supports most models in our PyTorch test set and most TensorFlow and Jax models as well. And it's compatible also with leading Qualcomm silicon products that have been released in the last five years." **First sourced QNN delegate launch date and silicon coverage breadth (5-year backward compatibility at launch).**

Also at I/O 2024: **Qualcomm AI Hub** — "cloud service that lets you upload a model and then test it against a wide pool of Android devices." First wiki sourcing.

**Production-ready (per Jan 2026 production graduation):**
- **Qualcomm NPU** — dedicated docs at `/edge/litert/next/qualcomm`.
- **MediaTek NPU** — dedicated docs at `/edge/litert/next/mediatek`.

**Available via separate SDK:**
- **Google Tensor (Pixel)** — separate **Tensor ML SDK** with experimental access (separate T&C). Not a regular delegate.

**"Coming soon" (per [LiteRT repo](../sources/2026-05-02-github-litert-repo.md) NPU vendor matrix):**
- **Intel** — first wiki sourcing.
- **Broadcom** — first wiki sourcing.
- **Raspberry Pi** — first wiki sourcing.
- **Apple Neural Engine (ANE)** — first wiki sourcing.
- **Google Tensor** is also marked "coming soon" in the README, presumably referring to mainline LiteRT delegate integration (vs the current Tensor ML SDK experimental-access path).

**Not addressed:**
- **Samsung Exynos NPU** — not mentioned in any current source. Whether LiteRT supports Exynos NPU directly is an open question.

### GPU acceleration

> "Best-in-class GPU performance, powered by **ML Drift**, now supporting both ML and Generative AI models on GPUs." ([LiteRT overview](../sources/2026-04-21-litert-overview.md))

> "ML Drift, our next-generation GPU engine." ([Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md))

ML Drift is the named GPU acceleration backend. Backends supported: OpenCL, OpenGL, Metal, WebGPU. **Performance: 1.4× faster than TFLite GPU** per the Jan 2026 announcement.

### NPU acceleration

Per the [Jan 2026 production graduation post](../sources/2026-01-28-litert-universal-framework-blog.md), NPU integration for **MediaTek and Qualcomm** is production-ready (graduated from a Google I/O '25 preview on **2026-01-28**). Performance claims:

- NPU vs CPU: **up to 100× faster**.
- NPU vs GPU: **up to 10× faster**.
- Gemma 3 vs llama.cpp on NPU (decode): **3× faster**.

Async execution + zero-copy buffer interop: **up to 2× latency reduction**.

### Two parallel runtime paths

LiteRT delegates to vendor NPUs (Qualcomm, MediaTek) **directly via its own delegate framework** — separate from the [AICore](./aicore.md) path that hosts [Gemini Nano](./gemini-nano.md). The two stacks have different developer audiences:

- **LiteRT path:** developers shipping their own models (custom or open-weight). Direct vendor NPU integration via LiteRT delegates.
- **AICore path:** developers calling Google's flagship Gemini Nano via [GenAI APIs](./genai-apis.md). AICore manages the model and hardware acceleration.

## Position in the stacks

Cross-platform stack (Google AI Edge):

```
[MediaPipe Tasks]    high-level low-code APIs
       ↓
[MediaPipe Framework]  pipeline construction
       ↓
[LiteRT runtime]     this entity (CompiledModel API)
       ↓
[Hardware]           CPU / GPU / NPU
```

Android app-developer stack:

```
App
  ↓
[ML Kit GenAI APIs]   turnkey on-device GenAI (powered by Nano via AICore)
or
[ML Kit classical APIs] turnkey vision/text/etc.
or
[LiteRT directly]     custom models (this entity)
```

## Industry-standard benchmarking

LiteRT submissions presumably participate in **MLPerf Inference: Mobile** (v5.0 latest), the industry-standard cross-vendor mobile inference benchmark from MLCommons. Per the [May 2026 MLPerf Mobile page](../sources/2026-05-03-mlperf-inference-mobile.md):

- **9 benchmark workloads** in v5.0 — vision-heavy (MobileNetV4, MobileNetEdge TPU, DeepLabV3+, SSD-MobileNetV2, MobileDETs, MOSAIC, EDSR super resolution), one BERT-class language workload (Mobile-BERT), and one generative AI workload (Stable Diffusion 1.5 text-to-image).
- **No LLM benchmarks** in v5.0 — the wiki's existing per-vendor LLM throughput numbers are vendor-controlled, not neutral cross-vendor.
- **Quality-target methodology:** "X% of FP32" — first sourced quantization-quality methodology in the wiki (e.g., Mobile-BERT 87.4% / 93% of FP32; MobileDETs 27.075 / 95% of FP32).
- **Submissions tagged with framework + hardware library** — implies LiteRT-specific results exist in the dynamic results table (not extracted in the May 2026 fetch).
- **MobileNetEdge TPU** workload implies Google Tensor's TPU has a benchmarked path.

The wiki has not yet sourced specific MLPerf Mobile result numbers; the dynamic results table didn't render in the page-overview fetch.

**Public-access benchmarking:** Per the [May 2026 MLPerf Mobile working group page](../sources/2026-05-03-mlperf-mobile-working-group.md), the **MLPerf Mobile app launched on Google Play Store on 2025-07-10**. Source code is open at `github.com/mlcommons/mobile_app_open`. Any Android user can install the app and run industry-standard benchmarks on their device — distinct from developer tooling like [Model Explorer](./model-explorer.md). The benchmark working group is co-chaired by **Koan-Sin Tan (MediaTek)** and **Mostafa El-Khamy (Samsung)** — non-Google governance, weekly Wednesday meetings, ~6-month submission cadence, MLCommons Discord at `discord.gg/dEnuCKj4SQ`.

**LiteRT confirmed as MLPerf Mobile reference runtime.** Per the [`mlcommons/mobile_open` repo](../sources/2026-05-03-github-mlcommons-mobile-open.md), the v4.1 release (2025-01-07) is titled **"TFLite models for Stable Diffusion"** — first sourced confirmation that TFLite/LiteRT is THE reference runtime for at least the Stable Diffusion 1.5 workload in MLPerf Mobile. Prior wiki claims about LiteRT participation in MLPerf were inferential; this v4.1 release makes it explicit. Other workloads' reference runtimes are not yet sourced.

**MLPerf Inference broad vs MLPerf Mobile sub-track distinction.** Per the [Apr 2026 MLPerf Inference v6.0 announcement](../sources/2026-04-01-mlperf-inference-v6-results.md) and [Sept 2025 v5.1 announcement](../sources/2025-09-09-mlperf-inference-v5-1-results.md), the broader MLPerf Inference suite cycles independently from the Mobile sub-track. **Both v5.1 and v6.0 broad rounds covered datacenter + edge only** — Mobile sub-track was not in either broad round. LiteRT-as-reference-runtime confirmation above applies to the Mobile sub-track specifically; LiteRT's role (if any) in the broad v5.1/v6.0 datacenter/edge submissions is not sourced. Mobile-vendor absences from both broad rounds (Qualcomm, MediaTek, Samsung, Apple, Arm — none submitted to v5.1 or v6.0) are consistent with mobile vendors reserving submissions for the Mobile sub-track.

**6-month cadence triangulated** from three data points (v5.0 → v5.1 → v6.0, all 6 months apart). Aligns with the working-group-stated cadence of "publish every ~6 months" sourced from the [MLCommons Mobile Working Group page](../sources/2026-05-03-mlperf-mobile-working-group.md).

**Other third-party mobile-AI benchmark:** **AI-Benchmark.com** from ETH Zurich, founded ~2018, is the wiki's first academic-origin third-party mobile-AI benchmark source (per the [May 2026 fetch](../sources/2026-05-03-ai-benchmark-com.md)). Vision-only workloads (face recognition, image classification, image enhancement); no LLMs — same gap as MLPerf Mobile. Has a **publicly downloadable Android app** at `org.benchmark.demo`. **AI-Benchmark's specific runtime / delegate use is NOT visible on the public homepage** — could be TFLite, NNAPI, or vendor SDKs; LiteRT participation in AI-Benchmark is not directly sourced. Worth tracking for cross-vendor mobile chip rankings (concrete chip SKUs first sourced via this benchmark: Snapdragon 8 Elite Gen 5, Dimensity 9500, Tensor G4, etc.) — though the methodology caveats around chip-specific scores limit clean interpretation.

**Per the [foundational AI-Benchmark paper (Ignatov et al., Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md):** AI-Benchmark v2.0.0 (2018 era) used TensorFlow Lite as its backend; ran 9 deep learning tests across vision (MobileNet-V1, Inception-V3, Inception-ResNet-V1, SRCNN, VDSR, SRGAN, ICNet, DPED) plus a memory-limits test. Tests 1/2/4/5/8/9 used NNAPI (when available); tests 3/6/7 ran CPU-only because they used TF ops not in NNAPI. **First sourced concrete quantization trade-off:** FP32 → INT8 on MobileNet-V1 = ~1.0pp accuracy drop (70.6% → 69.7%), 2× speed-up, 4× size reduction (to 4.3MB).

## Historical predecessor framework context

Per the [Ignatov et al. 2018 paper](../sources/2018-10-15-ai-benchmark-paper.md), the 2018 mobile ML framework landscape:

- **TensorFlow Mobile** (predecessor to TF Lite): more mature in 2018, broad operator support, **NO NNAPI integration** (CPU-only via Arm NEON). Vendor SDKs (SNPE/HiAI/NeuroPilot/Arm NN) provided partial HA. Deprecation announced.
- **TensorFlow Lite** (developer preview in 2018): .tflite + FlatBuffers serialization. Limited operators (no image resizing, batch/instance normalization, LSTM, exponentiation, argmax). NNAPI compatible. Officially guaranteed Inception-V3 + MobileNet + Smart Reply.
- **Caffe2** (Facebook 2017 mobile release): comparable speed to TFLite (175ms vs 158ms for SqueezeNet on Snapdragon 821). HA via SNPE/HiAI/NeuroPilot/ArmNN. NNAPI support in development at time of paper.

This is the wiki's first clear "TF Mobile vs TF Lite developer-experience" content. Confirms the LiteRT lineage: TensorFlow (2015) → TF Mobile (2015+) + TF Lite (2017+) → LiteRT rename (Sept 2024). TF Mobile is the deprecated 2018-era predecessor.

Vendor SDK ecosystem (2018 sourcing):
- **Qualcomm SNPE** (May 2016, predecessor to current QNN delegate); supported 17 Snapdragon SoCs.
- **Huawei HiAI** (late 2017); Kirin NPU access (Cambricon IP-based).
- **MediaTek NeuroPilot** (early 2018); around TF Lite + NNAPI.
- **Arm NN SDK** (~2017-2018); cross-vendor parsers.

These all predate AICore (~2023+) by 5-7 years.

## Tooling

- **[Model Explorer](./model-explorer.md)** — Google's graph visualization and debugging tool for ML models. Publicly released at Google I/O 2024. Python package, runs in Colab or standalone via pip. Cross-framework input support (TensorFlow, PyTorch, Jax). Tested up to 50,000 nodes. Used internally by Waymo and the Google Silicon team for Pixel Nano deployment bottleneck identification. Common use cases: post-conversion architecture validation, quantization candidate identification, performance/accuracy debugging via per-node benchmark overlay.
- **AI Edge Quantizer** — `github.com/google-ai-edge/ai-edge-quantizer`. Per the [Google AI Edge GitHub org page](../sources/2026-05-02-github-google-ai-edge-org.md), description is **"AI Edge Quantizer: flexible post training quantization for LiteRT models"** (Python, 129⭐, last updated 2026-05-01). **Wiki's first sourced quantization tool.** Per the no-stubs rule, no dedicated wiki page yet (one description sourced).
- **Benchmarking** — `CompiledModel` benchmark and legacy `Interpreter` benchmark pages exist.
- **Sample apps and repos:**
  - `github.com/google-ai-edge/litert-samples` — Kotlin sample repo (image segmentation), 294⭐, last updated 2026-04-30 (per [Google AI Edge GitHub org page](../sources/2026-05-02-github-google-ai-edge-org.md)).
  - `github.com/google-ai-edge/LiteRT` — main LiteRT repo (Apache-2.0). 2,317⭐ at the [org-page fetch (2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md), consistent with the [main repo fetch](../sources/2026-05-02-github-litert-repo.md).
  - `github.com/google-ai-edge/litert-lm` — LiteRT-LM main repo (lowercase canonical form). 4,661⭐ at fetch — 2× the LiteRT main repo's stars.
  - `github.com/google-ai-edge/ai-edge-torch` — historically characterized as **stable PyTorch conversion tool** (the canonical / production path) per the [Mar 2026 MediaPipe LLM Inference page](../sources/2026-03-31-mediapipe-llm-inference.md). **Status now uncertain:** `ai-edge-torch` does NOT appear in the 10 visible repos on the [May 2026 org page fetch](../sources/2026-05-02-github-google-ai-edge-org.md). Could be among the 2 hidden repos, hosted under a different org, or renamed/merged. See `litert-torch` below for the refined picture.
  - `github.com/google-ai-edge/litert-torch` — Jupyter Notebook, 1,016⭐, **"Support PyTorch model conversion with LiteRT"** (per the [May 2026 org page](../sources/2026-05-02-github-google-ai-edge-org.md), last updated 2026-05-01). The Mar 2026 source characterized this as "early development, unstable API"; the May 2026 signals (production-style description, 1k⭐, actively maintained) are partially inconsistent with that framing. Possible reads: (i) the repo matured between Mar and May 2026, (ii) the Mar source's distinction was always overstated, or (iii) `ai-edge-torch` and `litert-torch` are now the same repo. **Refined open question.**
  - `github.com/google-ai-edge/gallery` — [AI Edge Gallery](./ai-edge-gallery.md) (Android Play Store + iOS TestFlight). 22,477⭐ at the [May 2026 org page fetch](../sources/2026-05-02-github-google-ai-edge-org.md).
  - `huggingface.co/litert-community` — Hugging Face Community for pre-converted models (Gemma 3, Qwen, Phi, FastVLM).
- **Codelab** (first wiki reference): `developers.google.com/codelabs/litert-image-segmentation-android` — Android image-segmentation tutorial.
- EmbeddingGemma semantic-similarity sample at `/litert/samples/semantic_similarity`.

## Distribution on Android

- LiteRT runtime distribution mechanism (Maven artifact, Play Services, etc.) — not on the LiteRT overview page; defers to per-platform sub-pages.
- Model distribution: [Play for On-Device AI](./play-for-on-device-ai.md) (early access) is the new mechanism for delivering LiteRT-format model assets via Google Play and App Bundles, separate from the runtime.

## Key facts

- **Footprint:** "LiteRT's efficient runtime takes up only a few megabytes" (Google AI Edge landing page; no exact number).
- **Two APIs:** `Interpreter` (legacy, TFLite-compatible) and `CompiledModel` (current).
- **Two model formats:** `.tflite` (classical ML) and `.litertlm` (GenAI) — see [LiteRT-LM](./litert-lm.md) for the GenAI variant.
- **Vendor NPU integration:** Qualcomm and MediaTek on Android; Qualcomm on Linux/IoT; Google Tensor via separate SDK. Samsung Exynos absent.
- **NNAPI:** not mentioned in any current source. Functional supersession via the new delegate abstraction.

## Open questions

- **Concrete latency/throughput numbers** — benchmark tools referenced; no numbers.
- **NNAPI deprecation timeline** — still not declaratively addressed across 14 sources. Functional supersession via `CompiledModel`'s delegate framework is clear.
- **Samsung Exynos NPU support** — Qualcomm and MediaTek listed; Samsung absent.
- **`.litertlm` format spec** — distinct from `.tflite` but format details not sourced. See [LiteRT-LM](./litert-lm.md).
- **EmbeddingGemma** — referenced as a sample model but no description.
- **Per-delegate Android setup code** (GPU, NPU, vendor NPU) — defers to `/edge/litert/next/{gpu,npu}` and `/edge/litert/android/npu/qualcomm`. Not yet ingested.
- **Why two parallel branches (v1.x + v2.x)?** v1.x for older Android coverage (back to API 21); v2.x for new development. Specific use case for v1.x maintenance — embedded? legacy device support? — not stated.
- **MediaTek Android-specific delegate sub-page** — Qualcomm has `/edge/litert/android/npu/qualcomm`; MediaTek's Android-specific path is not visible on the Android sub-page. Whether MediaTek delegate setup is via the cross-platform `/edge/litert/next/mediatek` page or a separate Android one is unclear.

## See also
- [LiteRT-LM](./litert-lm.md) — GenAI specialization with `.litertlm` format.
- [Google AI Edge](./google-ai-edge.md) — cross-platform brand parent.
- [MediaPipe Framework](./mediapipe-framework.md), [MediaPipe Tasks](./mediapipe-tasks.md) — higher-level layers atop LiteRT.
- [ML Kit](./ml-kit.md) — Android app-developer-facing turnkey layer (parallel surface to LiteRT for app developers).
- [Play for On-Device AI](./play-for-on-device-ai.md) — new distribution mechanism for LiteRT models on Android.
- [AICore](./aicore.md) — separate runtime path for Gemini Nano. Two parallel stacks for on-device ML.
- [Gemma](./gemma.md) — open-weights model family deployable on LiteRT/LiteRT-LM (Gemma 4's ~17 framework compatibility list includes LiteRT-LM as one entry; broader ecosystem includes vLLM, llama.cpp, MLX, MaxText, etc.).

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) — frames LiteRT as the "more control / custom models" tier on Android.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — `CompiledModel` vs `Interpreter` API split, hardware acceleration matrix, dual model formats, cross-platform bindings, vendor NPU integration, ML Drift, Tensor ML SDK.
- [LiteRT for Android (ai.google.dev / Google AI Edge, 2025-12-24)](../sources/2025-12-24-litert-android.md) — Android Gradle artifact `com.google.ai.edge.litert:litert:2.1.0`, version history (v1.4.1 / v2.0.3 / v2.1.0 with min SDK), `Interpreter` CPU-only constraint in v2.1.0, NDK r26a requirement.
- [Use LiteRT on Android (developer.android.com, 2026-04-29)](../sources/2026-04-29-android-developer-ai-custom.md) — Google Play services distribution mechanism for LiteRT runtime + delegates; Acceleration Service API named; URL pattern asymmetry with `ai.google.dev/edge/lite/...`.
- [TensorFlow Lite is now LiteRT (Google Developers Blog, 2024-09-04)](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) — canonical rename announcement; "LiteRT" = "Lite Runtime"; explicit migration story (package update only; code unchanged; `.tflite` format unchanged); first sourced multi-framework framing (PyTorch/JAX/Keras/TensorFlow); `ai-edge-torch` PyTorch conversion tool named.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — production graduation of GPU + NPU acceleration; concrete performance claims (1.4× GPU vs TFLite, up to 100× NPU vs CPU); ML Drift sharpened; GPU code with zero-copy OpenGL interop; full GitHub repo inventory; Google I/O '25 preview reference.
- [LiteRT main GitHub repository (`google-ai-edge/LiteRT`, fetched 2026-05-02)](../sources/2026-05-02-github-litert-repo.md) — repo metadata (Apache-2.0, C++ 71%, Bazel build, 2.3k stars); v2.1.4 latest release (Apr 13, 2026); source-tree coexistence of `litert/` and `tflite/` directories; "Coming soon" NPU vendor list (Intel, Broadcom, Raspberry Pi, ANE, Google Tensor mainline).
- [MediaPipe LLM Inference guide (ai.google.dev / Google AI Edge, 2026-03-31)](../sources/2026-03-31-mediapipe-llm-inference.md) — disambiguates `ai-edge-torch` (stable) from `litert-torch` (early development). PyTorch conversion hardware requirement: Linux + ≥64 GB RAM, CPU-only.
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — refreshed star counts and last-update windows for `LiteRT`, `litert-samples`, `ai-edge-quantizer`, `litert-torch`; refined-open-question on `ai-edge-torch` absence.
- [Google I/O 2024 session: "Generative AI on mobile and web with Google AI Edge" (May 2024)](../sources/2024-05-io-google-ai-edge-session.md) — earliest anchor for PyTorch-to-TFLite converter announcement (May 2024, 4 months before naming as `ai-edge-torch` at Sep 2024 LiteRT rename).
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — high-yield: TFLite 2017 launch year; May 2024 PyTorch beta + Jax refresh; AI Edge Torch generative API alpha (10% of C++ benchmark, CPU/PyTorch at launch); 70+ tested PyTorch models; PT to E + Core A10 + Torch Export PyTorch-native dependencies; Qualcomm QNN delegate launch event with 5-year silicon coverage; Qualcomm AI Hub; XNNPACK speedup metric (MobileNetV3, ~10×); production use cases (Google Photos / YouTube Shorts / Shopify / Niantic / Adobe); stack scale (100k apps / 2.7B devices / 1T daily invocations); Tensor G3 named.
- [MLPerf Inference Mobile (MLCommons benchmark page, fetched 2026-05-03)](../sources/2026-05-03-mlperf-inference-mobile.md) — first non-Google source in the wiki; industry-standard mobile inference benchmark suite; 9 workloads in v5.0 (no LLMs); quantization-quality methodology ("X% of FP32"); submissions tagged with framework + hardware library.
- [MLCommons Mobile Working Group page (fetched 2026-05-03)](../sources/2026-05-03-mlperf-mobile-working-group.md) — governance source; co-chairs Koan-Sin Tan (MediaTek) + Mostafa El-Khamy (Samsung); MLPerf Mobile app launched on Google Play Store 2025-07-10; ~6-month submission cadence; `mlcommons/mobile_app_open` repo (the app); MLCommons Discord; working-group scope includes notebooks (not just smartphones/tablets).
- [`mlcommons/mobile_open` GitHub repo (fetched 2026-05-03)](../sources/2026-05-03-github-mlcommons-mobile-open.md) — MLPerf Mobile rules + reference models repo (Apache-2.0, C++ 91.5%, 15⭐, 87 commits); v4.1 release "TFLite models for Stable Diffusion" (2025-01-07) confirms LiteRT as reference runtime for at least the Stable Diffusion workload.
- [MLCommons Releases New MLPerf Inference v6.0 Benchmark Results (Apr 2026)](../sources/2026-04-01-mlperf-inference-v6-results.md) — scope-adjacent (broad MLPerf Inference, not Mobile); establishes MLPerf Inference broad / MLPerf Mobile sub-track distinction; LLM workloads in v6.0 broad (datacenter/edge) but not Mobile sub-track.
- [MLCommons Releases New MLPerf Inference v5.1 Benchmark Results (Sept 2025)](../sources/2025-09-09-mlperf-inference-v5-1-results.md) — scope-adjacent (broad MLPerf Inference, not Mobile); same broad-vs-Mobile distinction across two rounds; 6-month cadence triangulated; mobile-vendor absences consistent.
- [AI-Benchmark.com (ETH Zurich, fetched 2026-05-03)](../sources/2026-05-03-ai-benchmark-com.md) — third-party academic mobile-AI benchmark (founded ~2018); Android Play Store app; vision-only workloads (no LLMs); LiteRT participation in AI-Benchmark not directly sourced.
- [Ignatov et al., "AI Benchmark" academic paper (arXiv 1810.01109v2, Oct 2018)](../sources/2018-10-15-ai-benchmark-paper.md) — wiki's earliest sourced document; AI-Benchmark v2.0.0 used TF Lite as backend; TF Mobile vs TF Lite (2018 perspective); SNPE/HiAI/NeuroPilot/Arm NN SDK history; Caffe2 first sourcing; 9 benchmark architectures (SRCNN/VDSR/SRGAN/ICNet/DPED first sourced); concrete quantization trade-off (FP32 → INT8 on MobileNet-V1: ~1.0pp accuracy / 2× speed / 4× size).
- [Gherasim & García Sánchez, "Hardware optimization on Android for inference of AI models" (arXiv 2511.13453v1, Nov 2025)](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md) — academic paper from UCM Spain; LiteRT Next forthcoming framework first sourced; LiteRT 2.0.2 NPU bug + LiteRT 1.4 NPU fallback; INT16 kernel limitation; 7 quantization schemes catalog; `onnx2tf` (Katsuya Hyodo) alternative pipeline; `ai_edge_torch` Nov 2025 status (still early-development); framework-conversion accuracy loss first sourced.
- [Yin et al., "LLM as a System Service on Mobile Devices" (arXiv 2403.11805v1, March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — academic LLMaaS paradigm paper; introduces adjacent LLM-serving framework ecosystem (mllm, vLLM, LMDeploy, MLC-LLM, PowerInfer, LLMCad) and quantization techniques (GPTQ, SmoothQuant, 1-bit BitNet) that LiteRT/LiteRT-LM operates alongside in the per-app on-device LLM deployment path.
- [Xiao et al., "Understanding Large Language Models in Your Pockets" (arXiv 2410.03613v5, Feb 2026)](../sources/2026-02-09-xiao-mobile-llm-perf-paper.md) — Sun Yat-Sen + Nanjing University academic paper; deepest framework sourcings to date for llama.cpp + MLC LLM (with TVM compiler details) + mnn-llm; K-quant + GGUF + AWQ + OdesseyLLM + MQA + FlashAttention quantization/attention first sourcings; ARM smmla / sdot / SVE / SVE2 / SME ISA evolution; cross-vendor LLM throughput on per-app path (independent confirmation of SD8G3 ballpark); Mali "better hardware, worse software" finding; Qualcomm optimized MLC LLM fork (6× prefill speedup via custom data layout); hybrid CPU+GPU within-device inference architectural pattern; HarmonyOS mmap cold-start bug.
- [Google Blog — "Gemma 4" announcement (April 2, 2026)](../sources/2026-04-02-google-blog-gemma-4.md) — Google DeepMind broader Gemma 4 launch; ~14 wiki-new framework first sourcings (TRL / Transformers.js / Candle / MLX / NVIDIA NIM/NeMo / LM Studio / Unsloth / SGLang / Cactus / Baseten / MaxText / Tunix); hardware vendor expansion (NVIDIA Blackwell + Jetson Orin Nano + AMD ROCm + Google Trillium/Ironwood TPUs first sourcings).
