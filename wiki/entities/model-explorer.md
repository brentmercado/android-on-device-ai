---
title: Model Explorer
type: entity
created: 2026-05-02
updated: 2026-05-02
sources: [sources/2024-05-io-google-ai-edge-session-transcript.md, sources/2026-05-02-github-google-ai-edge-org.md]
tags: [google, google-ai-edge, model-explorer, tooling, visualization, debugging, python, colab]
---

# Model Explorer

Google's graph visualization and debugging tool for ML models. Part of the [Google AI Edge](./google-ai-edge.md) tooling stack. **Publicly released at Google I/O 2024 (May 2024)** after extensive Google-internal use. Distributed as a Python package; runs in Colab or standalone via pip + browser UI.

## What it is

Per the [Google I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md):

> "Model Explorer gives you better visibility into model behavior. And better visibility means you can work faster, more accurately, and more collaboratively."

Designed from the ground up to handle the scale of modern on-device models — including LLMs with thousands of nodes. Aaron Karp (Google AI Edge platform team) introduced the tool with three primary use cases:

1. **Conversion validation** — after converting a model from one framework to another (e.g., PyTorch → TFLite), validate that the architecture looks expected and data flows correctly between nodes.
2. **Quantization preparation** — identify computationally expensive nodes that are good quantization candidates.
3. **Performance + accuracy debugging** — overlay benchmarking and quality-debug data per node on the model graph.

## Public release

- **2024-05 (Google I/O 2024):** publicly released. Previously Google-internal. Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md), Aaron Karp announced: "Google engineers across the company use Model Explorer every day. And this week, we're so excited that we're making it publicly available."

## Distribution and architecture

- **Python package** — installable via pip.
- **Two usage modes:**
  - **Inside Colab** — interactive in notebook. Imports + visualize call.
  - **Standalone** — install via pip, run startup command, opens in browser. Works against models on local file system.
- **Repo:** `github.com/google-ai-edge/model-explorer` (per the [Google AI Edge org page](../sources/2026-05-02-github-google-ai-edge-org.md)). **JavaScript primary language; 1,458⭐, 150 forks** (May 2026 fetch).

## Capabilities

Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md):

- **Cross-framework input support:** "Whether you start with TensorFlow, PyTorch, Jax, or any other framework, as long as you can export your model into one of the formats up on here on the screen, you can view it in Model Explorer."
- **Scale tested:** graphs containing **up to 50,000 nodes** "and it still runs buttery smooth." Reference data point: Gemma 2B has "almost 2,000 nodes."
- **Per-node features:**
  - Node-by-node benchmarking data overlay.
  - Sort nodes by execution time.
  - Visual highlighting of slow/expensive nodes.
  - Click-to-zoom into specific nodes within graph.
  - Tensor shape overlay on edges.
  - Node search.
- **Graph navigation:**
  - Layers collapsed by default for orientation on initial load.
  - Layer flattening for sequential models.
- **Convenience features:**
  - Bookmark views and return later.
  - PNG export.
- **Bring-your-own data:** users can overlay arbitrary node-by-node data on the model graph (demoed with XNNPACK on/off benchmarking comparison for MobileNetV3).

## Production users (sourced testimonials)

Per the [I/O 2024 transcript](../sources/2024-05-io-google-ai-edge-session-transcript.md):

- **Waymo** — "Model Explorer is a daily essential for Waymo's ML infra team and model building teams." First wiki sourcing of Waymo as a Model Explorer user.
- **Google Silicon team** — "Model Explorer's accelerated workflow allows us to swiftly address bottlenecks, leading to the successful launch of multiple image speech and LLM use cases, especially Gemini Nano on Pixel devices." **First wiki sourcing of "Google Silicon team" by name** — they're the team responsible for Gemini Nano's Pixel deployment and use Model Explorer specifically for bottleneck identification during Nano deployment.

## Demo example (XNNPACK speedup, MobileNetV3)

Aaron's I/O 2024 demo showed concrete CPU-acceleration speedup data through Model Explorer's node-by-node benchmark overlay:

- Without XNNPACK: ~20ms inference on MobileNetV3.
- With XNNPACK: ~2ms inference on MobileNetV3.
- **~10× speedup.** Per-node breakdown surfaced 2D convolution nodes as the most expensive (1-2ms each) — small individually but significant for batched workloads ("imagine you're running inference over a stack of 1,000 photos").

This is the wiki's first concrete sourcing of:
- **XNNPACK** (Google's CPU-acceleration library for TFLite/LiteRT) by name.
- An XNNPACK speedup metric on a specific model.
- MobileNetV3 as a wiki-relevant model.

## Position in the stack

Tooling layer (alongside [AI Edge Quantizer](./litert.md#tooling)), distinct from runtime ([LiteRT](./litert.md), [LiteRT-LM](./litert-lm.md)) or APIs ([MediaPipe Tasks](./mediapipe-tasks.md), [GenAI APIs](./genai-apis.md)).

```
Authoring (TF / PyTorch / Jax)
       ↓
   Model file (.tflite / .litertlm / others)
       ↓
[Model Explorer]   ← visualize / debug / quantization-prep (this entity)
       ↓
LiteRT / LiteRT-LM ← runtime
       ↓
Hardware (CPU / GPU / NPU)
```

## Open questions

- **Roadmap beyond I/O 2024:** Aaron noted "we're excited to add more comprehensive benchmarking and debugging features in the future." Specific roadmap items not enumerated.
- **Supported file formats** — transcript references "the formats up on here on the screen" without listing them. Cross-framework but specific format list not in the verbal content.
- **Maintenance status (May 2026)** — repo metrics (1,458⭐, JavaScript, May 2026 active per [org page fetch](../sources/2026-05-02-github-google-ai-edge-org.md)) suggest continued maintenance, but no specific roadmap or release-cadence data sourced.
- **Integration with other Google AI Edge tools** — does Model Explorer integrate with Acceleration Service API or AI Edge Quantizer outputs? Not addressed.
- **Web/cloud version** — currently Python+browser; no SaaS version mentioned in any source.

## Key facts

- **Public release:** 2024-05 at Google I/O 2024 (previously Google-internal).
- **Distribution:** Python package, Colab + standalone modes.
- **Repo:** `github.com/google-ai-edge/model-explorer` (JavaScript primary, 1,458⭐ at May 2026 fetch).
- **Cross-framework support:** TensorFlow, PyTorch, Jax (and others via export).
- **Tested scale:** up to 50,000 nodes.
- **Production users:** Waymo, Google Silicon team (Pixel Nano deployment).
- **Common use cases:** conversion validation, quantization candidate identification, performance/accuracy debugging.

## See also
- [Google AI Edge](./google-ai-edge.md) — umbrella brand parent.
- [LiteRT](./litert.md) — runtime; Model Explorer commonly used to debug LiteRT models post-conversion.
- [AI Edge Quantizer](./litert.md#tooling) — sibling tooling for quantization (no dedicated wiki page).
- [Gemini Nano](./gemini-nano.md) — Google Silicon team uses Model Explorer specifically for Nano-on-Pixel bottleneck identification.

## Sources
- [Google I/O 2024 session TRANSCRIPT — Generative AI on mobile and web with Google AI Edge](../sources/2024-05-io-google-ai-edge-session-transcript.md) — primary source: public release announcement, capabilities, Waymo + Google Silicon team testimonials, XNNPACK demo, distribution mechanics.
- [google-ai-edge GitHub organization page (fetched 2026-05-02)](../sources/2026-05-02-github-google-ai-edge-org.md) — repo metrics: JavaScript, 1,458⭐, 150 forks, active May 2026.
