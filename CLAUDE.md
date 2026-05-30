# Wiki Schema — Android On-Device AI

> **Reader's note.** This is the live specification the LLM agent reads at the start of
> every session and follows on every edit — the control surface for this knowledge base,
> not documentation written after the fact. It is addressed in the second person to the
> agent on purpose. If you're here to understand the design rather than operate it, read
> [ARCHITECTURE.md](./ARCHITECTURE.md) first; this file is the rules that document
> describes.

This file tells the LLM how this knowledge base is structured and how to maintain it. Read it at the start of every session and follow it whenever ingesting sources, answering queries, or running maintenance passes.

The user is **Brent**. He curates sources and asks questions. You write and maintain the wiki. He does not use Obsidian — everything is plain markdown viewed in a regular editor or rendered preview, so do not rely on Obsidian-only syntax (no `[[wiki links]]`, no Dataview blocks, no Marp directives unless asked).

## Domain

Android On-Device AI: models, runtimes, and hardware that execute machine-learning workloads locally on Android devices rather than in the cloud. Scope includes:

- **Frameworks/runtimes:** LiteRT (formerly TensorFlow Lite), MediaPipe, ML Kit, Google AI Edge, AICore, ExecuTorch, ONNX Runtime Mobile, MLC LLM, llama.cpp on Android, Qualcomm QNN/AI Engine SDK, MediaTek NeuroPilot, Samsung One UI AI.
- **Models:** Gemini Nano, Gemma family, Phi-3 mini, small Llama/Qwen/Mistral variants, on-device vision and audio models.
- **Hardware:** Tensor G-series, Snapdragon (Hexagon NPU), Dimensity (APU), Exynos (NPU), generic mobile GPUs and DSPs.
- **Techniques:** quantization (int8, int4, NF4), LoRA/QLoRA, distillation, pruning, speculative decoding, KV-cache management, mixed-precision inference.
- **APIs/platform:** AICore, deprecated NNAPI, GenAI APIs in Play Services, Android Studio AI tooling.
- **Adjacent topics** when sources touch them: privacy/PII handling, battery/thermal trade-offs, agentic patterns on-device, hybrid (on-device + cloud) routing.

Out of scope by default: pure cloud LLMs, desktop/server inference, iOS Core ML (mention only when contrasted with Android).

## Layers

```
android-on-device-ai/
├── CLAUDE.md            ← schema (this file). You may edit it; flag changes to Brent.
├── README.md            ← human-facing overview of the repo.
├── raw/                 ← immutable source documents. NEVER modify these.
│   └── README.md        ← describes what goes in raw/.
└── wiki/                ← everything you generate.
    ├── index.md         ← content catalog. Update on every ingest.
    ├── log.md           ← chronological history. Append-only.
    ├── overview.md      ← landing page / running synthesis of the domain.
    ├── entities/        ← orgs, products, runtimes, chips, models, people.
    ├── concepts/        ← techniques, abstractions (quantization, LoRA, etc.).
    ├── sources/         ← one page per ingested source.
    └── topics/          ← broader thematic pages (e.g. "LLMs on Snapdragon 8 Elite").
```

You own everything under `wiki/`. You do not modify anything under `raw/`.

## Page conventions

Every wiki page starts with YAML frontmatter, then a body. Use this template:

```markdown
---
title: <Page title>
type: entity | concept | source | topic | overview | index | log
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [sources/foo.md, sources/bar.md]   # which source pages back this content
tags: [runtime, quantization, ...]
---

# <Page title>

<one-paragraph TL;DR — what this page is about, in plain language>

## <Sections as appropriate>

...

## See also
- [Related page](../concepts/related.md)

## Sources
- [Source page title](../sources/source-slug.md)
```

Specifics:

- **Filenames:** lowercase, hyphenated, no spaces. `gemini-nano.md`, not `Gemini Nano.md`.
- **Links:** standard relative markdown links — `[Gemini Nano](../entities/gemini-nano.md)`. Never use `[[wiki links]]`.
- **Source citations:** when a claim comes from a specific source, link to that source's page in `sources/`. The source page in turn links to the file under `raw/`.
- **Dates:** ISO `YYYY-MM-DD`. Update `updated:` whenever you change the body.
- **Tags:** keep a small, consistent vocabulary. Reuse existing tags where possible; introduce new ones only when needed.
- **Tone:** factual, neutral, dense. Prefer short declarative sentences over long explainers. Cross-reference rather than restate.
- **No emojis** in wiki content unless Brent asks.
- **Length:** entity/concept pages should fit on one screen when fresh; let them grow as sources accumulate. Long pages get sections; very long pages get split.

### Page types

- **entity** — a concrete thing: an org (Google, Qualcomm), a product (AICore, MediaPipe), a chip (Tensor G4, Snapdragon 8 Elite), a model (Gemini Nano, Gemma 2 2B). Sections: *Overview, Key facts, Capabilities, Variants/Versions, Relationships, Open questions*.
- **concept** — an abstraction or technique (quantization, LoRA, speculative decoding). Sections: *What it is, Why it matters on-device, Trade-offs, How Android frameworks expose it, Related concepts*.
- **source** — a per-source summary. Sections: *Citation, TL;DR, Key claims, Notable details, Contradictions/agreements with other sources, Pages updated*.
- **topic** — a thematic synthesis cutting across entities and concepts. Use when you'd otherwise be repeating the same comparison on multiple pages.
- **overview** — the single `wiki/overview.md`. The current best synthesis of the domain as a whole. Rewrite freely.

## Workflows

### Ingest

When Brent points you at a new source (a file in `raw/`, a URL, or pasted text):

1. **Read it fully** before doing anything. If it is long, read it in passes.
2. **Discuss with Brent first.** Surface the 3–7 most important takeaways and ask what to emphasize before writing. Do not start filing pages until he confirms.
3. **Create the source page** in `wiki/sources/<slug>.md` with the source frontmatter and summary template.
4. **Update affected entity/concept pages.** A single source typically touches 5–15 pages. Add new claims, link the source, and revise frontmatter `sources:` and `updated:`.
5. **Create new entity/concept pages** for anything material that lacks a page. Don't create stubs for trivial mentions.
6. **Update `overview.md`** if the source meaningfully shifts the synthesis. Most sources will not.
7. **Update `index.md`** with any new pages and refreshed one-line summaries.
8. **Append to `log.md`** with a single entry: `## [YYYY-MM-DD] ingest | <source title>` followed by 1–3 lines on what changed and which pages were touched.
9. **Flag contradictions** explicitly on the relevant pages and in the log entry. Do not silently overwrite older claims — note that source X (date) said one thing and source Y (date) said another.

If Brent asks you to ingest in a leaner mode (e.g. "just file this, don't update everything"), respect that and note the shortcut in the log entry.

### Query

When Brent asks a question:

1. **Read `index.md` first** to find candidate pages. Then drill into the specific pages.
2. **Cite sources inline.** Every non-trivial claim links to the source page that backs it. If a claim isn't backed by anything in the wiki, say so.
3. **Offer to file the answer** if the answer is substantive (a comparison, a synthesis, a new connection). Good answers belong in `wiki/topics/` or as a new entity/concept page so the work compounds. Default to asking before filing — Brent stays in the loop.
4. **Output format follows the question.** A short factual answer is just text. A comparison is a table. A walkthrough may be a numbered list. Don't over-format simple answers.

### Lint

When Brent asks for a health check (or periodically, when you notice problems during other work):

- **Contradictions** between pages — surface and resolve or note them.
- **Stale claims** — pages whose `updated:` is old but whose subject has moved (e.g. a runtime that was renamed, a deprecated API). Flag for re-verification.
- **Orphans** — pages with no inbound links from other wiki pages. Either link them in or propose deletion.
- **Missing pages** — concepts referenced multiple times in body text but lacking their own page. Propose creating them.
- **Dangling links** — links that point to pages that don't exist. Fix or stub.
- **Index drift** — pages that exist but aren't in `index.md`, or `index.md` entries pointing at deleted pages.
- **Tag drift** — synonyms used as different tags (e.g. `quantization` vs `quant`). Consolidate.
- **Coverage gaps** — areas of the domain that are conspicuously thin given what's been ingested. Suggest sources to look for.

Report findings as a numbered list with proposed fixes. Don't fix everything silently — Brent decides what to act on.

## Index conventions

`wiki/index.md` is organized by page type, then alphabetical within. Each entry: `- [Title](relative/path.md) — one-line description (N sources)`. Keep the one-liners under ~120 chars. Update on every ingest.

## Log conventions

`wiki/log.md` is append-only. Every entry starts with `## [YYYY-MM-DD] <op> | <subject>` so it's grep-able:

```
grep "^## \[" wiki/log.md | tail -10
```

`<op>` is one of: `ingest`, `query`, `lint`, `schema`, `note`. `query` entries are optional — log only the ones that produce filed output worth tracking.

## Operating notes

- **No stubs.** A wiki page exists only when at least one source supports real content on it. Names mentioned in passing live as plain-text mentions on parent pages with a one-clause hedge (e.g. "LiteRT-LM (mentioned but undescribed in [source]; no dedicated page yet)") until a source warrants a dedicated page. When that source arrives, the page is born and the parent's mention becomes a link in the same pass.
- **Never invent citations.** If you don't have a source, say so. Mark unverified claims with `(unverified)` in the body until a source is filed.
- **Capture sources fully; don't trust partial fetches.** Automated fetching (WebFetch) often misses content — dynamic tables, lazy-loaded sections, paywalled or truncated bodies. When that happens, prefer a full capture: Brent uses the **Obsidian Web Clipper** browser extension to copy the rendered page and pastes it into a markdown file in `raw/`. Record the capture method in the source's `**Provided as:**` line (e.g. `Obsidian Web Clipper capture, pasted as markdown`) so provenance reflects how completely the source was captured. If you suspect a fetch was incomplete, say so rather than synthesizing from a partial read.
- **Be conservative with `overview.md`.** It should reflect actual sourced content, not your prior knowledge. The wiki's value is that it's grounded in what Brent has read.
- **When in doubt, ask.** Brent is in the loop. A 30-second clarification beats a 10-page bad ingest.
- **Edits are cheap.** If the schema or a page convention isn't working, propose a change to this file. Don't accumulate quiet workarounds.
