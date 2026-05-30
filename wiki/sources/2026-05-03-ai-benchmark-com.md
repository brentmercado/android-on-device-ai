---
title: AI-Benchmark.com (ETH Zurich mobile AI benchmark)
type: source
created: 2026-05-03
updated: 2026-05-03
sources: []
tags: [ai-benchmark, eth-zurich, mobile, benchmark, third-party, non-google, non-mlcommons, academic, qualcomm, mediatek, apple, tensor, snapdragon, dimensity]
---

# AI-Benchmark.com (ETH Zurich mobile AI benchmark)

## Citation

- **URL:** `https://ai-benchmark.com/`
- **Institution:** ETH Zurich, Switzerland
- **Founded:** ~2018 (per copyright "2018–2026")
- **Fetched:** 2026-05-03 via WebFetch extraction (homepage / overview only; `tests.html` full task breakdown and `ranking.html` full rating table NOT extracted)
- **Raw snapshot:** [`raw/2026-05-03-ai-benchmark-com.md`](../../raw/2026-05-03-ai-benchmark-com.md)

## TL;DR

**High-yield source.** First **academic-origin** source in the wiki, and first concrete cross-vendor mobile-AI performance comparison. Source-type diversity is now: Google (29) + MLCommons (5) + ETH Zurich (1).

**Many wiki-new chip SKUs and specific devices first sourced:**
- **Chips:** Snapdragon 8 Elite Gen 5, Snapdragon 8 Elite, Dimensity 9500, Dimensity 9400+ / 9400, Apple A19 Pro / A18 Pro / A17 Pro, **Tensor G4** (wiki had Tensor G3 only).
- **Specific OEM devices:** Honor Magic8 Pro, vivo X300 Pro, Oppo Find X9 Pro, Asus ROG Phone 9, iPhone 17 Pro, iPhone 16 Pro.

**Important methodology caveat:** Tensor G4 (Pixel 9 Pro) scores 1,172 vs Snapdragon 8 Elite Gen 5 (Honor Magic8 Pro) scoring 24,555 — a ~20× gap. **Wiki records this factually but does NOT overclaim the cause.** AI-Benchmark's specific runtime / delegate use is not visible on the homepage. The gap may reflect (a) real performance, (b) methodology that disadvantages Tensor (e.g., not using AICore-optimized paths), or (c) configuration. Google's own Pixel 9 Pro Nano numbers (510 tok/s prefill, 11 tok/s decode from May 2025 launch blog) are LLM-specific and may exercise different accelerator paths.

**No LLM workloads visible on AI-Benchmark homepage** — same gap pattern as MLPerf Mobile v5.0. Three workloads named: Face Recognition, Image Classification, Image Enhancement. Vision-only.

## Filed thin (homepage only)

The full benchmark suite likely has more workloads than the three named on the homepage; `tests.html` would surface them. Per the established low-yield-deep-dive editorial precedent, this source page captures what's actually in the homepage fetch without speculating about deeper content.

## Key claims

### Site identity

- **AI-Benchmark.com** from **ETH Zurich** (Switzerland).
- **Founded ~2018** per copyright "2018–2026" — long-running benchmark (8+ years).
- Mobile-AI focused; Android primary, iOS supported.
- Lead authors not visible on homepage.

### Top device rankings (homepage visible)

| Rank | Device | Chip | Score |
|---|---|---|---|
| 1 | Honor Magic8 Pro | **Snapdragon 8 Elite Gen 5** (16GB) | 24,555 |
| 2 | vivo X300 Pro | **Dimensity 9500** (16GB) | 22,633 |
| 3 | Oppo Find X9 Pro | **Dimensity 9500** (16GB) | 21,890 |
| ... | Asus ROG Phone 9 | **Snapdragon 8 Elite** (16GB) | 13,557 |
| ... | iPhone 17 Pro | **Apple A19 Pro** | 10,672 |
| ... | Pixel 9 Pro | **Tensor G4** | 1,172 |

**Score type:** Composite AI-Benchmark scores — dimensionless aggregate across face recognition + image classification + image enhancement workloads. Not tokens/sec or any specific metric.

### Wiki-new chip SKUs first sourced

| Chip | Generation | Wiki status |
|---|---|---|
| Snapdragon 8 Elite Gen 5 | Latest Qualcomm flagship | First wiki sourcing |
| Snapdragon 8 Elite | Predecessor | First wiki sourcing |
| MediaTek Dimensity 9500 | Latest MediaTek flagship | First wiki sourcing of specific Dimensity SKU |
| MediaTek Dimensity 9400+ / 9400 | Prior generation | First wiki sourcing |
| Apple A19 Pro | Latest Apple flagship | First wiki sourcing (out of CLAUDE.md primary scope but adjacent) |
| Apple A18 Pro / A17 Pro | Prior generations | First wiki sourcing |
| Tensor G4 | Pixel 9 / 9 Pro chip | First wiki sourcing (wiki had Tensor G3 from May 2024 I/O 2024 only) |

### Wiki-new specific OEM devices first sourced

- **Honor Magic8 Pro** — first specific Honor device (wiki had brand-level Honor only from Apr 2026 ML Kit hub)
- **vivo X300 Pro** — first specific vivo device
- **Oppo Find X9 Pro** — first specific Oppo device
- **Asus ROG Phone 9** — first ASUS / ROG mention
- **iPhone 17 Pro / iPhone 16 Pro** — first wiki sourcing of specific iPhone devices (out of CLAUDE.md primary scope but adjacent)

### Workloads (limited visibility)

Three workloads named on homepage:
- **Face Recognition**
- **Image Classification**
- **Image Enhancement**

**No LLM benchmarks visible.** Vision-only focus. Adds to wiki's pattern: AI-Benchmark and MLPerf Mobile v5.0 are both vision-heavy mobile benchmarks without LLM workloads.

Full task breakdown lives in `tests.html` (not extracted). Specific model architectures (MobileNet, ResNet, etc.) not enumerated on homepage.

### Mobile app

- **Android Play Store:** `org.benchmark.demo`. **Publicly downloadable.**
- **Second public-access mobile-AI benchmark** in the wiki (alongside MLPerf Mobile app from July 2025).

### Linked resources (navigation only)

- `tests.html` — task details
- `ranking.html` — full rating table
- `news.html` — updates
- `research.html` — academic / research (external link)
- `download.html` — app / resource downloads
- `burnout-benchmark.com` — sibling benchmark

## CRITICAL methodology caveat

**Tensor G4 (Pixel 9 Pro) scoring 1,172 vs Snapdragon 8 Elite Gen 5 (Honor Magic8 Pro) scoring 24,555 is a ~20× gap.** Wiki records this score factually but does NOT assert "Tensor G4 is 20× slower on AI."

Possible explanations:
- (a) Real performance gap on AI-Benchmark vision workloads
- (b) Test methodology disadvantages Tensor (does AI-Benchmark use AICore? Google's optimized TFLite GPU / NPU delegates? Or generic TFLite CPU paths?)
- (c) Configuration / test-execution issue specific to Pixel 9 Pro

**Critical context:**
- AI-Benchmark workloads are vision-only (face recognition, image classification, image enhancement).
- Wiki has Google's own Pixel 9 Pro Nano LLM numbers (510 tok/s prefill, 11 tok/s decode from [May 2025 launch blog](./2025-05-20-on-device-genai-apis-blog.md)).
- The two benchmarks (AI-Benchmark vision vs Google's LLM throughput) test different workloads on potentially different accelerator paths.
- AI-Benchmark's specific runtime / delegate identification is NOT visible on the homepage. Without that detail, vendor-vs-vendor comparison is hard to interpret cleanly.

**Wiki stance:** record the AI-Benchmark scores as a third-party data point with the methodology hedge. Don't propagate "Tensor G4 is much slower" as a wiki claim.

## Notable details

- **First academic-origin source** in the wiki. ETH Zurich (Swiss Federal Institute of Technology) is a major academic CS / engineering institution. Adds source-type diversity beyond Google + MLCommons.
- **8+ year history** (2018–2026) — long-running benchmark with established reputation in mobile AI evaluation.
- **Dimensity 9500 strong showing** — two top-3 devices use it (vivo X300 Pro, Oppo Find X9 Pro). MediaTek competitive with Qualcomm at the top.
- **Apple chips mid-ranking** — A19 Pro at 10,672 (~50% of top Snapdragon 8 Elite Gen 5 score). Notable that Apple A19 Pro doesn't dominate AI-Benchmark despite Apple's chip-design reputation.
- **Tensor G4 last** of named flagship chips in the visible rankings. The methodology question matters here.
- **Vision workloads only** — three workloads named, no LLM, no audio. Same vision-heavy pattern as MLPerf Mobile.
- **OEM device sourcing now broadened.** Wiki had OEM brand mentions from May 2025 ML Kit launch (13 brands: Honor, iQOO, Motorola, OnePlus, OPPO, POCO, realme, Samsung, vivo, Xiaomi); now specific device SKUs sourced for some of those brands.

## Contradictions / agreements with other sources

- **Refines wiki's chip-vendor framing.** Prior wiki sourcing had multi-vendor support at brand level (Google + MediaTek + Qualcomm per May 2025 launch); now specific SKUs available.
- **Cross-vendor performance numbers contradict the wiki's framing of "performance numbers are vendor-controlled."** Reality: AI-Benchmark provides a neutral cross-vendor comparison... BUT methodology-contingent. So the wiki's "vendor-controlled" framing on LLM numbers (which AI-Benchmark doesn't test) still holds.
- **Tensor G4 underperformance NOT corroborated by other sources.** Google's own throughput numbers (Pixel 9 Pro 11 tok/s decode for Nano) suggest Tensor G-series is competitive on its own workloads. The discrepancy is workload + methodology dependent.
- **No LLM workloads** — adds to MLPerf Mobile v5.0 pattern. Two third-party mobile benchmarks both lack LLM coverage.
- **Adds Apple chip family** to wiki's chip inventory — out of CLAUDE.md primary scope (CLAUDE.md is Android focused) but useful adjacent context.

## Pages updated

- [Gemini Nano](../entities/gemini-nano.md) — major: Tensor G4 first sourced; AI-Benchmark cross-vendor comparison data point with methodology caveat.
- [AICore](../entities/aicore.md) — minor: AI-Benchmark doesn't appear to use AICore (Google-specific runtime); workloads vision-only on AI-Benchmark, not LLM.
- [LiteRT](../entities/litert.md) — minor: AI-Benchmark as third-party mobile-AI benchmark with Play Store app; runtime not specified by AI-Benchmark.

## Inline mentions per no-stubs

- AI-Benchmark / ETH Zurich (third-party benchmark, long-running 2018+)
- Snapdragon 8 Elite Gen 5, Snapdragon 8 Elite (Qualcomm SKUs)
- Dimensity 9500, 9400+, 9400 (MediaTek SKUs)
- Apple A19 Pro / A18 Pro / A17 Pro (Apple chips — adjacent CLAUDE.md scope)
- Tensor G4 (Google chip — wiki had Tensor G3 only)
- Honor Magic8 Pro, vivo X300 Pro, Oppo Find X9 Pro, Asus ROG Phone 9, iPhone 17 Pro, iPhone 16 Pro (specific devices)

## Quotes (verbatim where extracted)

- **Site identity:** "AI-Benchmark" / "ETH Zurich"
- **Copyright line:** "2018–2026"
- (No other clean verbatim quotes were extracted from this fetch — the homepage is rankings + navigation, not prose.)
