---
title: AICore
type: entity
created: 2026-05-01
updated: 2026-05-03
sources: [sources/2026-05-01-google-ai-edge-landing.md, sources/2026-05-01-android-developer-ai-landing.md, sources/2026-05-01-android-developer-gemini-nano.md, sources/2026-05-01-aicore-dev-preview.md, sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2025-08-22-latest-gemini-nano-blog.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-30-ml-kit-genai-overview.md, sources/2026-04-30-ml-kit-genai-summarization-android.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2026-04-21-litert-overview.md, sources/2026-04-29-android-developer-ai-custom.md, sources/2026-01-28-litert-universal-framework-blog.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md, sources/2026-05-03-ai-benchmark-com.md, sources/2018-10-15-ai-benchmark-paper.md, sources/2025-11-17-gherasim-android-hw-optimization-paper.md, sources/2024-03-18-yin-llmaas-paper.md, sources/2026-04-02-android-developers-gemma-4-agentic.md]
tags: [google, android, aicore, on-device, gemini-nano, gemma-4, system-service, private-compute-core, mediatek, qualcomm, llmaas]
---

# AICore

An Android service that hosts and manages AI foundation models on-device — including [Gemini Nano](./gemini-nano.md). The model-hosting half of the on-device GenAI stack **on Android phones specifically**. Built on **[Private Compute Core](./private-compute-core.md)** principles, with **[Private Compute Services](./private-compute-services.md)** as its only conduit for internet access.

> **Academic framing (Yin et al., March 2024):** AICore is **the canonical exemplification of the [LLMaaS (LLM as a System Service)](../concepts/llmaas.md) paradigm**, per the [Yin et al. 2024 paper](../sources/2024-03-18-yin-llmaas-paper.md) from Peking University / BUPT / Tsinghua AIR. The paper, which coins the LLMaaS term, explicitly cites AICore: *"An exemplification of LLMaaS paradigm is the recently released Android AICore, a standalone LLM system service that is already in use by several Google apps for on-device summarization and Gboard smart reply."* Wiki implication: AICore is not just a Google product — it is the empirical instance of an academic mobile-AI paradigm. See the [LLMaaS concept page](../concepts/llmaas.md) for the rationale (feasibility, memory efficiency, hardware-OS coordination) and the central technical challenge (KV cache context management).

> **Source-text inconsistency flag (2025-05 I/O transcript):** Caren Chang's verbatim AICore section in the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) contains an internally inconsistent statement on internet access: "AICore can directly access the internet. Any requests to download models or other information are routed through private compute service, a separate companion APK." The first sentence contradicts the second sentence and contradicts the wiki's other unambiguous source ([2026-05-01 Gemini Nano dev page](../sources/2026-05-01-android-developer-gemini-nano.md), which clearly states AICore CANNOT directly access internet — PCS brokers all internet). Treat the first sentence of Caren's transcript section as a transcription/speaking error. Wiki preserves the PCC-architectural-correctness from the dev-page source. Recorded here as an editorial precedent: when a source-text statement contradicts itself within two sentences AND contradicts other sources, flag the inconsistency rather than silently propagating it into the wiki.

> **Third-party benchmarks don't exercise AICore.** Per the [AI-Benchmark.com (ETH Zurich) source (May 2026)](../sources/2026-05-03-ai-benchmark-com.md), AI-Benchmark tests vision workloads (face recognition, image classification, image enhancement) on mobile devices but **does not appear to route through AICore** — workloads are vision-only (no LLMs), and AI-Benchmark's runtime / delegate use is not visible. AICore is the Android-phone Nano substrate for Google's GenAI APIs; third-party benchmarks like AI-Benchmark and MLPerf Mobile presumably hit different runtime paths (TFLite, NNAPI, or vendor SDKs). The wiki has no concrete sourcing on whether third-party benchmarks could route through AICore even in principle.
>
> **Pattern reinforced by academic studies.** The [Nov 2025 Gherasim & García Sánchez paper](../sources/2025-11-17-gherasim-android-hw-optimization-paper.md) is a comprehensive on-device AI evaluation on a Samsung Galaxy Tab S9 (Snapdragon 8 Gen 2) — and **does not mention AICore at all**. Pure LiteRT-based custom-ML evaluation. Confirms wiki's pattern: academic / third-party / custom-model work happens on LiteRT, while AICore is exclusively the Google-controlled GenAI APIs path on Android phones. Two non-overlapping Android AI ecosystems: AICore (Google, GenAI-API-locked) vs LiteRT (open, custom-model-friendly).

## Historical context: vendor SDKs and NNAPI predate AICore

Per the [Ignatov et al. 2018 paper](../sources/2018-10-15-ai-benchmark-paper.md), the "unified Android AI runtime" goal that AICore + ML Kit GenAI APIs serve today has predecessors:

| SDK / API | Vendor | Year | Role |
|---|---|---|---|
| **SNPE (Snapdragon Neural Processing Engine)** | Qualcomm | May 2016 | Qualcomm's pre-QNN AI SDK |
| **HiAI Mobile Computing Platform SDK** | Huawei | Late 2017 | Kirin NPU access; Cambricon IP-based |
| **MediaTek NeuroPilot SDK** | MediaTek | Early 2018 | Around TF Lite + NNAPI; Helio P60+ APU |
| **Arm NN SDK** | Arm | (~2017-2018) | Cross-vendor TF/Caffe/ONNX/TFLite parsers |
| **[NNAPI](./nnapi.md)** | Google | Android 8.1 (late 2017) | System-level C API; required vendor drivers |

AICore (~2023+) is the latest in this lineage of "single API for Android mobile AI hardware acceleration" attempts. Compared to NNAPI (the most direct predecessor), AICore is more opinionated — it focuses specifically on hosting Google's [Gemini Nano](./gemini-nano.md) and managing the Nano model lifecycle, rather than serving as a generic vendor-agnostic abstraction. Per the [Sept 2024 LiteRT rename announcement](../sources/2024-09-04-tensorflow-lite-is-now-litert-blog.md) and subsequent sources, NNAPI is functionally superseded — by LiteRT delegates for classical ML and AICore for Google's GenAI APIs.

The wiki's prior framing of AICore as "Google's on-device GenAI substrate" should be tempered with this 8+ year history of vendor-specific and NNAPI-based AI HA approaches that came before.

> **Scope note (May 2026):** AICore is **not** the universal Gemini Nano runtime. Per the [Jan 2026 LiteRT Universal Framework post](../sources/2026-01-28-litert-universal-framework-blog.md), Nano on **Chrome (web)** and **Pixel Watch** runs through [LiteRT-LM](./litert-lm.md), not AICore. AICore is specifically the Android-phone Nano substrate. The two runtimes serve the same underlying Nano model on different Google product surfaces.

> ## Reconciliation: distribution mechanism — partial, leaning (B) Mainline-style
>
> Two Google sources gave apparently incompatible accounts of how AICore is distributed and updated:
>
> - **Per [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md):** AICore implements the [Private Compute Core (PCC)](./private-compute-core.md) "Restricted Package Binding" principle, meaning "modifications can only be delivered via a full Android OTA."
> - **Per [ML Kit GenAI — AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md):** AICore is a Play Store app at package `com.google.android.aicore` (listing name "Android AICore (Beta)"), and developers opt into pre-release builds through a Play Store testing program.
>
> The [Apr 2026 Summarization API page](../sources/2026-04-30-ml-kit-genai-summarization-android.md) adds significant evidence:
>
> - `CONNECTION_ERROR (601)` recovery is **"Updating AICore app then reinstalling your app should fix it"** — implies the AICore app is independently updateable from full Android OTAs.
> - `FEATURE_NOT_FOUND (606)` says **"device usually updates within a few minutes to a few hours"** — implies progressive / staged rollout, not synchronous OTA delivery.
> - The 13-OEM device list ([Apr 2026 hub](../sources/2026-04-30-ml-kit-genai-overview.md): Samsung, OnePlus, Xiaomi, etc.) means AICore reaches non-Google devices, which would be hard to do via Pixel-only OTAs.
>
> **Best-supported hypothesis (still not declaratively confirmed):**
>
> - **(B) Mainline-style updatable system component.** AICore is a system service that ships through Play (or a Play-Services-style channel) on supported OEM devices, with Google managing rollout cadence ("a few minutes to a few hours"). The "OTA-only" claim from the Gemini Nano deep-dive page was either loose phrasing for "OTA-or-Mainline" or specifically describing the security-isolation invariant rather than the distribution mechanism.
>
> Other hypotheses now less likely:
>
> - **(A) Channel split** (production OTA + Beta Play) — possible but doesn't explain the "update AICore app" recovery advice for production users on the Summarization page.
> - **(C) Doc imprecision** — partially true regardless; the "OTA only" framing in the Gemini Nano deep-dive is at minimum imprecise.
>
> **Wiki stance:** the contradiction is no longer a stalemate. (B) is the leading reading, but no source explicitly declares "AICore is a Mainline module." Full resolution still awaits `developer.android.com/ai/aicore` or equivalent definitive doc. The reconciliation callout is preserved for transparency.
>
> **Additional plausibility evidence (May 2026):** [LiteRT](./litert.md) is now sourced as using a similar pattern — runtime + delegates distributed via Google Play services explicitly to "minimize impact to your app's binary size" (per [/ai/custom](../sources/2026-04-29-android-developer-ai-custom.md)). This isn't direct evidence about AICore, but it confirms Google has a working architectural pattern for distributing platform-style runtime components via Play-services-style channels on Android. AICore using a similar pattern would be unsurprising. Strengthens (B) without resolving it.

## What it is

Per the [Gemini Nano dev page](../sources/2026-05-01-android-developer-gemini-nano.md) and the [AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md):

- **Android service** that "manages AI foundation models" (plural — implies a Nano-plus future). Today it hosts Nano; tomorrow it may host more.
- **Hardware-accelerated execution** — leverages "device hardware" for low inference latency. Specific accelerators not named.
- **Has a user-facing app surface.** "Android AICore (Beta)" carries Settings (including a "Bypass quota limits" toggle, Pixel-only) and an in-app **model picker** that lets the user choose between concurrent Nano builds (preview vs. stable).
- **Built-in safety features** — input safety signals and output safety signals processing.
- **Request isolation** — "AICore is built to isolate each request and doesn't store any record of the input data or the resulting outputs after processing them to protect user privacy" (consistent across both deep sources).
- **Multi-app integration:** "all apps on the device that use AICore" share the same instance.

## Position in the stack

```
App
  ↓ calls
ML Kit GenAI APIs        ← documented developer call site
  ↓
AICore                   ← Android service (this page); hosts the model in-process
  ↓ for any internet ↓
Private Compute Services ← open-source broker (the only path to the network)
  ↓
Gemini Nano (in-process inside AICore)
```

## Hardware acceleration

The [May 2025 launch post](../sources/2025-05-20-on-device-genai-apis-blog.md) names the AICore-target accelerator vendors **at the ML Kit GenAI APIs launch**:

> "GenAI APIs are available on Android devices using optimized **MediaTek Dimensity, Qualcomm Snapdragon, and Google Tensor** platforms through AICore."

The [Apr 2026 Gemma 4 source](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) restates the same vendor list. **Multi-vendor support has been in place since at least May 2025.** Specific chip SKUs (Snapdragon, Dimensity, Tensor G5/G6) are not named in either source. No source details how AICore actually integrates with vendor NPU SDKs (Qualcomm QNN / AI Engine SDK, MediaTek NeuroPilot, Samsung Exynos NPU SDK).

### Parallel runtime paths to vendor NPUs

[LiteRT](./litert.md) — Google's other on-device runtime — has its own delegate framework with **direct vendor NPU integration** for Qualcomm and MediaTek (per the [Apr 2026 LiteRT overview](../sources/2026-04-21-litert-overview.md)). These appear to be **two parallel runtime paths**, not stacked:

- **AICore path:** developer calls [GenAI APIs](./genai-apis.md) → AICore (Google-managed) → Gemini Nano on vendor NPU. Used for Google's flagship Nano model.
- **LiteRT path:** developer calls LiteRT's `CompiledModel` API → LiteRT delegate framework → vendor NPU directly. Used for app-shipped custom or open-weight models.

Different developer audiences, different distribution mechanisms, different SDKs — but both ultimately target the same vendor NPU silicon (Qualcomm Hexagon, MediaTek APU, Google Tensor). Whether they share any runtime substrate code below the API layer is not sourced.

### CPU fallback (non-AICore devices)

For devices without AICore, the Apr 2026 source documents an explicit fallback path: models "will initially run on a CPU implementation… not representative of final production performance." This fallback is exposed to developers through the [AI Edge Gallery](./ai-edge-gallery.md) Play Store app at `com.google.ai.edge.gallery`, which lets developers test the same models on non-AICore hardware (knowing the timing and battery characteristics won't match production).

## Privacy architecture

AICore implements [Private Compute Core (PCC)](./private-compute-core.md) principles. The Gemini Nano dev page names two:

- **Restricted Package Binding** — AICore is isolated from most packages on the device. Modifications "can only be delivered via a full Android OTA." (See reconciliation note above re: distribution.)
- **Indirect Internet Access** — AICore has no direct network access. All outbound network requests (model downloads, updates) route through [Private Compute Services (PCS)](./private-compute-services.md), an open-source companion APK.

The PCS routing claim does not appear contested by the preview-program source.

## Distribution and lifecycle

- **Manages Gemini Nano distribution and updates** on Android. Apps don't bundle the model.
- Model downloads route through PCS.
- **Multiple concurrent Nano builds exist** — the AICore app's model picker offers a preview Nano alongside the stable one.
- **First-inference latency: ~1 minute** (model initialization). Subsequent inferences faster.
- **AICore itself**: see the reconciliation note above. The earlier "modifiable only via OTA" claim and the preview source's "Play Store testing program" claim need a resolving source.

## Quota & runtime constraints

The [Apr 2026 ML Kit GenAI hub](../sources/2026-04-30-ml-kit-genai-overview.md) is the canonical source for the runtime constraints.

- **Foreground-only execution.** "GenAI API inference is permitted only when the app is the top foreground application." Background use returns `ErrorCode.BACKGROUND_USE_BLOCKED`. **No background-service exception** — this is a hard architectural constraint.
- **Per-app inference quota** (short-period rate limit): rapid concurrent requests get `ErrorCode.BUSY`. Recommended retry strategy: exponential backoff.
- **Per-app battery quota** (long-duration / daily): exceeding the daily quota returns `ErrorCode.PER_APP_BATTERY_USE_QUOTA_EXCEEDED`.
- **Pixel-only developer bypass** for the BUSY rate limit: AICore Settings exposes a "Bypass quota limits" toggle on Pixel devices for testing.
- **No published numeric quotas** — the existence of rate and battery quotas is documented; the actual thresholds are not.

## Deployment scale (FIRST SOURCING)

Per the [Apr 2 2026 "Gemma 4: a new standard for local agentic intelligence" Android Developers Blog post](../sources/2026-04-02-android-developers-gemma-4-agentic.md) by Matthew McCullough (VP Product Management, Android Development):

> "Gemini Nano previously available on **140+ million devices**."

**Wiki implication for AICore:** Since AICore is the Android-phone Nano substrate (per wiki's existing framing), **140M+ Nano devices = 140M+ AICore deployments on Android phones** (cumulative across Nano 1/2/3 generations, prior to Nano 4 launch). **First sourced concrete AICore deployment scale across all 41 prior sources.**

For context: Pixel installed base is historically ~50-70M, so the bulk of 140M+ AICore deployments is non-Pixel OEMs across the [13-OEM device list](../sources/2026-04-30-ml-kit-genai-overview.md) (Samsung Galaxy S25/S26/Z Fold7, OnePlus, Xiaomi, vivo, OPPO, Honor, Motorola, iQOO, POCO, realme). **Reinforces the wiki's "AICore reaches non-Pixel devices via Mainline-style distribution" hypothesis (B)** — if AICore has reached 140M+ devices spanning 13 OEMs, the production-channel distribution mechanism must be platform-managed at Play-services / Mainline scale (not Pixel-only OTA).

## Non-Pixel device support (open question)

The [Apr 2026 ML Kit hub](../sources/2026-04-30-ml-kit-genai-overview.md) confirms 13 OEMs running the feature APIs (Samsung, OnePlus, OPPO, Xiaomi, vivo, Honor, Motorola, iQOO, POCO, realme, plus Google). The wiki has been treating AICore as a Google-platform-managed component; **how AICore reaches non-Google devices like a Samsung Galaxy S26 is not addressed by current sources**. Plausibilities:

- **AICore is a Mainline / Play-distributed module** that ships across OEMs via Play Services or similar (consistent with the Beta-app Play Store presence at `com.google.android.aicore`).
- **OEMs ship AICore as part of their Android customization** (analogous to Google Play Services preinstall agreements).
- **OEMs ship a vendor equivalent** that exposes the same ML Kit GenAI API surface but uses a different underlying service.

No source states which. This **deepens the unresolved distribution-mechanism contradiction** at the top of this page.

## Where it lives

- **Documented on the Android developer site** at `developer.android.com/ai/aicore` (referenced from the AI Edge landing page).
- **Characterized on `developer.android.com/ai/gemini-nano`** as a system service under PCC.
- **Available on Play Store** as `com.google.android.aicore` (Beta variant per the preview program).
- **Notably absent from the official Android AI landing page** (`developer.android.com/ai`) — consistent with AICore being a substrate, not a developer-facing API.
- Lives outside the [Google AI Edge](./google-ai-edge.md) brand surface (which is cross-platform).

## Historical note (Oct 2024 launch → 2025-08-22 nano-v3 launch)

At the [Oct 2024 broad-developer experimental-access launch](../sources/2024-10-01-gemini-nano-experimental-access-blog.md), the developer-facing SDK calling AICore was named **[AI Edge SDK](./ai-edge-sdk.md)** (Gradle artifact `com.google.ai.edge.aicore:aicore:0.0.1-exp01`). By the [Aug 2025 nano-v3 launch](../sources/2025-08-22-latest-gemini-nano-blog.md), Google's terminology had silently shifted to "ML Kit GenAI APIs" — see the [AI Edge SDK page](./ai-edge-sdk.md) for the lineage discussion. AICore itself is the consistent term across both eras for the model-hosting service (though the Aug 2025 post abstracts it entirely behind ML Kit and never names AICore explicitly).

### Earliest sourced AICore mention pushed back to March 2024

Per the [Yin et al. 2024 LLMaaS paper](../sources/2024-03-18-yin-llmaas-paper.md), AICore was already a "preview Android system service" in **March 2024** — ~7 months before the wiki's prior earliest anchor (Oct 2024 broad-developer experimental access via AI Edge SDK). The paper sources two production uses already in operation by March 2024:

- **Voice recorder** (Pixel Recorder) using AICore for transcript summarization. Wiki's prior anchor for Pixel Recorder using Nano was Aug 2024 — the LLMaaS paper pushes back to March 2024.
- **Gboard smart reply** using AICore. Wiki's prior anchor for Gboard using Nano was May 2025 (I/O 2025 transcript) — the LLMaaS paper pushes back to March 2024 (~14 months earlier).

Specifically the paper quotes: *"smart reply of Google Gboard calls LLM Service to realize 'generating reply suggestions based on the full context of a conversation, not just a single message.'"*

This is wiki's **first non-Google-published AICore mention** and the earliest sourced mention overall. The "preview" framing (March 2024) precedes all of: I/O 2024 limited Android developer access (May 2024), Oct 2024 broad-developer experimental access, May 2025 ML Kit GenAI APIs feature ship.

Devices that have run Nano via AICore (sourced):

- **Pixel 8 Pro** — Google internal apps (Recorder Aug 2024, TalkBack Sep 2024). Developer access on Pixel 8 Pro is not directly sourced.
- **Pixel 9 series** — first developer-facing devices at the Oct 2024 experimental-access launch. Pixel 9 Pro stayed on nano-v2 as of Aug 2025.
- **Pixel 10 series** — launched 2025-08-22 with **nano-v3** preinstalled. Pixel 10 Pro benchmarked.

No non-Pixel devices have been confirmed in any source so far.

## Key facts

- **Type:** Android service hosting AI foundation models.
- **Hosts:** AI foundation models (currently Nano; framed as plural).
- **Built on:** [Private Compute Core](./private-compute-core.md) principles.
- **Internet access:** indirect, only via [Private Compute Services](./private-compute-services.md).
- **Has a user-facing app:** "Android AICore (Beta)" with Settings and model picker.
- **Developer-preview program:** [AICore Developer Preview](./aicore-developer-preview.md) — opt-in via `aicore-experimental` Google Group + Play Store testing.
- **Developer-facing API:** none directly; developers call [GenAI APIs](./genai-apis.md) in [ML Kit](./ml-kit.md), which sit on top.

## Open questions

- **Distribution mechanism** — see reconciliation callout above. Production-channel distribution surface is unresolved.
- **Hardware-accelerator integration path:** does AICore go through NNAPI, vendor NPU SDKs (Qualcomm QNN, MediaTek NeuroPilot, Samsung Exynos NPU), or something else? Sources confirm Google/MediaTek/Qualcomm vendors but not the integration mechanism.
- **Specific non-Google chip SKUs:** MediaTek and Qualcomm vendors are sourced; no specific Dimensity / Snapdragon SKUs. No specific non-Google devices confirmed running AICore yet.
- **Other foundation models:** AICore "manages AI foundation models" plural. With Gemma 4 / Nano 4 in preview, the immediate roadmap is clear; the longer-term answer (other model families, third-party models) remains open.
- **AIDL / direct API:** is there a low-level AICore IDL that bypasses ML Kit GenAI APIs (for power users), or is ML Kit the only sanctioned path?
- **Quota numbers:** runtime quota exists but no actual rates are published.

## See also
- [AICore Developer Preview](./aicore-developer-preview.md) — the opt-in preview program.
- [GenAI APIs](./genai-apis.md) — documented developer call site that sits on top.
- [ML Kit](./ml-kit.md) — SDK hosting GenAI APIs.
- [Gemini Nano](./gemini-nano.md) — the foundation model AICore currently hosts.
- [Gemma](./gemma.md) — open-weights upstream of Nano (Gemma N → Gemini Nano N pipeline; Gemma 4 → Nano 4 in dev preview as of Apr 2 2026).
- [Private Compute Core](./private-compute-core.md), [Private Compute Services](./private-compute-services.md) — the privacy architecture.
- [Google AI Edge](./google-ai-edge.md) — cross-platform brand that names AICore as the Android substrate.

## Sources
- [Google AI Edge — landing page](../sources/2026-05-01-google-ai-edge-landing.md)
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md) — notable for **not** mentioning AICore.
- [Android developer — Gemini Nano deep-dive page](../sources/2026-05-01-android-developer-gemini-nano.md) — system-service framing, PCC principles, OTA-only claim.
- [ML Kit GenAI — AICore Developer Preview](../sources/2026-05-01-aicore-dev-preview.md) — Play Store distribution, preview-program enrollment, model picker, quota model.
- [Gemini Nano experimental access available on Android (blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — historical Oct 2024 launch context; AI Edge SDK was the developer SDK at launch; Pixel 9 was the launch device.
- [The latest Gemini Nano with on-device ML Kit GenAI APIs (blog, 2025-08-22)](../sources/2025-08-22-latest-gemini-nano-blog.md) — Pixel 10 + nano-v3 launch; AICore not mentioned by name (consistent with substrate framing).
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — first non-Google chip vendors named (MediaTek, Qualcomm); CPU fallback path documented for non-AICore devices.
- [Overview of the ML Kit GenAI APIs (developers.google.com hub, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-overview.md) — confirms "Android system service" characterization; foreground-only constraint; concrete error codes (`BUSY` / `PER_APP_BATTERY_USE_QUOTA_EXCEEDED` / `BACKGROUND_USE_BLOCKED`); 13 non-Google OEMs in the device support list.
- [GenAI Summarization API (developers.google.com / ML Kit, Android, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-summarization-android.md) — `CONNECTION_ERROR (601)` recovery via "update AICore app then reinstall your app" implies independent update mechanism; `FEATURE_NOT_FOUND (606)` "few minutes to a few hours" implies staged rollout; together they push toward (B) Mainline-style distribution.
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — first sourced confirmation of multi-chip-vendor AICore support (MediaTek/Qualcomm/Google) at the ML Kit GenAI APIs launch.
- [LiteRT overview (ai.google.dev / Google AI Edge, 2026-04-21)](../sources/2026-04-21-litert-overview.md) — establishes the parallel-runtime-paths picture: LiteRT has its own vendor NPU integration (Qualcomm, MediaTek) separate from the AICore-managed path.
- [Use LiteRT on Android (developer.android.com, 2026-04-29)](../sources/2026-04-29-android-developer-ai-custom.md) — LiteRT runtime distributed via Google Play services on Android. Architectural-plausibility evidence for AICore hypothesis (B) Mainline-style.
- [LiteRT: The Universal Framework for On-Device AI (Google Developers Blog, 2026-01-28)](../sources/2026-01-28-litert-universal-framework-blog.md) — clarifies AICore's scope: it's the Android-phone Nano substrate; LiteRT-LM serves Nano on Chrome and Pixel Watch.
- [Yin et al., "LLM as a System Service on Mobile Devices" (arXiv 2403.11805v1, March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — academic paradigm-naming source ("LLMaaS"); cites AICore as the canonical exemplification; pushes back wiki's earliest AICore "preview" anchor to March 2024 (~7 months before Oct 2024); confirms voice recorder + Gboard smart reply already using AICore by March 2024 (predates wiki's prior anchors by 5-14 months); wiki's first non-Google AICore mention.
- [Android Developers Blog — "Gemma 4: A new standard for local agentic intelligence" (April 2, 2026)](../sources/2026-04-02-android-developers-gemma-4-agentic.md) — Matthew McCullough (VP Product Management, Android Development); **first sourced concrete AICore deployment scale: 140+ million Gemini Nano devices** (cumulative across Nano 1/2/3 generations prior to Nano 4 launch); reinforces wiki's "AICore reaches non-Pixel devices via Mainline-style distribution" hypothesis (B) given the 13-OEM × 140M+ deployment scale.
