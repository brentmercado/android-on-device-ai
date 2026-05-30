# Raw snapshot — Yin et al., "LLM as a System Service on Mobile Devices"

**Source:** arXiv 2403.11805v1
**Title:** "LLM as a System Service on Mobile Devices"
**Publication date:** 2024-03-18
**Provided as:** PDF pasted by Brent
**Filed-by:** Claude Code session, 2026-05-03

Paraphrased extraction summary, not verbatim reproduction. Selected technical descriptions retained for citation purposes.

---

> **Pipeline exemplar (public mirror).** Most `raw/` files in this public mirror are
> [provenance manifests](../raw/README.md) — metadata plus a link to the original and to
> the wiki's analysis. **This one file is retained in full** to show what a raw ingest
> actually looks like *before* it is synthesized into a [source page](../wiki/sources/2024-03-18-yin-llmaas-paper.md)
> and the [LLMaaS concept page](../wiki/concepts/llmaas.md). It is a paraphrased
> extraction of an openly available arXiv preprint, kept here as a single representative
> example of the ingest step. See [ARCHITECTURE.md](../ARCHITECTURE.md#provenance--the-publicprivate-split).

## Authors and affiliations

- **Wangsong Yin** — Key Lab of High Confidence Software Technologies, Peking University, Beijing, China
- **Mengwei Xu** — State Key Laboratory of Networking and Switching Technology, BUPT, Beijing, China
- **Yuanchun Li** — Institute for AI Industry Research (AIR), Tsinghua University, Beijing, China
- **Xuanzhe Liu** — Key Lab of High Confidence Software Technologies, Peking University, Beijing, China

**Three Chinese academic institutions** — wiki's first sourcing of Chinese researchers in this domain. Source-type diversity expansion.

## Major paradigm contribution

Paper coins **"LLMaaS" (LLM as a System Service)** as a new mobile AI paradigm. Definition:

> "the mobile OS exposes an LLM (as well as the inference infrastructure) as a system feature to apps for use, just like location and notification services, instead of each app owning an LLM individually."

**Crucially, paper explicitly cites Android AICore as the exemplification:**

> "An exemplification of LLMaaS paradigm is the recently released Android AICore, a standalone LLM system service that is already in use by several Google apps for on-device summarization and Gboard smart reply."

> "Google has recently released a preview of such LLMaaS design, named AICore, as an Android system service. The service is already in use by several Google products, such as voice recorder and smart reply."

## LLMaaS paradigm rationale (Section 2.2)

Three observations supporting LLMaaS:

1. **LLMaaS is feasible.** "LLM has world knowledge and can support generic ML tasks." A 7B-sized LLM can achieve better accuracy on most mobile AI tasks than non-LLM models.
2. **LLMaaS is desirable.** Sharing one LLM across apps gives "affordable, mostly static memory footprint; otherwise, the LLMs owned by each app easily blow up the device memory." Per-app on-demand loading is too slow: "loading LLaMA-7B (4-bit) takes 4.76 seconds, which equals the time to generating 95 tokens on MI 14 smartphone."
3. **LLMaaS facilitates hardware and OS design.** "LLMaaS facilitates the accelerator design on mobile SoCs, since the LLM architecture becomes static and determinable by device vendors." OS gets full visibility for scheduling, batching, cache-reuse. Important supporting data: "only the most common 13% of operators can be fully executed on mobile NPUs."

## LLM Context Management challenge (Section 2.3)

Paper identifies KV cache context management as the central challenge in LLMaaS systems.

**Three observations:**

1. **LLM contexts are memory-intensive.** Llama2-7B with 4k context window: 2GB context memory (~50% of model weights). OPT-7B: ~1GB. Memory usage scales proportionally with active contexts and context window size.
2. **LLM contexts often need to be persistent.** Across multiple invocations spanning hours or days. Multi-round conversations, UI automation history, smart reply context. Without persistence, recomputation is required at each invocation.
3. **Conventional app-level memory management (LMK / low-memory killer) is not satisfactory.** App memory and LLM context memory are inherently different: contexts are more expensive to obtain (~22.92s recompute for Llama2-7B on MI14, energy ≈ 1 minute YouTube), relatively cold (e.g., Gboard only invokes LLM Service for smart reply during specific chats), naturally compressible (unlike app memory).

## Concrete on-device performance data (Section 2.3)

Per the paper's Figure 2 (MI14 / Xiaomi 14, Snapdragon 8 Gen 3, llama.cpp framework):

| Model | Component | Memory |
|---|---|---|
| Llama2-7B | Weights | 3.92 GB |
| Llama2-7B | Activation buffers | 0.03 GB |
| Llama2-7B | Context (4k window) | 2.02 GB |
| OPT-7B | Weights | 3.81 GB |
| OPT-7B | Activation buffers | 0.04 GB |
| OPT-7B | Context | 1.02 GB |

| Operation | Latency | Energy |
|---|---|---|
| Recompute Llama2-7B context | 22.92 sec | 94.57 J |
| Decode token | 0.05 sec | — |
| (For comparison) 1 minute YouTube | — | 90.04 J |
| Loading 4-bit Llama2-7B | 4.76 sec | — |

## Hardware tested (Section 4)

| Device | RAM | Disk | Hardware Accelerator |
|---|---|---|---|
| Jetson Orin NX | 8GB | NVMe SSD | 1024-core Ampere GPU |
| Jetson TX2 | 8GB | SATA HDD | 256-core Pascal GPU |
| **MI14 smartphone** | **8GB** | **UFS 4.0** | **Hexagon 8Gen3 NPU** |

First wiki sourcing of all three devices and **Snapdragon 8 Gen 3 (Hexagon 8 Gen 3 NPU)** specifically.

## Models tested

- **Llama2-7B** — 4-bit GPTQ quantized weights, 8-bit KV cache by default
- **OPT-7B / OPT-6.7B** — Meta's Open Pretrained Transformer; first wiki sourcing of OPT family

Maximal context lengths: 4K (Llama2), 2K (OPT).

## Specific model + technique mentions

- **Gemma-2B** — Google's compact 2B-parameter LLM (Feb 2024 release era). First wiki sourcing of original Gemma 2B specifically.
- **Falcon-1B** — TII Abu Dhabi 1B-parameter compact LLM. First wiki sourcing.
- **1-bit quantization** — references BitNet b1.58 ("The Era of 1-bit LLMs"). First wiki sourcing of 1-bit quantization for LLMs.
- **4-bit GPTQ** — Frantar et al. 2023 post-training quantization. First wiki sourcing of GPTQ.
- **Snapdragon 8 Gen 3 NPU** vendor claim: "executing LLM at 20 tokens/second" per Qualcomm's own product brief.

## Frameworks / systems referenced

- **mllm** (`github.com/UbiquitousLearning/mllm`) — lightweight LLM framework used for smartphone implementation. First wiki sourcing.
- **HuggingFace Transformers** — used for non-smartphone implementations
- **vLLM** (Kwon et al. 2023, SOSP'23) — state-of-the-art KV cache management with PagedAttention. First wiki sourcing.
- **LMDeploy** — LLM inference framework with INT8 KV cache quantization. First wiki sourcing.
- **SmoothQuant** (Xiao et al. 2023) — state-of-the-art LLM activation quantization. First wiki sourcing.
- **GPTQ** (Frantar et al. 2023) — post-training quantization for generative LLMs. First wiki sourcing.
- **PagedAttention** (Kwon et al. 2023) — vLLM's chunk-based KV cache mechanism.
- **LLMCad** (Xu et al. 2023) — related Mengwei Xu prior work on on-device LLM inference.
- **PowerInfer** (Song et al. 2023) — consumer-grade GPU LLM serving.
- **MLC-LLM** — referenced as alternative LLM deployment framework.

## Datasets used (6 datasets)

| Dataset | Task |
|---|---|
| AGnews | News Classification |
| Xsum | Document Summary |
| Samsum | Chat History Summary |
| cnn_dailymail | Text Comprehension |
| WMT17-de-en | Translation |
| SST-2 | Sentiment Classification |

First wiki sourcing of all six.

## LLMS system contributions (paper's own work)

The paper proposes **LLMS** (the system) with novel techniques for LLMaaS context management:

1. **Tolerance-Aware Compression** — chunk-wise KV cache compression, varying compression ratio based on information density per chunk.
2. **IO-Recompute Pipelined Loading** — concurrent recomputation + disk swap-in for chunks.
3. **Chunk Lifecycle Management** with LCTRU (Least Compression-Tolerable and Recently-Used) queue + ahead-of-time swapping.

Result: up to 2 orders of magnitude reduction in context switching latency vs LMK / Swapping baselines; up to 20× and on average 9.7× vs vLLM-SQ baseline.

## Specific Gboard framing

Quoted in paper: "smart reply of Google Gboard calls LLM Service to realize 'generating reply suggestions based on the full context of a conversation, not just a single message.'"

## Wiki-significant date positioning

- Paper date: **March 18, 2024**
- AICore described as "recently released" preview in March 2024
- AICore already in use for "voice recorder and smart reply" Google products as of March 2024
- This pushes wiki's AICore "preview" anchor back ~7 months from Oct 2024 (broad-developer experimental access via AI Edge SDK)
- Wiki's earliest concrete production use of AICore on Google products was Aug 2024 (Pixel Recorder); this paper sources AICore-already-in-use by March 2024

## Caveats

- Paper authors are pre-registered AICore users / Google-adjacent academic researchers (Mengwei Xu's group has published multiple on-device LLM papers).
- The specific concrete numbers (22.92s recompute, 2GB context, etc.) are from authors' own measurements on their test devices in early 2024.
- "Voice recorder and smart reply" framing for AICore predates wiki's other Google sources (which came later in 2024-2025).
- Paper is academic prototype work, not Google product documentation. AICore framing is from outside-academic-perspective, not insider Google view.

## What this source contributes to the wiki

- **Three Chinese academic institutions** first sourced (Peking University, BUPT, Tsinghua AIR).
- **LLMaaS paradigm coined** as academic framing for AICore.
- **AICore "preview" status March 2024** — pushes wiki AICore anchor back ~7 months.
- **Gboard smart reply + voice recorder using AICore in March 2024** — pushes back wiki's anchors for these production uses.
- **KV cache management as the central LLMaaS challenge** — comprehensive academic framing.
- **Concrete on-device LLM context memory data** (Llama2-7B 2GB context; OPT-7B 1GB; loading 4-bit 7B model 4.76s).
- **MI14 / Xiaomi 14** + **Snapdragon 8 Gen 3 / Hexagon 8 Gen 3 NPU** first wiki sourcing.
- **OPT family, Falcon-1B, Gemma-2B, 1-bit quantization** first wiki sourcings of specific models / techniques.
- **GPTQ** quantization technique first sourced.
- **vLLM, LMDeploy, SmoothQuant, mllm, LLMCad, PowerInfer** systems / frameworks first sourced.
- **6 evaluation datasets** (AGnews, Xsum, Samsum, cnn_dailymail, WMT17, SST-2) first sourced.
- **"Only 13% of mobile NPU operators can fully execute LLM ops"** — explains LLMaaS opinionatedness rationale.
- **Snapdragon 8 Gen 3 NPU 20 tok/s** vendor claim first sourced.
