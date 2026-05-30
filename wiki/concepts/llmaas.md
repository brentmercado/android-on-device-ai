---
title: LLMaaS (LLM as a System Service)
type: concept
created: 2026-05-03
updated: 2026-05-03
sources: [sources/2024-03-18-yin-llmaas-paper.md]
tags: [concept, llmaas, paradigm, system-service, aicore, kv-cache, academic, on-device-llm]
---

# LLMaaS (LLM as a System Service)

Academic paradigm coined by Yin et al. (2024) for **mobile operating systems exposing an on-device LLM and its inference infrastructure as a system feature** to applications, "akin to the location or notification services," rather than each app shipping and managing its own LLM. The paper explicitly identifies **Android AICore** as the canonical exemplification of LLMaaS in the wild.

## What it is

Per the [Yin et al. paper](../sources/2024-03-18-yin-llmaas-paper.md):

> "the mobile OS exposes an LLM (as well as the inference infrastructure) as a system feature to apps for use, just like location and notification services, instead of each app owning an LLM individually."

Architecturally, LLMaaS implies:

- **One shared LLM** in device memory, not N per-app LLMs.
- **OS-mediated access** via a system API (e.g., AICore's binder service / GenAI APIs in Play Services).
- **OS-controlled inference infrastructure** — the OS schedules, batches, manages KV cache, coordinates hardware accelerators.
- **App-side abstraction** — apps see prompts and responses, not models, weights, or KV cache details.
- **Vendor coordination upside** — because the LLM architecture is "static and determinable by device vendors," hardware accelerator design can target it specifically.

## Why it matters on-device

Per the paper's three rationales (Section 2.2):

### 1. LLMaaS is feasible

A 7B-sized LLM "has world knowledge and can support generic ML tasks" — it can replace the patchwork of task-specific small models that previously powered each mobile feature (translation, summarization, classification, NER, etc.) with a single general-purpose model that performs better on most of those tasks.

### 2. LLMaaS is desirable (memory efficiency)

LLMs are large. If every app shipped its own:

- **Memory blowup** — multiple LLMs concurrently resident "easily blow up the device memory."
- **Per-app on-demand loading too slow** — loading 4-bit Llama2-7B takes 4.76 seconds on Snapdragon 8 Gen 3 / Xiaomi 14, equivalent to generating ~95 tokens. Cold-start LLM load is a UX killer.

The shared-LLM model gives an "affordable, mostly static memory footprint" that the OS can plan around.

### 3. LLMaaS facilitates hardware and OS design

- **Vendor accelerator targeting** — LLM architecture becomes "static and determinable by device vendors." NPUs can be designed for the specific operator set the chosen LLM uses. (Per paper: "only the most common 13% of operators can be fully executed on mobile NPUs" — vendors need to know which operators to support.)
- **OS scheduling visibility** — the OS sees all LLM workload and can schedule, batch, and reuse caches across apps.

## The central technical challenge: KV cache context management

Paper identifies **persistent LLM context (KV cache) management** as the architectural challenge LLMaaS systems must solve. Three difficulties:

1. **Memory-intensive.** Llama2-7B with 4k context window: ~2 GB context (≈50% of model weights). OPT-7B: ~1 GB. Memory scales with active contexts × context window.
2. **Persistence required.** Multi-round conversations, smart-reply context, UI-automation history all span hours or days. Without persistence, the cache must be **recomputed from prompt text every invocation** — for Llama2-7B 4k context that costs **22.92 seconds + 94.57 J energy** (≈1 minute YouTube playback).
3. **App-level memory management is unsuitable.** LLM contexts have characteristics conventional app memory doesn't: more expensive to obtain, often cold (e.g., a Gboard reply only invokes the LLM during specific chats), naturally compressible (KV cache tolerates compression unevenly across chunks).

The paper's own LLMS prototype proposes Tolerance-Aware Compression, IO-Recompute Pipelined Loading, and an LCTRU (Least Compression-Tolerable and Recently-Used) chunk-eviction queue to address this. Productized AICore exposes a developer-visible analog: the [Prompt API](../entities/prompt-api.md)'s "explicit cache management" feature (Jan 2026 beta1), which lets apps tell the system service to retain a prompt prefix's KV cache across calls.

## Trade-offs

| Aspect | LLMaaS | Per-app LLM |
|---|---|---|
| Memory footprint | One shared LLM | N copies, easily blows up RAM |
| Cold-start latency | Service stays warm | App pays 4.76s+ load each time |
| Hardware optimization | Vendors target one architecture | Vendors must support many |
| Model choice flexibility | App stuck with OS-chosen LLM | App picks its own model |
| OS update coupling | LLM upgrades via system | Each app ships its own upgrades |
| Cross-app data isolation | OS-mediated | App-controlled |
| App-side complexity | API call only | Manage weights, runtime, cache |

The trade-off the paradigm makes: **flexibility for shared efficiency**. Apps lose model choice but gain a service that's already loaded, hardware-accelerated, and cache-managed.

## How Android exposes LLMaaS

Android's LLMaaS substrate is **[AICore](../entities/aicore.md)** — a privileged OS-level system service running [Gemini Nano](../entities/gemini-nano.md). Apps reach it via the **GenAI APIs in Play Services** (Prompt API, Summarization API, Proofread API, etc.) and the **AI Edge SDK** (Kotlin client library that talks to the AICore binder service).

The opposing model on Android — apps shipping their own LLMs — is served by **[LiteRT-LM](../entities/litert-lm.md)** plus runtimes like LiteRT, llama.cpp, MLC-LLM, mllm, etc. This is *not* LLMaaS; it's the per-app pattern the paradigm contrasts itself against.

So on Android, the two paths coexist:

- **LLMaaS path:** AICore + Gemini Nano + GenAI APIs (Google-controlled LLM, OS-mediated).
- **Per-app LLM path:** LiteRT-LM + LiteRT + developer-supplied weights (any Hugging Face LLM, app-controlled).

This pairs with the wiki's broader **two non-overlapping ecosystems** observation (academic / third-party benchmarking happens entirely on the per-app LiteRT path; AICore is exclusively in Google's product ecosystem).

## On other OSes

The paper does not extend LLMaaS to iOS, but the architectural pattern maps to **Apple Intelligence** (iOS 18+) — Apple ships an on-device foundation model accessed via system APIs (the Foundation Models framework), with apps unable to choose their model. The paradigm is OS-neutral; Android AICore is just the first preview-released exemplification cited in the literature.

## Key data points (sourced from Yin et al. 2024)

- **Llama2-7B context memory (4k window):** ~2.02 GB (≈50% of weights)
- **OPT-7B context memory:** ~1.02 GB
- **Llama2-7B 4-bit weight load time on Xiaomi 14:** 4.76 seconds (≈95 tokens of generation)
- **Llama2-7B 4k context recompute time:** 22.92 seconds, 94.57 J energy
- **Mobile NPU operator coverage:** ~13% of LLM operators fully NPU-executable
- **Snapdragon 8 Gen 3 NPU (vendor claim):** 20 tokens/sec for LLM execution

## Related concepts

- **KV cache** (key-value attention cache) — the "context" in LLM context management; the persistent state LLMaaS must manage.
- **PagedAttention** — vLLM's chunk-based KV cache mechanism, technically adjacent to LLMaaS context-management designs.
- [LoRA](lora.md) — adapter mechanism enabling per-app fine-tuning *on top of* a shared base LLM. LoRA is what makes LLMaaS *useful for apps with diverse needs* without breaking the shared-LLM property. (AICore exposes LoRA adapters per-feature.)
- **GPTQ / SmoothQuant** — LLM quantization techniques used in LLMaaS deployments.

## Open questions

- **Is LLMaaS the dominant on-device LLM pattern long-term, or a transition phase?** As devices get more memory and per-app models get smaller (Gemma 3n E2B effective ~2GB), the shared-model rationale weakens. But the hardware-coordination rationale (vendor-targetable architecture) remains strong.
- **How will LLMaaS handle multi-LLM scenarios?** AICore today serves one LLM (Nano variants). Future agentic stacks may want simultaneous access to multiple specialized models.
- **What's the LLMaaS analog for vision/multimodal?** Currently each app ships its own vision models. The wiki has no source on vision-aaS at the OS level.
- **How does LLMaaS interact with hybrid (on-device + cloud) routing?** AICore is on-device only; Firebase AI handles cloud. The wiki has no source on whether LLMaaS systems should route or apps should.

## See also

- [AICore](../entities/aicore.md) — the canonical Android LLMaaS exemplification
- [Gemini Nano](../entities/gemini-nano.md) — the LLM AICore serves
- [Prompt API](../entities/prompt-api.md) — developer-facing LLMaaS interface (with explicit KV cache management)
- [LiteRT-LM](../entities/litert-lm.md) — the *non*-LLMaaS path: developer-shipped on-device LLMs
- [LoRA](lora.md) — adapter mechanism that makes shared-LLM LLMaaS practical
- [Google AI Edge](../entities/google-ai-edge.md) — the surrounding Google on-device AI stack
- Pixel Recorder, Gboard — early production LLMaaS consumers (March 2024; mentioned across sources, no dedicated pages yet)

## Sources

- [Yin et al., "LLM as a System Service on Mobile Devices" (March 2024)](../sources/2024-03-18-yin-llmaas-paper.md)
