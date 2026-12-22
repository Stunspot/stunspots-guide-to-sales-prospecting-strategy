<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Sales Prospecting Strategy — A model-facing canon for demand-signal architecture, buyer-system mapping, and AI/RAG prospecting reasoning.">
</p>

# Stunspot's Guide to Sales Prospecting Strategy

**A model-facing canon for demand-signal architecture, buyer-system mapping, and AI/RAG prospecting reasoning.**

![Status](https://img.shields.io/badge/status-canon_v1.1-darkgreen)
![Source Reports](https://img.shields.io/badge/source_reports-16-blue)
![Canon Artifacts](https://img.shields.io/badge/canon_artifacts-16-teal)
![Compiled Packs](https://img.shields.io/badge/compiled_packs-5-blueviolet)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039256.svg)](https://doi.org/10.5281/zenodo.21039256)

A machine-readable knowledge canon by Sam “stunspot” Walker / Collaborative Dynamics.

*Stunspot's Guide to Sales Prospecting Strategy* is a Markdown-native Advanced Knowledge Base built primarily for AI/RAG ingestion, project knowledge, long-context workspaces, and model-assisted commercial reasoning.

Its main audience is the model.

Human readers can use it as a field manual, but its deeper purpose is practical augmentation: to give an assisting model the vocabulary, distinctions, causal frames, evidence rules, and diagnostic procedures needed to reason about B2B prospecting as a socio-technical system rather than a volume game.

The canon’s central premise is simple:

> Prospecting is not contact acquisition. It is the evidence-disciplined reading of organizational pressure, commercial legitimacy, buyer-system structure, risk tolerance, and timing.

This repository is therefore less a “sales tips” library than a structured reasoning substrate for demand-signal architecture: how markets create pressure, how organizations translate pressure into priority, how external traces become evidence, how buyer-systems form, how messages earn attention, how outbound operations preserve memory, and how GTM teams diagnose failure without mistaking activity for truth.

Use it as reference material.
Use it as RAG substrate.
Use it as project knowledge.
Use it as doctrine for AI agents, sales strategists, outbound analysts, revenue operators, and GTM builders working on evidence-backed prospecting systems.

Part of the Stunspot’s Guide to… Advanced Knowledge Base Library
Browse the full library:
[Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Canon Map](./docs/canon-map.md) — the report sequence, conceptual spine, and 16 operational Canon Artifact IDs (`A-DEM` through `P-DIA`).
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — practical workflows for humans, AI Projects, RAG, and long-context systems.
- [Knowledge Packs](./docs/knowledge-packs.md) — which upload format to use and why.
- [Status](./STATUS.md) — release maturity, contents, and limitations.
- [Manifest](./MANIFEST.md) — complete file inventory and source-to-output mappings.

---

## Corpus Shape

- **16 source reports** (`A`–`P`) in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **16 unified operational Canon Artifact IDs** (`A-DEM` through `P-DIA`), defined in each owning report and unified in Report P's Registry and Lens-Trigger Routing Matrix
- **5 compiled packs** in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 complete omnibus** in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

`docs/` contains navigation, GitHub Pages scaffolding, brand assets, and usage guidance. It is not the source-report corpus. Individual reports live only in `knowledge-packs/by-report/`; compiled upload bundles live in `knowledge-packs/compiled-packs/`; the whole-corpus bundle lives in `knowledge-packs/omnibus/`.

There is no `docs/reports/` directory.

---

## What This Canon Covers

The canon runs from report **A** through **P**, moving from commercial reality to execution diagnostics:

- organizational demand formation, institutional pressure, and budget legitimacy (`A-DEM`)
- macro-financial constraints, capital discipline, hurdle-rate wedges, and post-zero-rate sales reality (`B-CAP`)
- signal interpretation, evidence hierarchy, commercial epistemology, and confidence calibration (`C-EPI`)
- account reality models, buyer-system mapping, stakeholder cartography, and political navigation (`D-BUY`, `I-POL`)
- public signal systems, trigger events, pressure interpretation, ICP architecture, and dynamic prioritization (`E-OBS`, `F-PRS`, `G-ICP`)
- buyer psychology, decision economics, indecision risk, procurement risk, and approval friction (`H-PSY`, `J-PRG`)
- message engineering, attention economics, narrative framing, and safe next actions (`K-MSG`)
- prospecting systems, channel strategy, sequence architecture, and outbound compliance (`L-SEQ`)
- commercial data infrastructure, CRM continuity, RAG memory, and AE handoff design (`M-DAT`, `N-HND`)
- funnel economics, conversion analytics, failure modes, prospecting pathologies, and unified intervention routing (`O-FUN`, `P-DIA`)

The recurring doctrine is that the commercial state of an account is hidden. A model or practitioner must infer it from evidence, preserve uncertainty, test competing hypotheses, and select actions only when confidence clears the economic threshold of the intended motion.

---

## Who This Is For

This repository is most useful for:

- AI assistants and RAG systems supporting sales strategy, outbound planning, or revenue operations
- GTM strategists designing account prioritization, signal interpretation, and prospecting motions
- SDR/BDR leaders building evidence-backed outbound systems instead of pure activity machines
- RevOps teams working on CRM hygiene, routing logic, intent-data interpretation, and funnel diagnostics
- founders and consultants designing B2B growth systems under capital discipline
- prompt engineers and knowledge-system builders who need a structured commercial reasoning substrate

Human readers should expect dense canon prose, not a lightweight sales blog. The files are intentionally written for retrieval quality, source traceability, terminology stability, and model reasoning.

---

## How To Load It

For most AI systems, start with the **compiled packs**:

| Format | Location | Best Use |
|---|---|---|
| **Source reports** | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Precise retrieval, selective upload, citation, report-level editing, and narrow context loading. |
| **Compiled packs** | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Recommended default for AI Projects, RAG collections, and tools with moderate file-count limits. |
| **Omnibus** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, local archive, full-corpus search, or systems that handle very large single files well. |

When using the canon with an AI assistant, tell the model to preserve these distinctions:

- an event is not automatically a signal
- a signal is not automatically active demand
- an account is not the same thing as a buyer-system
- budget availability is not the same thing as budget legitimacy
- a meeting is not pipeline unless the evidence chain survives qualification
- high activity can be a symptom of system failure, not proof of prospecting health

That little ontology guardrail prevents a remarkable amount of revenue theater. Tiny mercy. Large effect.

---

## Repository Structure

```text
.
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   └── workflows/
│       └── line-ending-policy.yml
├── CHANGELOG.md
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE.md
├── MANIFEST.md
├── README.md
├── SECURITY.md
├── STATUS.md
├── SUPPORT.md
├── manifest.json
├── docs/
│   ├── _config.yml
│   ├── _layouts/
│   │   └── default.html
│   ├── assets/
│   │   ├── brand/
│   │   └── css/
│   │       └── style.css
│   ├── canon-map.md
│   ├── how-to-use-this-canon.md
│   ├── index.md
│   └── knowledge-packs.md
└── knowledge-packs/
    ├── README.md
    ├── by-report/
    │   └── 16 individual source reports (A–P)
    ├── compiled-packs/
    │   └── 5 grouped upload packs (Vol. 1–Vol. 5)
    └── omnibus/
        └── 1 complete omnibus bundle (A–P)
```

---

## Release Metadata

Version: **1.1**
Released: **2026-12-22**
License: **Creative Commons Attribution 4.0 International (CC BY 4.0)**
DOI: **https://doi.org/10.5281/zenodo.21039256**

GitHub: https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy
Pages: https://stunspot.github.io/stunspots-guide-to-sales-prospecting-strategy/

---

## Disclaimer

This repository is a knowledge corpus for research, education, design, strategy, and AI/RAG use. It is not legal, financial, regulatory-compliance, or professional sales advice. High-impact claims, strategic decisions, outbound compliance interpretations, and revenue forecasts should be verified against current primary sources, qualified legal counsel, and local business context before use.
