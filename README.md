<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Sales Prospecting Strategy — A model-facing canon for demand-signal architecture, buyer-system mapping, and AI/RAG prospecting reasoning.">
</p>

# Stunspot's Guide to Sales Prospecting Strategy

**A model-facing canon for demand-signal architecture, buyer-system mapping, and AI/RAG prospecting reasoning.**

![Status](https://img.shields.io/badge/status-canon_v1.2-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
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

- [Latest Release (ZIP download)](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/releases/latest) — download the full release archive directly with no Git required.
- [Canon Map](./docs/canon-map.md) — the report sequence, conceptual spine, and 16 operational Canon Artifact IDs (`A-DEM` through `P-DIA`).
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — reliable load, smoke-test, prompt, and recovery workflows for humans, AI Projects, RAG, and long-context systems.
- [Knowledge Packs](./docs/knowledge-packs.md) — exact file sizes, canonical authority rules, and which upload format fits your tool.
- [Status](./STATUS.md) — release maturity, contents, and boundaries.
- [Manifest](./MANIFEST.md) — complete file inventory and source-to-output mappings.

---

## 60-Second Quickstart

### 1. Get the Files

Pick the download path that matches how you work:

- **No Git required (full bundle):** Download the [Latest Release archive](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/releases/latest) and extract the `knowledge-packs/` folder.
- **Individual Markdown packs:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) on GitHub and download only the volume `.md` files you need (`232–344 KB` each).
- **Git clone:** Run `git clone https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy.git` for local search, citation, or custom RAG indexing.

### 2. Choose the Upload Tier

The canonical source reports live in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/). Compiled packs and the omnibus are verbatim bundles compiled from those 16 source reports without drift; load **one** tier (avoid indexing both compiled packs and source reports together without deduplication).

| Format | Files | Verified Size | Location | Best Use |
|---|---:|---|---|---|
| **Compiled packs (Recommended default)** | 5 | 1.39 MB total (`232–344 KB` each) | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Recommended default for ChatGPT Projects, Claude Projects, NotebookLM, and multi-file RAG workspaces; preserves Volumes 1–5 cleanly. |
| **Source reports (Canonical)** | 16 | 1.39 MB total (`69–149 KB` each) | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Canonical A–P source units; best for granular RAG retrieval, selective single-stage uploads, citation, and editing. |
| **Omnibus** | 1 | 1.39 MB | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, local archive, full-corpus search, or long-context platforms that handle a single `1.39 MB` file cleanly. |

Check your platform's file-size, privacy, and retention rules before uploading. Avoid pasting unredacted customer PII, sensitive CRM exports, or confidential commercial data into unapproved cloud AI tools.

### 3. Paste a Starter Instruction

Attach the 5 compiled packs (or just the volumes relevant to your GTM question) and give your assistant this frame:

```text
Use Stunspot's Guide to Sales Prospecting Strategy as governing commercial reasoning doctrine, not generic sales-blog tips. Apply Report P's Registry and Commercial Lens-Trigger Routing Matrix across Canon IDs A-DEM through P-DIA: keep Tier 1 foundations (A-DEM, B-CAP, C-EPI, D-BUY, E-OBS, F-PRS, G-ICP) lightweight, activate only the 3–5 Tier 2/Tier 3 lenses triggered by the live commercial situation (for example H-PSY/I-POL/J-PRG for stalled enterprise deals, K-MSG/L-SEQ for outbound design, N-HND for AE handoffs, or O-FUN/P-DIA for funnel breakdown), and apply the Decision-Delta Test so outputs never bloat into CRM paperwork. Preserve the canon's ontology: an event is not a signal, a signal is not active demand, an account is not a buyer-system, budget availability is not budget legitimacy, and activity is not pipeline truth. When observed CRM telemetry, current market behavior, or qualified compliance counsel conflicts with the Guide, reality and counsel win.
```

When using the canon with an AI assistant, make sure those six ontology guardrails survive intact:

- an event is not automatically a signal
- a signal is not automatically active demand
- an account is not the same thing as a buyer-system
- budget availability is not the same thing as budget legitimacy
- a meeting is not pipeline unless the evidence chain survives qualification
- high activity can be a symptom of system failure, not proof of prospecting health

That little ontology guardrail prevents a remarkable amount of revenue theater. Tiny mercy. Large effect.

### 4. Run a 1-Prompt Smoke Test ("How to tell it worked")

Ask this realistic RevOps/outbound prompt immediately after loading the corpus:

> *Our mid-market email reply rates dropped 40% this quarter even though our intent platform shows plenty of whitepaper downloads. Should we rewrite the sequence copy and double send volume to hit our meeting target?*

- **Cold generic answer (canon not loaded or ignored):** Gives generic outbound-blog advice ("A/B test subject lines, personalize the opener, shorten your copy, add LinkedIn touches, and gradually ramp volume").
- **Canon-grounded answer (worked):** Blocks the **False Remedy** of doubling volume (warning that it accelerates **Deliverability Burn** and **Channel Saturation** under `L-SEQ`/`P-DIA`), flags **Signal Hallucination** (`C-EPI`/`E-OBS`/`P-DIA`) where single-contact whitepaper downloads are mistaken for triangulated active demand, and runs `PROSP-P`'s **Symptom-to-Root-Cause Diagnostic Chain** and **PFMEA `RPN`** triage across targeting (**ICP Drift** / **Static-Fit Addiction**, `G-ICP`), deliverability (`L-SEQ`), and cohort funnel economics (`O-FUN`) before touching copy or send volume.

### 5. Quick Recovery

- **Upload rejected or truncated:** Step down from `Omnibus` (`1.39 MB`, 1 file) → `Compiled Packs` (`232–344 KB` each, 5 files) → `Individual Source Reports` (`69–149 KB` each) for only the volume or stage your task requires.
- **Model ignores the canon or falls back to generic sales tips:** Narrow the uploaded files to 1–2 relevant volumes or reports and name the exact report or Canon IDs in your prompt (for example, `PROSP-C` `C-EPI` for signal validation or `PROSP-P` `P-DIA` for outbound failure diagnosis).
- **Output turns into bureaucratic CRM paperwork:** Instruct the model to apply Report P's Anti-Bureaucracy Rule and Decision-Delta Test—activate only the 3–5 Tier 2 or Tier 3 lenses triggered by the live situation rather than populating all 16 artifacts at once.

---

## Corpus Shape

- **16 source reports** (`A`–`P`, `1.39 MB` total) in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **16 unified operational Canon Artifact IDs** (`A-DEM` through `P-DIA`), defined in each owning report and unified in Report P's Registry and Lens-Trigger Routing Matrix
- **5 compiled packs** (`Vol. 1`–`Vol. 5`, `1.39 MB` total) in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 complete omnibus** (`1.39 MB`) in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

The 16 individual reports in `knowledge-packs/by-report/` are the canonical source authority. If a compiled pack or omnibus ever differs from a source report, the source report wins.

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

## Evidence, Limitations, and Scope

This canon was constructed through AI-assisted research and synthesis using GPT and Gemini Deep Research, followed by a `v1.1` reconciliation, citation-cleaning, and unification pass. That method enables broad structured synthesis across commercial economics, buyer systems, data operations, and failure diagnosis; it does not make every statistic, benchmark, platform threshold, or regulatory summary independently verified, permanently current, or universally applicable.

The `v1.2` status guarantees structural and packaging completeness—all 16 canonical **A–P** reports and all 16 operational Canon Artifact IDs (`A-DEM` through `P-DIA`) are present, unified through Report P's Registry and Lens-Trigger Routing Matrix, and verbatim-compiled into the 5 volume packs and 1 omnibus without drift. It does **not** claim independently audited empirical accuracy on every passage, guaranteed pipeline lift, comparative model benchmarks, or regulatory compliance clearance.

**Reality wins:** treat the Guide as commercial reasoning doctrine and diagnostic reference, not as proof of account demand or guaranteed conversion economics. Verify high-impact claims, conversion assumptions, sender-deliverability rules, and commercial forecasts against live CRM telemetry, primary sources, and real market responses. Whenever verified reality contradicts the canon, reality wins and the canon should be corrected.

**Explicit domain boundary:** This canon is **not legal, data-privacy, financial, or outbound-compliance advice**. Outbound, privacy, and commercial-contact regulations—including GDPR, ePrivacy/PECR national B2B rules, CCPA/CPRA, CAN-SPAM, TCPA, and local telecommunications or marketing laws—vary by jurisdiction and change over time. Verify current legal and compliance requirements with qualified legal counsel before launching outbound campaigns, scraping or enriching personal data, or automating commercial contact.

If you spot a factual error, stale regulatory or platform rule, broken link, or corpus-hygiene issue, please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/issues/new/choose) with the affected report, passage, and supporting evidence.

---

## Release Metadata, Citation, License, and Support

- **Version:** `1.2` (released `2026-12-24`; v1.1 reconciliation `2026-12-22`)
- **Author:** Sam “stunspot” Walker / [Collaborative Dynamics](https://www.collaborative-dynamics.com/)
- **Archive DOI:** [10.5281/zenodo.21039256](https://doi.org/10.5281/zenodo.21039256)
- **Surfaces:** [GitHub Repository](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy) · [GitHub Pages Site](https://stunspot.github.io/stunspots-guide-to-sales-prospecting-strategy/) · [Latest Release](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/releases/latest)
- **Citation:** Cite this repository using [`CITATION.cff`](./CITATION.cff). For reproducible citations, record the commit SHA or release tag, DOI, and access date.
- **License:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE.md). Commercial use is allowed with attribution; do not imply endorsement by Sam “stunspot” Walker or Collaborative Dynamics.
- **Support & Governance:** See [Support](./SUPPORT.md), [Contributing](./CONTRIBUTING.md), and [Security](./SECURITY.md) for corrections, contributions, and sensitive-issue handling.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
