---
title: Prompt API (ML Kit GenAI)
type: entity
created: 2026-05-02
updated: 2026-05-03
sources: [sources/2026-01-28-ml-kit-genai-prompt-android.md, sources/2026-04-02-gemma-4-aicore-dev-preview.md, sources/2026-04-30-ml-kit-genai-overview.md, sources/2024-10-01-gemini-nano-experimental-access-blog.md, sources/2026-05-02-ml-kit-release-notes.md, sources/2025-05-20-on-device-genai-apis-blog.md, sources/2024-12-21-android-developer-ai-reference.md, sources/2025-05-io-google-gemini-nano-android-session-transcript.md, sources/2024-03-18-yin-llmaas-paper.md]
tags: [google, android, ml-kit, genai-apis, prompt-api, beta, multimodal, gemini-nano, gemma-4, llmaas, kv-cache]
---

# Prompt API (ML Kit GenAI)

The general-purpose, customizable on-device generative-AI API in the [ML Kit GenAI APIs](./genai-apis.md) family. Powered by [Gemini Nano](./gemini-nano.md) running through [AICore](./aicore.md). **Beta.** Distinct from the task-specific APIs (Summarization, Proofreading, Rewriting, Image Description) in that it accepts arbitrary prompts rather than a constrained task input.

> **Page status: thin on integration mechanics.** Gradle artifact (`com.google.mlkit:genai-prompt`) and version history are sourced from the [release notes](../sources/2026-05-02-ml-kit-release-notes.md). **Code mechanics, full API surface, per-API limits, and language coverage are still gaps** — they live on the per-API sub-pages (`/get-started`, `/prompt-design`, `/select-model`) which have not yet been ingested.

## Status

**Beta.** "This API is offered in beta, and is not subject to any SLA or deprecation policy" (per the [Prompt API overview hub](../sources/2026-01-28-ml-kit-genai-prompt-android.md)).

## Version history

Per the [ML Kit release notes](../sources/2026-05-02-ml-kit-release-notes.md) and the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md):

| Date | Version | Changes |
|---|---|---|
| **2025-05 (Google I/O 2025)** | (preview announcement) | **Prompt API publicly previewed at Google I/O 2025.** Per Sa-ryong Kang in the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md): "We are introducing a gen AI prompt API designed so you can focus on achieving results through well-crafted prompts. This will be available later this year." **5-month preview-to-ship arc** to the Oct 2025 alpha. The May 2025 launch event (May 14 four-feature ship + May 20 announcement blog + I/O 2025 unveiling session) covered only the four feature APIs; Prompt API was framed as forthcoming. |
| **2025-10-29** | `com.google.mlkit:genai-prompt:1.0.0-alpha1` | Initial Alpha launch — "Released GenAI Prompt API to generate text content based on a custom text-only or multimodal prompt." Migration moment from the AI Edge SDK namespace (`com.google.ai.edge.aicore:aicore`) to the ML Kit namespace. **Confirmed not in the [May 2025 ML Kit GenAI APIs launch](../sources/2025-05-20-on-device-genai-apis-blog.md)** — the May 2025 announcement covers only the four feature-specific APIs. The May 2025 I/O preview promised "later this year" and the Oct 29 ship date delivers exactly that — clean 5-month preview-to-ship arc. |
| **2026-01-28** | `1.0.0-beta1` | "Added support of explicit cache management feature" and "graduated…from Alpha to Beta." Same date the Prompt API hub doc page was last updated. |
| **2026-04-02** | `1.0.0-beta2` | "Added model selection support…which lets you specify the LLM version used by your app." Same date as the [Gemma 4 in AICore Developer Preview](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) blog. The `ModelReleaseTrack.PREVIEW` / `ModelPreference.FULL` API surface in that source ships in this version. |

The **Prompt API has been the most actively evolving** of the GenAI APIs — three releases in five months. The four feature-specific APIs (Image Description, Proofreading, Rewriting, Summarization) launched 2025-05-14 and have not been version-bumped since. Different evolution cadence.

## Modalities

Per the [Prompt API hub](../sources/2026-01-28-ml-kit-genai-prompt-android.md):

> "GenAI Prompt API accepts either a text input or a combined image and text input, and emits text output."

- **Input:** text **or** text + image.
- **Output:** text.
- **No audio input.** Audio routes through the separate Speech Recognition API. Per-API capability is narrower than the underlying [Gemini Nano](./gemini-nano.md) base model's full multimodal capacity (text/image/audio in).

## Use cases (sourced)

- Image understanding
- Translation
- Summarization (note: the standalone [Summarization API](./summarization-api.md) is the lower-effort path for this; Prompt API is for cases needing customization beyond `ONE_BULLET` / `TWO_BULLET` / `THREE_BULLET` output)
- Entity extraction
- Text classification

## OCR caveat

The [Prompt API hub](../sources/2026-01-28-ml-kit-genai-prompt-android.md) explicitly recommends a chained pattern for image-with-text use cases:

> "For best results, consider using the ML Kit Text Recognition API to first extract text from an image. Then, use Prompt API to further process the text with the context from the original image."

Implication: the Prompt API isn't great at raw OCR despite multimodal capability. Better at semantic understanding of mixed text + image content than at extracting text from images.

## Prompt API vs feature-specific APIs

| Aspect | Prompt API | Feature-specific APIs |
|---|---|---|
| Integration effort | High (requires prompt engineering) | Low |
| Flexibility | More flexibility | Less (fixed fine-tuning, built-in prompt) |
| Constraints | None at the API level | Yes — e.g., "Summarizations can only be in 1-3 bullet points" |

**Recommendation (sourced):** "Use Prompt API when you need more customization and flexibility, and use the feature-specific APIs for standard tasks that don't require complex logic."

## API surface (partial — from Apr 2026 Gemma 4 preview)

The [Apr 2026 Gemma 4 announcement](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) showed Prompt-API code in the AICore Developer Preview channel:

```kotlin
val previewFullConfig = generationConfig {
    modelConfig = ModelConfig {
        releaseTrack = ModelReleaseTrack.PREVIEW
        preference = ModelPreference.FULL
    }
}
val previewModel = GenerativeModel.getClient(previewFullConfig)
val previewModelStatus = previewModel.checkStatus()
if (previewModelStatus == FeatureStatus.AVAILABLE) {
    val response = previewModel.generateContent(...)
}
```

Surface elements:

- `GenerativeModel.getClient(ModelConfig)` — entry point. Note: class-name continuous from the [Oct 2024 launch](../sources/2024-10-01-gemini-nano-experimental-access-blog.md)'s `generativeModel.generateContent(input)` — see [AI Edge SDK lineage](./ai-edge-sdk.md).
- `ModelConfig { releaseTrack, preference }` — channel selection.
- `ModelReleaseTrack.PREVIEW` — preview channel; presumably `STABLE` (or similar) for production.
- `ModelPreference.FULL` — implies a non-FULL alternative; not enumerated.
- `previewModel.checkStatus()` returning `FeatureStatus.AVAILABLE` (and presumably the four-state set as documented on [Summarization API](./summarization-api.md): `UNAVAILABLE` / `DOWNLOADABLE` / `DOWNLOADING` / `AVAILABLE`).
- `previewModel.generateContent(...)` — same method name as Oct 2024.

Gaps: full call signature for `generateContent` (text-only? `Content`/`Part` builder?), streaming vs blocking patterns, error model, exception type, the production-channel form of the API, Gradle artifact coordinates.

### Inherited class hierarchy from the AI Edge SDK predecessor

Per the [Dec 2024 Android developer AI Reference page](../sources/2024-12-21-android-developer-ai-reference.md) (which documents the legacy [AI Edge SDK](./ai-edge-sdk.md) package `com.google.ai.edge.aicore`), the launch-state class hierarchy was: `GenerativeModel`, `Content` (+ `Content.Builder`, `Content.Companion`), `GenerationConfig` (+ `Builder`, `Companion`), `GenerateContentResponse`, `Candidate`, `Part`, `TextPart`, plus `DownloadCallback` / `DownloadConfig` interfaces and seven exception classes. The Apr 2026 Gemma 4 source shows the same `GenerativeModel`, `Content` builder, and `GenerationConfig` builder classes, **strong evidence the class hierarchy survived the Gradle namespace migration intact** — only the package path changed. Whether the seven distinct AI Edge SDK exception classes survive (or collapsed into a single `GenAiException` like Summarization's) is not directly sourced.

## Developer-preview channel

The [AICore Developer Preview](./aicore-developer-preview.md) program lets developers opt into pre-release Nano builds **only via the Prompt API**. The other five APIs do not have an analogous preview channel per current sources. The forward-compatibility claim from the Apr 2026 source is "code written now will automatically work on Gemini Nano 4-enabled devices" — applies specifically to Prompt API code.

## Sub-page structure (not yet ingested)

- `/ml-kit/genai/prompt/android` — overview (this entity's primary source).
- `/ml-kit/genai/prompt/android/get-started` — likely Gradle coords + initial code samples.
- `/ml-kit/genai/prompt/android/prompt-design` — likely API shape, limits, prompt-engineering guidance.
- `/ml-kit/genai/prompt/android/select-model` — likely model-selection (preview vs stable) details.

## Production case study — Kakao Mobility / KakaoT (May 2025)

Per the [I/O 2025 transcript](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md), **Kakao Mobility** (Korean rideshare/delivery service, app: KakaoT) is the first sourced production user of the Prompt API.

- **Use case:** extract phone numbers and addresses from delivery-request chat messages.
- **Tool used:** Prompt API. At I/O 2025 (May 2025) this was still under the AI Edge SDK predecessor namespace `com.google.ai.edge.aicore:aicore` — Kakao had pre-Oct-2025 access. Consistent with the wiki's tracking that Prompt API stayed in the AI Edge SDK namespace until Oct 29, 2025.
- **Entity recognition:** "Nano understands the meaningful entities, you don't need to teach it what phone numbers or addresses look like in the context of messages." Implicit named-entity-recognition without explicit rules.
- **Multi-entity disambiguation:** "There were multiple names and phone numbers in the input, but Nano understands which one is for the recipient."
- **JSON output format:** "Kakao wanted to get the result from JSON format. Providing a schema or an example of desired response format was enough to get the expected result." **First sourced JSON-output-with-schema-prompting mechanic for the Prompt API.**
- **Concrete savings:** "Kakao is expecting to save more than **40 seconds per order**." First sourced concrete user-time-savings metric for any GenAI API.
- **Launch timing:** rolled out to all KakaoT users in May 2025 (same month as I/O 2025).

### Hybrid AI routing pattern

Sa-ryong Kang at I/O 2025: "Kakao built a unified function leveraging **Gemini Flash in the cloud when local inference couldn't ensure good quality**. With this hybrid AI approach, they are able to provide consistent experiences to all of their users."

**First sourced concrete hybrid AI architecture** combining on-device Nano + cloud Gemini Flash with quality-based fallback routing. The pattern:

1. Try Prompt API (Nano on-device) for the inference.
2. If local inference quality insufficient → fall back to Gemini Flash via cloud.
3. Single unified function abstracts the routing.

Architectural significance: this is the wiki's first sourced concrete pattern for app developers to combine on-device GenAI with cloud GenAI in a single workflow. Could anchor a future "hybrid AI" concept page if more sources surface.

## Open questions

- **Production-channel API form** — the Apr 2026 code is preview-channel; the production form may differ slightly (e.g., default `releaseTrack`).
- **Per-API limits** — input length, output length, prompt size, system-prompt support, function calling, structured output. Not yet sourced.
- **Language coverage for Prompt API** — Summarization is EN/JA/KO; the Prompt API may differ. Not yet sourced.
- **Min Android API level for Prompt API** — Summarization is API 26+; per-API minimums differ across the family. Not yet sourced.
- **"Explicit cache management"** (added in `1.0.0-beta1`, Jan 2026) — what exactly does this do? Prompt response caching? Model state caching? KV cache control? No source elaborates **on the Google-doc side**, but the [Yin et al. 2024 LLMaaS paper](../sources/2024-03-18-yin-llmaas-paper.md) provides strong **academic context** for why an LLMaaS system would expose explicit cache management to apps: the paper identifies KV cache context management as **the central architectural challenge** in LLMaaS systems, and notes (a) LLM contexts cost ~22.92 sec to recompute on Snapdragon 8 Gen 3, (b) contexts often need to persist across invocations spanning hours/days, and (c) conventional app-level memory management is unsuitable for LLM context lifecycles. Reading the Prompt API's "explicit cache management" feature against this academic backdrop, the most likely interpretation is **KV cache retention/release control** — letting an app tell AICore to retain a prompt prefix's KV cache across calls (saving the multi-second recompute on follow-up invocations) and to release it when no longer needed. The Google docs do not confirm this interpretation; it remains the most-likely reading consistent with the [LLMaaS](../concepts/llmaas.md) academic framing.
- **Why the Prompt API hub doc was last updated 2026-01-28** while the catalog hub and Summarization page were 2026-04-30 — answered indirectly: the Prompt API hub doc was likely refreshed for the Beta-graduation release, not the Apr 2026 model-selection update. Open whether the hub will be updated for the model-selection feature.

## See also
- [GenAI APIs](./genai-apis.md) — parent catalog.
- [Summarization API](./summarization-api.md) — first per-API page. Comparison framework (Prompt vs feature-specific APIs) is the primary distinction.
- [Gemini Nano](./gemini-nano.md) — the underlying base model.
- [AICore](./aicore.md) — the system service hosting Nano.
- [AICore Developer Preview](./aicore-developer-preview.md) — opt-in preview channel; Prompt-API-only.
- [AI Edge SDK](./ai-edge-sdk.md) — historical predecessor; `GenerativeModel.generateContent` class lineage survives in the current Prompt API.
- [Firebase AI](./firebase-ai.md) — cloud counterpart in the Kakao Mobility hybrid AI case study; provides the Gemini Flash fallback path when local Prompt API inference is insufficient.
- [Gemini Flash](./gemini-flash.md) — the cloud model in the hybrid pattern.
- [Gemma](./gemma.md) — open-weights upstream of Nano; Gemma 4 base capabilities (native function-calling, structured JSON output, system instructions) are inherited by Nano 4 and surface through the Prompt API.

## Sources
- [GenAI Prompt API overview (developers.google.com / ML Kit, Android, page-dated 2026-01-28)](../sources/2026-01-28-ml-kit-genai-prompt-android.md) — primary source.
- [Android developer AI Reference page (Dec 2024 reference, fetched May 2026)](../sources/2024-12-21-android-developer-ai-reference.md) — AI Edge SDK class hierarchy at the launch-era endpoint; class-name continuity to current `com.google.mlkit:genai-prompt` implied.
- [Announcing Gemma 4 in the AICore Developer Preview (blog, 2026-04-02)](../sources/2026-04-02-gemma-4-aicore-dev-preview.md) — Prompt-API code in the preview channel.
- [Overview of the ML Kit GenAI APIs (developers.google.com hub, 2026-04-30)](../sources/2026-04-30-ml-kit-genai-overview.md) — Prompt API in the family-level catalog.
- [Gemini Nano experimental access available on Android (blog, 2024-10-01)](../sources/2024-10-01-gemini-nano-experimental-access-blog.md) — historical launch as part of the AI Edge SDK; class-name lineage.
- [ML Kit Release Notes (developers.google.com)](../sources/2026-05-02-ml-kit-release-notes.md) — full version history; alpha (Oct 2025), beta1 with cache management (Jan 2026), beta2 with model selection (Apr 2026).
- [On-device GenAI APIs as part of ML Kit (Android Developers Blog, 2025-05-20)](../sources/2025-05-20-on-device-genai-apis-blog.md) — confirms Prompt API was NOT part of the May 2025 ML Kit GenAI APIs launch (which covered only the four feature-specific APIs).
- [Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android](../sources/2025-05-io-google-gemini-nano-android-session-transcript.md) — Prompt API publicly previewed at Google I/O 2025 with "later this year" ship promise (5-month preview-to-ship arc to Oct 2025); Kakao Mobility / KakaoT first sourced production use; JSON output with schema/example prompting; 40-seconds-per-order savings; hybrid AI routing pattern with Gemini Flash cloud fallback.
- [Yin et al., "LLM as a System Service on Mobile Devices" (arXiv 2403.11805v1, March 2024)](../sources/2024-03-18-yin-llmaas-paper.md) — academic LLMaaS paradigm source; supplies the architectural context for the Prompt API's "explicit cache management" feature (KV cache management as the central LLMaaS challenge; concrete recompute-cost data: 22.92s for Llama2-7B 4k context).
