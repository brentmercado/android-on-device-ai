# Raw sources — provenance layer

This directory is the **immutable provenance layer** of the knowledge base. Every claim
in the wiki traces back through a [`wiki/sources/`](../wiki/sources/) analysis page to an
entry here, and from here to the original document. The LLM agent reads from this
directory but never writes to it.

## What these files are in this public mirror

In the **private working copy**, each file here holds a full paraphrased extraction of a
source document — the raw material read before any synthesis.

In this **public mirror**, each file is a **provenance manifest**: the source metadata
(title, author, publisher, date, URL, how it was accessed) plus a link to the original
and to the wiki's analysis of it. The long extractions of third-party content are not
republished here.

Why: the provenance layer is load-bearing (claims must trace to a real document), but the
bulk re-hosting of reformatted third-party articles is the part with the weakest claim to
originality and the least value to a reader — the analysis and synthesis that *is*
original work lives in [`wiki/`](../wiki/) and ships in full. See
[ARCHITECTURE.md](../ARCHITECTURE.md#provenance--the-publicprivate-split) for the full
rationale.

**One file is kept as a full extraction** —
[`2024-03-18-yin-llmaas-paper.md`](./2024-03-18-yin-llmaas-paper.md) — as a single
example of what a raw ingest looks like before synthesis. It paraphrases an openly
available arXiv preprint.

## Filing conventions (private copy)

- **Immutable.** Don't edit a source after filing it. If a source updates, file the new
  version as a new file and let the wiki note the supersession.
- **Filenames:** lowercase, hyphenated, date-prefixed: `2026-03-12-google-ai-edge-litert.md`.
- **One manifest per source**, with metadata at the top and a link to its analysis page.
