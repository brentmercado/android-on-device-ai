---
title: Android Authority — Gemini Nano 4 benchmarks (April 11, 2026)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [tech-press, journalism, android-authority, gemini-nano, gemini-nano-4, gemma-4, aicore-developer-preview, pixel-10-pro-xl, tensor-g5, tpu, benchmark, third-party]
---

# Android Authority — Gemini Nano 4 benchmarks (April 11, 2026)

## Citation

- **Title:** "Gemini Nano 4 benchmarks" (article ID 3655763)
- **URL:** https://www.androidauthority.com/gemini-nano-4-benchmarks-3655763/
- **Publication date:** 2026-04-11
- **Author:** Robert Triggs (Android Authority)
- **Fetched:** 2026-05-03 via WebFetch

## TL;DR

**Wiki's first tech-press / journalism source.** Source-type diversity now: Google + MLCommons + 3 academic regions (Switzerland / Spain / China) + tech press = **6 source-type clusters**.

Reports Gemini Nano 4 benchmarks from the AICore Developer Preview running on Pixel 10 Pro XL with Tensor G5's TPU, **9 days after the Apr 2 2026 Gemma 4 announcement**. Tightens the Apr 2 (forecast "later this year") → Apr 11 (real, benchmarkable) launch arc significantly.

**Major editorial outcomes:**

1. **Nano 4 Fast / Nano 4 Full variant naming** first sourced. Wiki had Gemma 4 E2B / E4B from the Apr 2 source; Fast / Full is the productized Nano-side equivalent. Likely correspondence: Fast ↔ E2B, Full ↔ E4B (article doesn't state explicitly).
2. **First sourced concrete parameter counts + memory footprints for Gemma 4.** E2B = ~2B params / 4.2GB; E4B = ~4B params / 5.9GB. Resolves Apr 2 source's "B" suffix open question — confirms "B" = billion parameters.
3. **First sourced concrete Nano 4 throughput.** Three generations head-to-head: Nano 3 = 9.6 t/s; Nano 4 Fast = 19.14 t/s (~2× Nano 3); Nano 4 Full = 5.3 t/s (slower than Nano 3 but higher accuracy).
4. **Two-tier Nano 4 strategy first sourced.** Fast = throughput-optimized; Full = accuracy-optimized. Notable architectural shift vs prior Nano 1 → 2 → 3 single-line scaling.
5. **Tensor G5 TPU first sourced specifically.** Wiki's accelerator naming for Tensor was generic NPU/Tensor; **TPU** specifically is the new framing. The Apr 2 source's 60% battery savings claim now clarified as "when running on the **TPU**" — TPU-specific.
6. **Verbosity / time-to-completion finding.** Nano 4 Fast produces 50%+ more text (sometimes 2×) for same queries — wall-clock time-to-completion can be slower than Nano 3 despite 2× tok/s. Important caveat for the wiki's existing throughput-as-metric framing.
7. **"Thinking mode" first sourcing for Nano.** Chain-of-thought reasoning planned. Plus tool calling, structured outputs, system prompts as upcoming features.

## Key claims

### Nano 4 ships in AICore Dev Preview (Apr 11 2026)

Article confirms Nano 4 is real and benchmarkable in the [AICore Developer Preview](../entities/aicore-developer-preview.md) as of April 11, 2026 — **9 days after** the [Apr 2 2026 Gemma 4 announcement](2026-04-02-gemma-4-aicore-dev-preview.md) which forecast Nano 4 for "later this year." Tightens the Apr 2 → Apr 11 launch arc dramatically — Google moved from "forecast" to "in dev preview, benchmarkable" in 9 days.

### Variant naming (first sourcing)

- **Nano 4 Fast** — throughput-optimized variant
- **Nano 4 Full** — accuracy-optimized variant
- "Scheduled launch later 2026" — productization (Pixel 11 / GA) still ahead

**Likely correspondence to Gemma 4 variants** (article doesn't state explicitly):

| Gemma 4 variant | Nano 4 variant (likely) | Parameters | Memory |
|---|---|---|---|
| **E2B** | **Nano 4 Fast** | **~2B** | **4.2 GB** |
| **E4B** | **Nano 4 Full** | **~4B** | **5.9 GB** |

Justification: E4B was described in Apr 2 source as "higher reasoning power and complex tasks" (matches Full's accuracy optimization); E2B as "3× faster than E4B" (matches Fast's throughput optimization). The 2B-vs-4B parameter scaling matches the Fast-vs-Full naming intuition.

### First sourced parameter counts + memory footprints for Gemma 4

- **Gemma 4 E2B: ~2 billion parameters, 4.2 GB**
- **Gemma 4 E4B: ~4 billion parameters, 5.9 GB**

**Resolves the wiki's Apr 2 2026 open question** about what "B" means in E2B / E4B — confirms billion parameters.

### Three-generation throughput (first sourcing for Nano 3 baseline + Nano 4)

| Variant | Tokens/sec average |
|---|---|
| **Gemini Nano 3** | **9.6 t/s** |
| **Gemini Nano 4 Fast** | **19.14 t/s** (~2× Nano 3) |
| **Gemini Nano 4 Full** | **5.3 t/s** (lower than Nano 3, but higher accuracy on logic/math) |

Notes from article:
- Nano 4 Full as low as 2 t/s on some tasks
- Nano 4 Full achieves higher accuracy on logic/math tasks despite lower throughput
- Nano 4 Fast is "more verbose" — produces 50% more text or double for same queries
- **Wall-clock time-to-completion: Nano 4 Fast sometimes slower than Nano 3 despite higher token rate** (verbosity overhead)

### Wiki context

Cross-checks against wiki's prior Nano throughput data:

- **Pixel 9 Pro nano-v2:** 11 tok/s decode (per [May 2025 launch blog](2025-05-20-on-device-genai-apis-blog.md))
- **Pixel 10 Pro nano-v3:** 940 tok/s prefix (per [Aug 2025 nano-v3 blog](2025-08-22-latest-gemini-nano-blog.md)) — but no decode number sourced
- **Pixel 10 Pro XL nano-v3 (this article):** 9.6 t/s — first sourced **decode** number for nano-v3, slightly lower than nano-v2's 11 t/s on Pixel 9 Pro
- **Pixel 10 Pro XL Nano 4 Fast (this article):** 19.14 t/s — ~2× nano-v3 decode

The 9.6 t/s nano-v3 decode is interesting — it's marginally LOWER than the May 2025 nano-v2 11 t/s decode on Pixel 9 Pro. Possibly different test methodology (Aug 2025 nano-v3 prefix-rate measurements were on Pixel 10 Pro, not 10 Pro XL; Aug 2025 didn't publish decode rate; this article's 9.6 may use different prompt/length conditions). Treat as different-methodology measurement, not a regression.

### Hardware (first sourcing)

- **Test device: Pixel 10 Pro XL.** First wiki sourcing of Pixel 10 Pro XL specifically (vs Pixel 10 Pro generic).
- **Tensor G5's TPU.** First wiki sourcing of Tensor G5 chip name + **TPU** as the accelerator type (vs generic NPU / Tensor framing previously). Wiki's accelerator-type framing for Tensor was previously generic; TPU is the specific term Google uses for Tensor's AI accelerator.

### "60% less battery" claim refined

The [Apr 2 2026 Gemma 4 source](2026-04-02-gemma-4-aicore-dev-preview.md) claimed "up to 60% less battery" without specifying the path. **This article clarifies: "when running on the TPU."** TPU-specific claim — does NOT generalize to CPU or GPU paths.

### "Up to 4× faster than previous versions"

Same headline claim as Apr 2 source. This article validates with concrete data: 19.14 / 9.6 = ~2× — short of the "up to 4×" headline but in the ballpark for typical workloads (the "up to" framing leaves room for best-case workloads exceeding 2×).

### Capability claims (consistent with Apr 2 source)

- Improved reasoning, math skills, time understanding, image capabilities
- Multimodal: text, image, audio (per Apr 2 source; not re-stated explicitly here)

### Upcoming features (FIRST SOURCING — partly)

- **Tool calling** — was implied via FunctionGemma 270m in May 2026 Gallery README but not explicit for Nano 4
- **Structured outputs** — first wiki sourcing for Nano 4 specifically
- **System prompts** — first wiki sourcing for Nano 4
- **Thinking mode** — **first wiki sourcing of "thinking mode" for Nano**. Chain-of-thought reasoning capability. Aligns with broader industry trend (DeepSeek-R1 reasoning model in MLPerf v5.1 from Sept 2025).

### Vendor support (consistent with Apr 2 source, with Exynos absence noted)

Article confirms Google + MediaTek + Qualcomm AI accelerators planned, **explicitly notes no Samsung Exynos**. Reinforces wiki's existing Exynos-NPU gap (open question: how Samsung Galaxy phones with Exynos in some regions access AICore / Nano).

## Notable details

- **Article publication: April 11, 2026** — **9 days after** the Apr 2 2026 Gemma 4 announcement. Tight news cycle: Google says "later this year" → tech press has benchmarks 9 days later. Implies Nano 4 was already in dev preview and accessible via the AICore Developer Preview app at the time of (or shortly after) the Apr 2 announcement.

- **Pixel 10 Pro XL** as test device — wiki had Pixel 10 (generic) and Pixel 10 Pro from prior sources. Pixel 10 Pro XL is the larger variant — first specific sourcing.

- **Robert Triggs / Android Authority** — first wiki sourcing of named tech-press journalist. Editorial precedent: tech-press authors get inline citations like academic paper authors, not standalone entities.

- **Verbosity caveat** is wiki-significant — Google's "up to 4× faster" headline measures token throughput; Android Authority shows actual user wall-clock time-to-completion can be **slower** than the prior generation due to verbosity overhead. **Throughput-as-metric is incomplete.** Worth incorporating into wiki's existing throughput sections.

- **Two-tier Nano 4 strategy** is a notable architectural shift from prior single-line Nano 1 → 2 → 3 progression. Combining with [Xiao et al. 2026 Nano 1/2 parameter sourcing](2026-02-09-xiao-mobile-llm-perf-paper.md), the parameter scaling pattern looks like:
  - Nano 1: 1.8B
  - Nano 2: 3.25B
  - Nano 4 Fast: ~2B (back down to Nano 1 era size)
  - Nano 4 Full: ~4B (slight upgrade from Nano 2)
  
  Pattern suggests Google has stopped strict parameter upscaling and moved to a **speed-vs-quality split** for Nano 4. Notable.

## Contradictions / agreements with other sources

- **Refines [Gemini Nano](../entities/gemini-nano.md):** Adds Nano 4 Fast / Full variants; Gemma 4 parameter counts; Tensor G5 TPU specifically; concrete Nano 3 + Nano 4 throughput; verbosity finding; thinking mode capability.
- **Refines [AICore Developer Preview](../entities/aicore-developer-preview.md):** Confirms Nano 4 is benchmarkable in the preview channel as of Apr 11 2026.
- **Refines [Apr 2 2026 Gemma 4 source](2026-04-02-gemma-4-aicore-dev-preview.md):** Resolves "B" suffix open question (= billion); clarifies "60% less battery" as TPU-specific; tightens Nano 4 launch arc from "later this year" → "real Apr 11."
- **Cross-corroborates [Xiao et al. 2026](2026-02-09-xiao-mobile-llm-perf-paper.md)'s Nano parameter-count sourcing.** Xiao gives Nano 1 = 1.8B / Nano 2 = 3.25B; this article gives Gemma 4 E2B = ~2B / E4B = ~4B. **Pattern: Google's Nano parameter range stayed in the 1.8 - 4B band across 4 generations.** Consistent.
- **Adjacent to [LLMaaS](../concepts/llmaas.md) concept page:** A two-tier Nano (Fast / Full) within the LLMaaS substrate has implications for the paradigm — apps may now choose between Fast and Full variants, complicating the "one shared LLM" framing slightly. Worth noting on the LLMaaS page if the two-tier pattern propagates.
- **No direct contradictions** with current wiki claims.

## Pages updated

- [Gemini Nano](../entities/gemini-nano.md) — major: Nano 4 in AICore Dev Preview (Apr 11 2026); Nano 4 Fast / Full variant naming + likely Gemma 4 E2B / E4B mapping; Gemma 4 parameter counts + memory footprints (resolves Apr 2 open question); concrete Nano 3 + Nano 4 throughput; Tensor G5 TPU specifically; verbosity/time-to-completion caveat; thinking mode + tool calling + structured outputs + system prompts upcoming features; Pixel 10 Pro XL device first sourcing.
- [AICore Developer Preview](../entities/aicore-developer-preview.md) — minor: Apr 11 2026 anchor that Nano 4 (Fast + Full) is benchmarkable in preview channel; partial resolution of "preview/stable channel mapping" open question (preview as of Apr 11 = Nano 4 builds).

## Inline mentions per no-stubs

- Robert Triggs (Android Authority journalist)
- Android Authority (tech press publication)
- Pixel 10 Pro XL (specific device variant)
- Tensor G5 + TPU (chip + accelerator type)
- Gemini Nano 4 Fast / Gemini Nano 4 Full (variant naming)
- "Thinking mode" (capability — concept-page candidate if more sources surface)
- Two-tier Nano strategy (architectural pattern — concept-page candidate if more sources surface)

## Editorial precedent set

**Wiki's first tech-press / journalism source.** Editorial guidelines:

- **Tech-press benchmarks reality-check vendor claims.** Google blog said "up to 4× faster" without baselines; Android Authority gives concrete 2× decode rate measured on real device — partial validation, partial caveat.
- **Tech-press cited as journalism**, not primary doc. Different epistemic weight from Google blogs (first-party) and academic papers (peer-reviewed). Use phrasing like "per Android Authority's testing" rather than declarative.
- **Tech-press is useful for early-availability data** that hasn't reached Google's official docs yet (Apr 2 forecast → Apr 11 benchmark).
- **Tech-press journalists get inline citations** like academic paper authors; no standalone entity per no-stubs.
- **Source-type diversity expansion noted** in overview/log: Google + MLCommons + ETH Zurich + UCM Spain + Peking/BUPT/Tsinghua + Sun Yat-Sen/Nanjing + Android Authority = 6 source-type clusters across 40 sources.

## Quotes (verbatim or near-verbatim from extraction)

- "improved reasoning, math skills, time understanding, and image capabilities"
- "up to 4x speedier than previous versions"
- "consumes up to 60% less battery when running on the TPU"
- Nano 4 Fast is "more verbose," producing 50% more text or double for same queries
- Actual time-to-completion: Nano 4 Fast sometimes slower than Nano 3 despite higher token rate
- Upcoming: tool calling, structured outputs, system prompts, thinking mode planned
