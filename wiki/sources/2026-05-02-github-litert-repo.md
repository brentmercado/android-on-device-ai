---
title: "LiteRT main GitHub repository (`google-ai-edge/LiteRT`)"
type: source
created: 2026-05-02
updated: 2026-05-02
url: https://github.com/google-ai-edge/LiteRT
fetched: 2026-05-02
publisher: Google (`google-ai-edge` GitHub organization)
publication_date: continuously updated; latest release v2.1.4 (Apr 13, 2026)
raw: ../../raw/2026-05-02-github-litert-repo.md
tags: [google, litert, github, repo, apache-2-0, bazel, c++, vendor-npu, intel, broadcom, raspberry-pi, ane]
---

# LiteRT main GitHub repository (`google-ai-edge/LiteRT`)

The canonical LiteRT main repo. Different source type than docs — repo metadata, README, and source-tree structure. Modest yield with a few useful new data points: latest version progression (**v2.1.4**), confirmation that `tflite/` and `litert/` source-tree directories coexist (concrete evidence behind the "backward compatibility" guarantee), and a **"Coming soon" NPU vendor list** that materially expands the wiki's vendor awareness (Intel, Broadcom, Raspberry Pi, ANE).

## Citation

- **URL:** https://github.com/google-ai-edge/LiteRT
- **Type:** GitHub repository (continuously updated).
- **Latest release at fetch:** v2.1.4 (2026-04-13).
- **Fetched:** 2026-05-02.
- **Snapshot:** [raw/2026-05-02-github-litert-repo.md](../../raw/2026-05-02-github-litert-repo.md)

## TL;DR

LiteRT main repo at `github.com/google-ai-edge/LiteRT`, Apache-2.0, C++ primary (71%), Bazel-built. Latest release **v2.1.4** (Apr 13, 2026) — confirms active patching of the v2.x line beyond the v2.1.0 the wiki had from Dec 2025. Source-tree contains both `litert/` and **`tflite/`** directories (legacy code coexists with the new code). NPU vendor matrix lists **Intel, Broadcom, Raspberry Pi, ANE as "coming soon"** in addition to the production Qualcomm + MediaTek (and Google Tensor via separate SDK). 2.3k stars / 4,650 commits / 1.6k open PRs (high; likely automated). NNAPI still unmentioned (18 sources). LiteRT-LM repo URL is **lowercase** `github.com/google-ai-edge/litert-lm` (wiki had `LiteRT-LM` from prior source). Cross-source ambiguity flagged: this README links to `litert-torch` for PyTorch conversion; prior sources linked to `ai-edge-torch`.

## Key claims

1. **Repo metadata:** Apache-2.0 license; C++ 71.2% / MLIR 7.5% / HTML 5.5% / Python 4.6% / Starlark 4.0% / C 2.0% / Other; Bazel primary build, CMake secondary, Docker container available.
2. **Latest release: v2.1.4** (Apr 13, 2026). 14 listed releases plus "+13 more." Wiki had v2.1.0 as latest 2.x from Dec 2025; v2.1.x has been patched 4× since.
3. **Source-tree coexistence of `tflite/` and `litert/` directories** — concrete evidence behind the Sep 2024 rename's "code unchanged" guarantee.
4. **NPU "Coming soon" vendor matrix** introducing first wiki references to: **Intel, Broadcom, Raspberry Pi, Apple Neural Engine (ANE)**. Also "Coming soon" for Google Tensor (currently behind separate Tensor ML SDK with experimental access).
5. **Repo metrics at fetch:** 2.3k stars, 294 forks, 4,650 commits on main, 85 open issues, 1.6k open PRs (high; likely includes automated CI/dep PRs).
6. **Description framing:** "successor to TensorFlow Lite" — slightly stronger than "renamed from" used in prior sources. Reinforces the evolution narrative.
7. **LiteRT-LM repo URL is lowercase:** `github.com/google-ai-edge/litert-lm`. Wiki had `LiteRT-LM` from prior source (case-insensitive on GitHub but lowercase is the canonical form).
8. **PyTorch repo ambiguity:** README links `github.com/google-ai-edge/litert-torch`; prior wiki sources (Apr 2026 LiteRT overview, Jan 2026 production graduation) linked `github.com/google-ai-edge/ai-edge-torch`. Whether these are two distinct repos or one redirects is unresolved.
9. **First wiki reference to a LiteRT codelab:** `developers.google.com/codelabs/litert-image-segmentation-android`.
10. **Patches in `third_party/`** suggest active Windows-compatibility work + tokenizer integration: `PATCH.flatbuffers_windows_no_bash`, `PATCH.protobuf_port_msvc_compat`, `PATCH.sentencepiece`.
11. **NNAPI not mentioned** in the README. Across now 18 wiki sources.

## Notable details

- **"Choose Your Adventure" four developer paths** in the README: PyTorch converter / first-time on-device ML / performance maximization / GenAI deployment. The third path explicitly pairs LiteRT API with LiteRT-LM, reinforcing the LiteRT/LiteRT-LM relationship.
- **Kaggle URL** still uses `framework=tfLite` filter param, not `litert` — Kaggle's URL infrastructure hasn't fully migrated to the new name.
- **CODE_OF_CONDUCT, CONTRIBUTING, SECURITY** all present.

## Contradictions / agreements with other sources

vs. [Dec 2025 LiteRT for Android](./2025-12-24-litert-android.md):

- **v2.1.0 → v2.1.4 progression** confirmed via the repo's release page. Wiki's prior anchor at v2.1.0 is now stale; v2.1.4 is current.
- **NDK r26a requirement** not directly visible in the repo extraction (would need to inspect WORKSPACE / build configs); no contradiction.

vs. [Apr 2026 LiteRT overview](./2026-04-21-litert-overview.md):

- **Vendor NPU set is consistent** for production-shipped vendors (Qualcomm + MediaTek); this README adds the "Coming soon" Intel / Broadcom / Raspberry Pi / ANE expansion list.
- **Authoring frameworks:** the README's "Choose Your Adventure" path for PyTorch is consistent with the docs' PyTorch / TF / JAX list.

vs. [Jan 2026 LiteRT Universal Framework post](./2026-01-28-litert-universal-framework-blog.md):

- **NPU general availability** confirmed in README ("previously Early Access, now general availability") — consistent with the Jan 2026 production graduation date.
- **`litert-torch` vs `ai-edge-torch` repo URLs** — cross-source ambiguity. Jan 2026 source had `ai-edge-torch` as the canonical PyTorch repo; this README has `litert-torch`. Could be aliased / redirected; needs separate verification.

vs. [Sep 2024 rename announcement](./2024-09-04-tensorflow-lite-is-now-litert-blog.md):

- **`tflite/` directory still present** alongside `litert/` — physical evidence of the announcement's "code unchanged" guarantee for backward compatibility.
- **"Successor to TensorFlow Lite"** README framing is slightly stronger than the rename announcement's "now LiteRT" — describing the rename as evolution rather than just renaming.

## Resolved / partially resolved open questions

- **Latest LiteRT version** — v2.1.4 (Apr 13, 2026). Wiki anchor updated.
- **LiteRT license** — Apache-2.0 confirmed.
- **Source-tree backward compatibility** — `tflite/` directory still present as concrete evidence.
- **Aspirational NPU vendor expansion** — Intel, Broadcom, Raspberry Pi, ANE on the roadmap.
- **`litert-lm` GitHub repo URL canonical casing** — lowercase.

## New / refined open questions

- **`litert-torch` vs `ai-edge-torch`** — same repo (one redirects)? Different repos with overlapping scope? Cross-source ambiguity.
- **When do "Coming soon" NPU vendors land?** No timeline given.
- **What does Google Tensor "Coming soon" mean** in this matrix vs the existing Tensor ML SDK experimental-access path?
- **Why are there 1.6k open PRs?** Automated CI / dep-bump PRs is plausible; unresolved.
- **Specific LiteRT v2.1.x patch-release notes** — would inspect each release's notes to see what changed in v2.1.1, v2.1.2, v2.1.3, v2.1.4.

## Pages updated

No new entity pages.

Updates:
- [LiteRT](../entities/litert.md) — latest version v2.1.4 (Apr 13, 2026); repo metadata (Apache-2.0, C++ 71%, Bazel build, 2.3k stars); coexistence of `litert/` and `tflite/` source-tree directories noted as concrete backward-compatibility evidence; "Coming soon" NPU vendor list (Intel / Broadcom / Raspberry Pi / ANE) added to the hardware acceleration section; codelab link.
- [LiteRT-LM](../entities/litert-lm.md) — minor: confirm `github.com/google-ai-edge/litert-lm` lowercase URL casing.

Other:
- [Overview](../overview.md) — "Coming soon" NPU vendor open questions added; LiteRT version progression note refined.
- [Index](../index.md) — added this source.
- [Log](../log.md) — appended ingest entry.

Per the no-stubs rule:
- **No new entities for Intel / Broadcom / Raspberry Pi / ANE NPU support** — each is a "coming soon" marker without further detail. They live as inline mentions on LiteRT until a vendor-specific source is ingested.
- **No new entity for the LiteRT codelab** — single mention, no description.
- **No new entity for `litert-torch` separate from `ai-edge-torch`** — flagged as cross-source ambiguity until resolved.
