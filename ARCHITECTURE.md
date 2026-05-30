# Architecture

This repository is two things at once:

1. **A knowledge base** on Android on-device AI — runtimes, models, hardware, and the
   techniques that make ML run locally on phones.
2. **A designed system for building and maintaining that knowledge base** with an LLM
   agent doing the writing under a fixed set of rules.

This document is about the second thing. If you only want the content, start at
[`wiki/overview.md`](./wiki/overview.md) and [`wiki/index.md`](./wiki/index.md). If you
want to see how it is built and why it is built that way, read on.

The design problem I set out to solve: **an LLM is good at drafting prose but bad at
staying consistent, honest, and traceable across hundreds of edits over months.** Left
unconstrained it invents citations, silently overwrites earlier claims, creates empty
stub pages, and lets the same fact drift into three contradictory versions. The system
here is the set of constraints that make an agent's output trustworthy enough to keep.

## Division of labor

This is a human-directed, agent-maintained system. The split is deliberate:

| | Human (curator) | LLM agent (maintainer) |
|---|---|---|
| **Owns** | What gets ingested; what questions get asked; what ships | Every page under `wiki/` |
| **Decides** | Sources, priorities, when to publish | Page structure, cross-links, synthesis |
| **Never does** | Write wiki pages by hand | Modify `raw/` sources; invent citations |

The human is the editor-in-chief and the agent is the staff writer. The interesting
engineering is in the **contract between them** — written down in
[`CLAUDE.md`](./CLAUDE.md), which is the live specification the agent reads at the start
of every session and follows on every edit. `CLAUDE.md` is not documentation *about* the
system; it *is* the system's control surface. Read it as the core design artifact.

## The layer model

Content is separated into layers by **mutability and degree of transformation**, which
is the single most important design decision in the repo:

```
raw/        immutable source snapshots        — never edited after filing
  │         (provenance: what was read)
  ▼
wiki/sources/   per-source analysis           — claims, contradictions, what changed
  │             (transformation: what it means)
  ▼
wiki/entities/  concrete things               — products, chips, models, orgs
wiki/concepts/  techniques & abstractions      } synthesis: the durable knowledge
wiki/topics/    cross-cutting syntheses        (schema type; none filed yet)
  ▼
wiki/overview.md   running synthesis of the whole domain
```

Two supporting files cut across all layers:

- [`wiki/index.md`](./wiki/index.md) — the catalog; every page with a one-line description.
- [`wiki/log.md`](./wiki/log.md) — append-only history of ingests, lint passes, and any
  queries worth tracking.

(`wiki/topics/` is part of the schema, for synthesis pages that cut across several
entities and concepts, but none have been filed yet — consistent with the *no stubs* rule
below: a topic page is born only when the synthesis actually warrants one.)

Why layer this way? Because **provenance and synthesis have opposite update rules.** A
source, once read, never changes — so `raw/` is immutable. Synthesis must change every
time a new source shifts the picture — so the `wiki/` layers are rewritten freely. Mixing
the two (editing sources, or treating synthesis as append-only) is how knowledge bases rot.
Keeping them in separate layers with opposite rules is what keeps the thing honest over time.

## The integrity rules

These are the constraints that make agent-generated content trustworthy. They live in
[`CLAUDE.md`](./CLAUDE.md); the important ones:

- **Never invent citations.** A claim with no source is marked `(unverified)` until a
  source is filed. The agent does not get to assert facts on its own authority.
- **No stubs.** A page exists only when a real source supports real content on it. Names
  mentioned in passing stay as plain-text mentions with a one-clause hedge until a source
  warrants a dedicated page — at which point the page is born and the mention becomes a
  link in the same edit.
- **Flag contradictions, don't overwrite.** When source X (date) and source Y (date)
  disagree, both claims stay in the wiki with their citations and the conflict is named
  explicitly. The [overview](./wiki/overview.md) tracks the open contradictions; see the
  AICore distribution-mechanism conflict for a worked example.
- **Every claim traces to a source.** Body claims link to a `wiki/sources/` page, which
  links to the `raw/` provenance entry, which links to the original document.
- **Ground in what was read, not in the model's prior knowledge.** The wiki's value is
  that it reflects a specific, curated reading list — not the agent's training data.

A periodic **lint pass** (defined in `CLAUDE.md`) checks the corpus for contradictions,
stale claims, orphan pages, dangling links, index drift, and coverage gaps. It is a
maintenance workflow, not a one-time cleanup.

## Provenance — the public/private split

This public repository is a **mirror** of a private working copy. They differ in exactly
one way, by design.

In the private copy, every file in [`raw/`](./raw/) holds a full paraphrased extraction
of a source document — the raw material the agent reads before writing. In this public
mirror, those files are **provenance manifests**: source metadata (title, author,
publisher, date, URL, how it was accessed) plus a link to the original and to the wiki's
analysis of it. The long extractions of third-party content are not republished here.

This is a deliberate decision, and it is worth being explicit about the reasoning,
because the judgment behind it is part of what this repo is meant to demonstrate:

- **The provenance layer is load-bearing and stays.** Removing `raw/` would break the
  integrity model — claims would trace to nothing. So the layer remains; only its
  *contents* change.
- **Facts are not copyrightable; expression is.** The analysis in `wiki/sources/` and the
  synthesis in `wiki/` are original work and ship in full. The bulk re-hosting of
  reformatted third-party articles is the part with the weakest claim to being mine and
  the least added value to a reader — so the public mirror keeps the pointer and drops
  the copy.
- **A reader loses nothing material.** The claims, quotes, and data points from each
  source already live in its `wiki/sources/` analysis page, framed and cross-linked. The
  manifest just anchors them to a real, attributed, linkable document.

**One exception is retained as a teaching example:**
[`raw/2024-03-18-yin-llmaas-paper.md`](./raw/2024-03-18-yin-llmaas-paper.md) keeps its
full extraction. It paraphrases an openly available arXiv preprint and is kept whole so a
reader can see what a raw ingest actually looks like *before* it becomes a
[source page](./wiki/sources/2024-03-18-yin-llmaas-paper.md) and feeds the
[LLMaaS concept page](./wiki/concepts/llmaas.md). One example is enough to make the
pipeline concrete; more would just be duplication.

## The workflows

Three repeatable workflows, each specified in [`CLAUDE.md`](./CLAUDE.md):

- **Ingest** — read a source fully → discuss the takeaways with the curator → file a
  source page → update the 5–15 affected entity/concept pages → create new pages for
  anything material that lacks one → update the overview, index, and log. Contradictions
  with existing pages are flagged, never silently resolved.
- **Query** — answer from the wiki with inline citations; if a claim isn't backed by a
  filed source, say so; offer to file substantive answers so the work compounds.
- **Lint** — the health check described above.

## What to read, in order

1. [`CLAUDE.md`](./CLAUDE.md) — the specification the agent follows. The real artifact.
2. [`wiki/overview.md`](./wiki/overview.md) — the system's output at full strength.
3. [`wiki/concepts/llmaas.md`](./wiki/concepts/llmaas.md) — a representative synthesis page.
4. [`raw/2024-03-18-yin-llmaas-paper.md`](./raw/2024-03-18-yin-llmaas-paper.md) → its
   [source page](./wiki/sources/2024-03-18-yin-llmaas-paper.md) — the ingest pipeline,
   raw material to finished analysis, on one example.
