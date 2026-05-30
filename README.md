# Android On-Device AI — a self-maintaining knowledge base

A knowledge base on **Android on-device AI** — the runtimes, models, hardware, and
techniques for running machine-learning workloads locally on Android devices instead of
in the cloud — and the **system I designed to build and maintain it** with an LLM agent.

It's two things at once, and both are meant to be read:

- **The content** — a dense, cross-linked, fully-cited synthesis of 40-plus sources
  (Google docs and blogs, academic papers, benchmark suites, technical talks, press)
  on Gemini Nano, AICore, LiteRT, MediaPipe, ML Kit GenAI APIs, on-device LLM
  performance, quantization, LoRA, and the hardware underneath.
- **The system** — a designed contract that lets an LLM agent do the writing while
  staying consistent, honest, and traceable across hundreds of edits over months.

> **How this is authored.** The pages under [`wiki/`](./wiki/) are written and
> maintained by an LLM agent (Claude, via Claude Code) operating under a fixed
> specification I wrote. I curate the sources, ask the questions, and decide what ships;
> the agent does the drafting and cross-linking within hard rules. The division of labor
> and the rules are the point — see [ARCHITECTURE.md](./ARCHITECTURE.md).

## Why this exists

LLMs draft prose well but drift badly: they invent citations, silently overwrite earlier
claims, create empty stub pages, and let one fact split into contradictory versions. This
repo is an experiment in **constraining an agent enough to trust its output as a durable
reference** — a typed page model, a layered separation of provenance from synthesis, and
integrity rules like *never invent citations* / *no stubs* / *flag contradictions instead
of overwriting them*. The Android AI knowledge base is the proving ground for that system.

## Start here

| If you want… | Read |
|---|---|
| The design and rationale | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| The rules the agent follows | [CLAUDE.md](./CLAUDE.md) — the live spec |
| The domain at full strength | [wiki/overview.md](./wiki/overview.md) |
| A catalog of every page | [wiki/index.md](./wiki/index.md) |
| A representative synthesis page | [wiki/concepts/llmaas.md](./wiki/concepts/llmaas.md) |
| The ingest pipeline on one example | [raw/](./raw/2024-03-18-yin-llmaas-paper.md) → [source page](./wiki/sources/2024-03-18-yin-llmaas-paper.md) |

## Layout

- [`CLAUDE.md`](./CLAUDE.md) — the specification the agent reads and follows. The core artifact.
- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — the design: layer model, integrity rules, workflows.
- [`raw/`](./raw/) — source provenance. **Immutable.** In this public mirror these are
  provenance manifests (metadata + links), not full source copies — see
  [the public/private split](./ARCHITECTURE.md#provenance--the-publicprivate-split).
- [`wiki/`](./wiki/) — everything the agent generates.
  - `overview.md` — running synthesis of the domain.
  - `index.md` — catalog of every page.
  - `log.md` — append-only history of ingests, queries, and lint passes.
  - `entities/`, `concepts/`, `sources/`, `topics/` — pages by type.

## Notes for readers

- This is a **public mirror** of a private working copy. The only difference is that
  `raw/` holds provenance manifests here instead of full third-party extractions
  (one full example is retained to show the pipeline). See
  [ARCHITECTURE.md](./ARCHITECTURE.md#provenance--the-publicprivate-split).
- It's plain markdown — read it in any editor or rendered on GitHub. No build step, no
  special tooling.
- Dates in the content run into 2026 because sources are filed with their publication
  dates; treat the corpus as a point-in-time snapshot of a fast-moving field.

## License

The original work in this repository — the wiki content, the `ARCHITECTURE.md` design,
and the `CLAUDE.md` specification — is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). Use it, quote it,
build on it; just credit **Brent Mercado** and link back. CC BY (rather than a code
license like MIT) because this repo is prose, design, and documentation, not software.

Third-party source material is **not** mine to license: the `raw/` manifests describe and
link to documents owned by Google, arXiv authors, and others, and the wiki quotes and
paraphrases them under fair use with attribution. Rights to those underlying works remain
with their original owners.
