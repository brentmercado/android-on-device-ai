---
title: Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android
type: source
created: 2026-05-02
updated: 2026-05-02
sources: []
tags: [google, google-io-2025, gemini-nano, ml-kit, genai-apis, prompt-api, kakao-mobility, hybrid-ai, may-2025, transcript, historical, high-yield]
---

# Google I/O 2025 session TRANSCRIPT — Gemini Nano on Android

## Citation

- **Source type:** Verbatim transcript of Google I/O 2025 session
- **Companion session card:** [`2025-05-io-google-gemini-nano-android-session.md`](./2025-05-io-google-gemini-nano-android-session.md)
- **Event:** Google I/O 2025 (held May 2025)
- **Speakers:** Caren Chang (DevRel), Taj Darra (PM), Sa-ryong Kang (role/affiliation not stated in transcript)
- **Transcript provided by:** Brent (manual paste; YouTube video URL not captured for this transcript)
- **Filed:** 2026-05-02
- **Raw snapshot:** [`raw/2025-05-io-google-gemini-nano-android-session-transcript.md`](../../raw/2025-05-io-google-gemini-nano-android-session-transcript.md)

## TL;DR

High-yield transcript from Google I/O 2025 — second only to the I/O 2024 transcript by content volume. **Major findings:**

1. **Prompt API was announced at I/O 2025** (May 2025) — Sa-ryong: "we are introducing a gen AI prompt API... this will be available later this year." **5-month preview-to-ship arc** (May 2025 announcement → Oct 29, 2025 alpha ship). Wiki had no prior public-event anchor for the Prompt API.
2. **Rewriting "emojify" verb sourced** to May 2025 — pushes back wiki's prior anchor (May 2026 sample README) by ~12 months.
3. **Kakao Mobility / KakaoT** — Korean rideshare/delivery app — first sourced production use of the Prompt API (May 2025, before the Oct 2025 ML Kit ship; consistent with Prompt API still being under AI Edge SDK namespace in May 2025). JSON output format with schema/example prompting; **40 seconds saved per order**; **hybrid AI routing** (Nano on-device + Gemini Flash cloud fallback) — first sourced concrete hybrid AI architecture.
4. **6+ new Pixel feature production use cases** sourced: Google Home Status widget, Messages, GBoard, Weather app, on-device scam detection (Messages + Phone), Pixel Screenshots app, Phone by Google (call transcription + summarization + calendar action items).
5. **Per-API "four components" framework** (Taj): base Nano + per-task LoRA + evaluation metrics + **optimized prompts** (first sourced as a per-API component).
6. **"10 lines of code"** for Summarization API integration (first sourced code-volume metric).
7. **Envision integration** — "couple of hours" developer-effort metric (first sourced).
8. **Roadmap (Sa-ryong):** language expansion (German, Spanish added); audio input (forward-looking at I/O 2025); new Gemma on-device model launched at I/O 2025; Prompt API "later this year."
9. **Speakers confirmed for I/O 2025 session:** Caren Chang, Taj Darra (both already wiki-tracked authors), Sa-ryong Kang (NEW to wiki).

**One inconsistency to flag:** Caren's verbatim AICore section is internally inconsistent on internet access ("AICore can directly access the internet" immediately followed by "requests... routed through private compute service"). Contradicts wiki's other source (2026-05-01 Gemini Nano dev page) which clearly states AICore CANNOT directly access internet. Likely transcription error or speaking slip. Wiki preserves PCC-architectural-correctness from the other source.

## Key claims

### Speakers and roles

- **Caren Chang** (DevRel) — opens the talk; covers use cases, AICore overview, safety architecture; closes the session. Already wiki-tracked from May 20, 2025 ML Kit GenAI APIs launch blog co-authorship.
- **Taj Darra** (PM) — middle section on the four feature APIs, four-components framework, code walkthrough, per-API use case recommendations. Already wiki-tracked from Oct 2024 launch + May 20 2025 launch blog.
- **Sa-ryong Kang** — closes with production users + roadmap + Kakao Mobility case study. **NEW to the wiki.** Role/affiliation not stated in the transcript verbatim.

This confirms 2 of 3 speakers as already-known wiki authors; 1 new.

### Use case framework (Caren)

Three categories:
- **Content consumption** — aggregating, condensing, extracting (notification summary, email thread summary, document points, image-to-text).
- **Content creation** — brainstorming, prompts, writing assistance (grammar, rephrasing), captions/hashtags/taglines.
- **Content classification** — spam filtering, sentiment detection, topic categorization (notes, documents).

First wiki sourcing of this triadic framework as Google's official use-case taxonomy.

### AICore characterization (Caren)

Verbatim:
- "AICore is a system level module."
- "Optimizations based on device hardware to enable low inference latency and reduce power consumption."
- "No extra effort in managing model deployment, including updates to Gemini Nano model."
- **"AICore can directly access the internet. Any requests to download models or other information are routed through private compute service, a separate companion APK."** ← internally inconsistent. The first sentence contradicts the second sentence. Wiki's [2026-05-01 Gemini Nano dev page](./2026-05-01-android-developer-gemini-nano.md) clearly states AICore CANNOT directly access internet; PCS brokers. **Treat the first sentence as transcription/speaking error; do not update wiki on this point.**
- "AICore is also designed to isolate each inference request. This means that requests are handled independently and processed from one app at a time, to mitigate the risk of data being exposed to other apps that use AICore."
- "Input data and resulting outputs are never stored anywhere on the device."

Other than the internet-access inconsistency, agrees with wiki's existing PCC architectural sourcing.

### Multi-layered safety (Caren)

Two layers explicitly named:
1. Base model trained with safety considerations.
2. Input prompts and runtime outputs evaluated against safety filters before returning to app.

Confirms wiki's existing layered-safety framing.

### The four feature-specific APIs (Taj)

Same four as the wiki's existing tracking:
- **Summarization** — chat conversations, articles
- **Proofreading** — short content polishing
- **Rewrite** — "rewording content in different styles, such as **formally, casually, concisely, or even emojify**"
- **Image description** — short image descriptions

**"emojify" verb is significant:** wiki's "emoji" output style was sourced from the May 2026 sample-app README. This transcript pushes the sourcing back to **May 2025 launch event** — ~12-month timeline correction. The Rewriting API supported emoji-style output from launch.

Three key benefits (Taj):
- High-level APIs for easy integration (similar to existing ML Kit APIs).
- Quality results out of the box (no prompt engineering / fine-tuning required).
- Consistent quality across supported devices and model upgrades.

### Per-API "four components" framework (Taj)

Each ML Kit GenAI API consists of:
1. **Base model** — Gemini Nano runs the inferences.
2. **Per-task LoRA block** — "low rank adaptation... developed... for each task... to further improve the quality of specific tasks." Confirms wiki's existing per-API LoRA framing.
3. **Evaluation metrics** — "before each API's release, we also run a set of evaluation metrics to standardize the quality of the output across different Android devices."
4. **Optimized prompts** — "each API is built on optimized prompts so that the model can return the best quality results." **First sourced "optimized prompts" as a per-API component.** Implies Google does internal prompt engineering on top of the LoRA adapter.

This refines wiki's prior framing (which had base + LoRA only). Now it's base + LoRA + evaluation harness + Google-internal prompt engineering.

### Code-volume metric (Taj)

> "If we put it all together, not including the code to download the feature, it took just **10 lines of code** to implement the summarization feature with Nano."

First sourced concrete code-volume metric for any of the GenAI APIs.

### Per-API use case recommendations (Taj)

- **Summarization:** call/message transcripts (2+ users), articles/documents **<4,000 tokens** (~3,000 English words). Confirms wiki's existing 4,000-token cap; **first sourced English-word equivalent (~3,000 words for 4,000 tokens)**.
- **Proofreading + Rewrite:** ~256 tokens, content creation tasks. Confirms wiki's existing 256-token cap.
- **Image description:** title generation, accessibility (driving, podcasting, alt text for visually impaired users).

### Production users — Envision (Sa-ryong)

Wiki has Envision sourced from May 20 launch blog. New here:
- Use case: visually-impaired-assistance app, "speaks out the visual world."
- Common workflow: take picture of document, have it read aloud.
- Integrated GenAI summarization API to summarize captured documents.
- **"Built out this new gen AI powered feature in just a couple of hours."** First sourced developer-effort metric for any GenAI API integration.

### Production users — Google Home Status widget (Sa-ryong)

**NEW to wiki.**

- "Google Home's new Status widget uses Gemini Nano to provide status updates about your home."
- "Nano model analyzes complex data, such as the device status, camera, events, and activity logs, and then synthesizes this information into a simple summary report."
- "Google Home engineers found that Gemini Nano is excellent for handling specialized tasks and saving on server costs."
- **First sourced cost-savings framing** for Nano vs cloud inference.

### Production users — other Google Apps (Sa-ryong)

> "Several Google Apps, including Messages, Recorder, Talkback, and GBoard, have also been using Gemini Nano for summarization, rewriting, and image description to improve the user experience."

- **Messages** — NEW to wiki (using Nano for summarization/rewriting/image description).
- **Recorder** — already wiki-sourced (Aug 2024 Pixel Recorder use case).
- **Talkback** — already wiki-sourced (Sep 2024 multimodal image descriptions).
- **GBoard** — NEW to wiki.

### Production users — Pixel features (Sa-ryong)

> "In addition, your Pixel phones that support Gemini Nano now include these helpful features."

All NEW to wiki:
- **Weather app:** "personalized forecast summary."
- **On-device scam detection** in Messages and Phone — implies privacy-preserving security feature.
- **Pixel Screenshots app:** "analyze your screenshots to suggest relevant actions, such as navigating to an address. It also allows you to easily query information like package tracking number or a Wi-Fi password."
- **Phone by Google:** "transcribes and summarizes your calls, but also creates action items or appointments on your calendar."

### Roadmap (Sa-ryong)

Forward-looking at I/O 2025:
- **Language expansion:** "even better support for languages like **German, Japanese, Korean, Spanish, and more**." Wiki had Summarization API at EN/JA/KO; **first sourced German + Spanish as planned languages**.
- **Audio input support:** "in addition to image and text input, we are also working on supporting audio." At I/O 2025, audio was forward-looking. By Apr 2026 (per existing wiki sourcing), audio input was sourced as a base Nano capability — became reality between May 2025 and Apr 2026.
- **"New on-device Gemma model"** — "At this year's I/O, we showcased our on-device innovation by launching a new Gemma on-device model." Likely Gemma 3 or related (consistent with wiki's Gemma-3 1B / Gemma-3n sourcing from Mar 2026 source).
- **Prompt API:** "we are introducing a gen AI prompt API designed so you can focus on achieving results through well-crafted prompts. **This will be available later this year**."
  - **MAJOR finding:** Prompt API was publicly announced at Google I/O 2025 (May 2025) and shipped Oct 29, 2025 per wiki's existing release notes sourcing. **5-month preview-to-ship arc.** Wiki had no prior public-event anchor for the Prompt API.

### Kakao Mobility / KakaoT case study (Sa-ryong) — NEW to wiki

**Korean rideshare/delivery service.** Substantial production case study:

- **Use case:** extract phone numbers and addresses from delivery-request chat messages in the KakaoT app.
- **Tool used:** Prompt API (at I/O 2025, before the Oct 2025 ML Kit ship — Kakao had access via the AI Edge SDK predecessor namespace, consistent with wiki's tracking that Prompt API stayed in `com.google.ai.edge.aicore:aicore` until Oct 2025).
- **Entity recognition:** "Nano understands the meaningful entities, you don't need to teach it what phone numbers or addresses look like in the context of messages." Implicit named-entity-recognition without explicit rules.
- **Multi-entity disambiguation:** "There were multiple names and phone numbers in the input, but Nano understands which one is for the recipient."
- **JSON output format:** "Kakao wanted to get the result from JSON format. Providing a schema or an example of desired response format was enough to get the expected result." **First sourced JSON-output-with-schema-prompting mechanic for the Prompt API.**
- **Concrete savings:** "Kakao is expecting to **save more than 40 seconds per order**." First sourced concrete user-time-savings metric.
- **Launch timing:** "This feature is coming to all KakaoT users this month" (i.e., May 2025 — same month as I/O).
- **Hybrid AI routing pattern:** "Kakao built a unified function leveraging **Gemini Flash in the cloud when local inference couldn't ensure good quality**. With this hybrid AI approach, they are able to provide consistent experiences to all of their users." **First sourced concrete hybrid AI architecture** combining on-device Nano + cloud Gemini Flash with quality-based fallback routing.

First wiki sourcing of:
- **Kakao Mobility / KakaoT** as a production user.
- **Hybrid AI routing pattern** with quality-threshold-based cloud fallback.
- **JSON output format with schema/example prompting** for the Prompt API.
- **40-seconds-per-order time-savings metric.**

### Closing (Caren)

> "Keep an eye on our official AI documentation at **developer.android.com/ai** for the latest updates."

Reaffirms `developer.android.com/ai` as the canonical updates location (already wiki-sourced).

## Notable details

- **Prompt API I/O 2025 announcement is a major timeline correction.** Wiki's prompt-api.md history section had only the Oct 29, 2025 alpha ship date with no prior public event. This transcript establishes a 5-month preview-to-ship arc: announced May 2025 → shipped Oct 2025. Aligns with the wiki's broader "AI Edge SDK → ML Kit GenAI APIs" sequential migration story (Prompt API stayed under AI Edge SDK namespace until Oct 2025; the I/O 2025 announcement was for the future ML Kit-namespaced version).
- **"emojify" verb pushes Rewriting emoji output back ~12 months.** Wiki had this from May 2026 sample-app README; transcript shows it was a launch capability in May 2025.
- **Kakao Mobility's hybrid AI pattern is a wiki-significant architectural finding.** "Use Nano on-device for typical case; fall back to Gemini Flash in cloud when local inference quality is insufficient." This is a concrete pattern that other developers can follow. Could anchor a future "hybrid AI" concept page if more sources surface.
- **Six new Pixel features powered by Nano** sourced in one transcript (Google Home Status widget / Messages / GBoard / Weather / scam detection / Screenshots / Phone-with-calendar). Wiki had only Recorder + Talkback (Aug-Sep 2024 Pixel features) sourced. Substantially expands the production-use inventory.
- **Sa-ryong Kang is new to the wiki.** Affiliation not stated in transcript. Plausibly DevRel or PM given the speaker mix; not declarative.
- **Caren-AICore inconsistency on internet access** is a textbook case for the wiki's "flag don't silently overwrite" rule applied in reverse: the transcript text contradicts itself within two sentences AND contradicts the wiki's other sources. Don't update the wiki to reflect the incorrect statement; record the inconsistency on the source page so future-you sees the contradiction rather than puzzling over a discrepancy.
- **"Optimized prompts" as a per-API component** is a refinement of the wiki's per-API LoRA framing. Implies that beyond the LoRA adapter, Google does internal prompt engineering for each task — which is why the APIs return "quality results out of the box" with no developer prompt engineering required. This is conceptually distinct from the LoRA adapter (model weights) — it's prompt-template engineering on top.
- **"10 lines of code" code-volume claim** is for Summarization specifically and excludes the model-download code. Useful as a developer-pitch metric.
- **Forward-looking "audio input" anchor** lets the wiki bracket the audio-shipping date: between May 2025 (still forward-looking per Sa-ryong) and Apr 2026 (sourced as base Nano capability per ML Kit GenAI hub).
- **"New Gemma on-device model" launched at I/O 2025** is likely Gemma 3 or Gemma-3n — consistent with the wiki's Mar 2026 sourcing of Gemma-3 1B / Gemma-3n E2B/E4B as runnable models. The May 2025 launch is the historical anchor.

## Contradictions / agreements with other sources

- **Refines [companion session-card source](./2025-05-io-google-gemini-nano-android-session.md)** — fills the empty Speakers section (Caren / Taj / Sa-ryong) and adds substantial technical content the abstract didn't include.
- **Strengthens [GenAI APIs entity page](../entities/genai-apis.md)** on per-API four-components framework, code-volume metrics, use case recommendations.
- **Major refinement to [Prompt API entity page](../entities/prompt-api.md)** — pushes the announcement event back to May 2025 I/O (5-month preview-to-ship arc).
- **Refines [Gemini Nano entity page](../entities/gemini-nano.md)** with 6+ new production use cases; language coverage roadmap (German, Spanish added).
- **Refines [Summarization API entity page](../entities/summarization-api.md)** with Envision "couple of hours" + "10 lines of code" metrics.
- **Internally inconsistent on AICore internet access** — Caren's verbatim text says one thing then contradicts it; conflicts with [2026-05-01 Gemini Nano dev page](./2026-05-01-android-developer-gemini-nano.md) which is unambiguous on PCS brokering. Wiki preserves the PCC-architectural-correctness from the other source.
- **Agrees with [Apr 2026 ML Kit GenAI hub](./2026-04-30-ml-kit-genai-overview.md)** on per-API LoRA architecture, foreground-only execution implications (not directly stated here but consistent), input-token caps (4,000 / 256).
- **Agrees with [Aug 2025 latest Gemini Nano blog](./2025-08-22-latest-gemini-nano-blog.md)** on per-API LoRA + base-Nano framing.

## Pages updated

- [Prompt API](../entities/prompt-api.md) — **major:** I/O 2025 announcement event added to history section (5-month preview-to-ship arc); KakaoT first sourced production use; JSON output format with schema/example prompting; hybrid AI routing pattern.
- [GenAI APIs](../entities/genai-apis.md) — **major:** I/O 2025 unveiling speakers confirmed (Caren / Taj / Sa-ryong); Rewriting "emojify" pushed back ~12 months; Taj's "four components" per-API framework with "optimized prompts" first sourced; Sa-ryong's roadmap items (German, Spanish, audio input, Prompt API future).
- [Gemini Nano](../entities/gemini-nano.md) — **major:** 6+ new Pixel feature production use cases (Google Home Status widget / Messages / GBoard / Weather / scam detection / Screenshots / Phone with calendar); language coverage roadmap (German, Spanish added).
- [Summarization API](../entities/summarization-api.md) — **major:** Envision "couple of hours" integration time; "10 lines of code" implementation metric; ~3,000 English words per 4,000 tokens equivalent.
- [AICore](../entities/aicore.md) — **minor:** Caren's verbatim transcript inconsistency on internet access flagged (record what was said + note contradiction with other sources; don't update wiki claims).

## Quotes (verbatim)

- **Sa-ryong on Prompt API announcement:** "We are introducing a gen AI prompt API designed so you can focus on achieving results through well-crafted prompts. This will be available later this year."
- **Sa-ryong on KakaoT savings:** "Kakao is expecting to save more than 40 seconds per order."
- **Sa-ryong on hybrid AI:** "Kakao built a unified function leveraging Gemini Flash in the cloud when local inference couldn't ensure good quality. With this hybrid AI approach, they are able to provide consistent experiences to all of their users."
- **Sa-ryong on language expansion:** "We are adding even better support for languages like German, Japanese, Korean, Spanish, and more."
- **Sa-ryong on Google Home cost savings:** "Google Home engineers found that Gemini Nano is excellent for handling specialized tasks and saving on server costs."
- **Sa-ryong on Envision integration:** "Envision engineers found that the gen AI summarization API was easy to use, and they were able to build out this new gen AI powered feature in just a couple of hours."
- **Taj on Rewriting styles:** "Rewrite, to assist users in rewording content in different styles, such as formally, casually, concisely, or even emojify."
- **Taj on code volume:** "If we put it all together, not including the code to download the feature, it took just 10 lines of code to implement the summarization feature with Nano."
- **Taj on optimized prompts:** "Each API is built on optimized prompts so that the model can return the best quality results."
- **Caren on AICore (internally inconsistent):** "AICore can directly access the internet. Any requests to download models or other information are routed through private compute service, a separate companion APK." [Verbatim — contradicts itself within two sentences.]
