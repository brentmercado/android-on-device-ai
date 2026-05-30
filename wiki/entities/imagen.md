---
title: Imagen
type: entity
created: 2026-05-01
updated: 2026-05-01
sources: [sources/2026-05-01-android-developer-ai-landing.md]
tags: [google, imagen, cloud, image-generation]
---

# Imagen

Google's cloud image-generation model. On the [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md), Imagen is grouped with [Gemini Pro](./gemini-pro.md) and [Gemini Flash](./gemini-flash.md) as one of the flagship cloud models accessible from Android apps via [Firebase AI](./firebase-ai.md).

> **Scope note:** Wiki is focused on Android on-device AI. Imagen is cloud-only and is included to map the cloud counterpart of the Android AI portfolio.

## What it is

The landing page describes Imagen only as "image generation," accessed via Firebase AI. No version, modality detail, resolution, prompt-API shape, or pricing.

## On the Android dev landing page

- Categorized as **cloud**.
- Co-listed with Gemini Pro and Gemini Flash (incl. Nano Banana) under Firebase AI.
- Notably, this is **the only on-device-AI portfolio model with no on-device counterpart**: image generation appears to be cloud-only on Android per this page (Gemini Nano is text + image *understanding*, not generation).

## Open questions

- **Which Imagen version** is current via Firebase AI? Imagen 3? Imagen 4?
- **Capabilities:** text-to-image only, or also image editing / inpainting / variations?
- **Resolution, generation latency, pricing** — none specified.
- **Relationship to Nano Banana** — both do image generation via Firebase AI. Are they distinct models with different trade-offs (Imagen for high-fidelity, Nano Banana for fast/cheap)? Not addressed.

## See also
- [Firebase AI](./firebase-ai.md)
- [Gemini Flash](./gemini-flash.md) — also offers image generation via the Nano Banana capability.

## Sources
- [Android developer AI landing page](../sources/2026-05-01-android-developer-ai-landing.md)
