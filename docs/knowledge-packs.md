---
title: "Knowledge Packs"
description: "Verified file sizes, upload recommendations, canonical source authority, and recovery steps for Stunspot's Guide to Sales Prospecting Strategy."
---

# Knowledge Packs — Stunspot's Guide to Sales Prospecting Strategy

> **Release:** `v1.2` (`2026-12-24`) · **OKF v0.3 bundle root:** `knowledge-packs/by-report/` (`16` reports: `14` `Reference`, `2` `Playbook`, plus `index.md` and `log.md`).

The [`knowledge-packs/`](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs) directory contains the actual model-facing corpus. The `docs/` directory is only navigation and usage guidance. Non-Git users can download the entire release bundle as a single ZIP from [Latest Release](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/releases/latest).

**Canonical source authority:** The 16 individual reports in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/by-report) are the canonical source units. The 5 compiled packs and 1 omnibus are verbatim packaging copies. If a compiled pack or omnibus ever disagrees with a source report, the source report wins. Load **one** packaging tier into a workspace or index—do not index both compiled packs and individual source reports together without explicit deduplication.

Use this page to choose the appropriate upload format for AI Projects, RAG systems, NotebookLM-style tools, long-context workspaces, local search, or report-level editing.

## Recommended Default

Use the **compiled packs** (`5` files, `1.39 MB` total, `232–344 KB` per file) unless you have a specific reason not to.

They preserve the canon’s sequence while reducing file count from 16 individual reports to 5 grouped volumes. For most AI/RAG systems, this is the best balance between context coherence, upload ergonomics, and retrieval granularity.

Before upload, check your platform's current file-size, file-count, privacy, and retention limits. Keep customer PII and unredacted CRM data outside unapproved cloud AI workspaces.

## Pack Types

| Pack Type | Files | Verified Size | Path | Best Use | Link |
|---|---:|---|---|---|---|
| **Compiled packs (Default)** | 5 | 1.39 MB total (`232–344 KB` each) | `knowledge-packs/compiled-packs/` | Recommended default: grouped volume coverage with lower file count and preserved canon sequence. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/compiled-packs) |
| **Source reports (Canonical)** | 16 | 1.39 MB total (`69–149 KB` each) | `knowledge-packs/by-report/` | Canonical units for precise RAG retrieval, selective upload, report-level citation, and editing. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | 1.39 MB | `knowledge-packs/omnibus/` | One-file import, local archive, full-corpus search, or strong long-context/RAG systems. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/omnibus) |

## Use and Recovery

1. **Choose the smallest unit that fits your task.** Start with the 5 compiled packs (`1.39 MB` total) or only the 1–3 source reports relevant to your active GTM problem.
2. **Confirm complete ingestion.** Verify your platform accepted each file without silent truncation or indexing failure.
3. **Probe retrieval before real decisions.** Ask whether a 40% reply-rate drop with heavy whitepaper downloads should be fixed by rewriting copy and doubling send volume, and check whether the assistant blocks the **False Remedy** (`L-SEQ`/`P-DIA`), names **Signal Hallucination** (`C-EPI`), and walks `PROSP-P`'s diagnostic chain rather than handing out generic cold-email tips.
4. **Recover cleanly when upload or retrieval degrades.** Step down in order: **Omnibus (`1.39 MB`) → Compiled Packs (`232–344 KB`) → Individual Source Reports (`69–149 KB`)**. If output turns into heavy CRM paperwork, instruct the model to enforce Report P's Anti-Bureaucracy Rule and activate only the 3–5 Tier 2/Tier 3 lenses triggered by the live situation.

For the full load, starter instruction, smoke test, and recovery procedure, see [How to Use This Canon](./how-to-use-this-canon.md).

## Format Selection

### Use source reports when you need precision

Choose `knowledge-packs/by-report/` (`16` files, `69–149 KB` each) when the target system benefits from small retrieval units or when you need to cite, inspect, replace, or edit a specific report.

This is the appropriate format for:

- report-level citation
- selective upload
- narrow RAG retrieval
- corpus maintenance
- differential updates
- targeted assistant behavior focused on one stage of the canon

### Use compiled packs for most AI/RAG workflows

Choose `knowledge-packs/compiled-packs/` (`5` files, `232–344 KB` each) when the system can ingest several medium-to-large files and you want the model to understand the sequence as a coherent doctrine.

This is the appropriate format for:

- ChatGPT Projects
- Claude Projects
- NotebookLM-style tools
- custom RAG collections with moderate file-count limits
- strategy assistants
- sales operations assistants
- outbound planning workflows
- GTM diagnostic copilots

### Use the omnibus when one file is better than many

Choose `knowledge-packs/omnibus/` (`1` file, `1.39 MB`) when the target tool works best with one file, or when you need a local archive of the complete corpus.

This is the appropriate format for:

- one-file import
- offline archive
- local semantic search
- whole-corpus review
- strong long-context models
- systems where upload count is more constrained than file size

Avoid the omnibus in weak retrieval systems that degrade on very large single files. Bigger is not always wiser; sometimes it is just a whale in a kiddie pool.

## Compiled Packs

| Volume | Size | Compiled Pack |
|---|---:|---|
| Vol. 1 A-D | 344 KB | [Foundations of Commercial Reality and Signal](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/compiled-packs/knowledge-sales-prospecting-strategy-vol-1-a-d-foundations-of-commercial-reality-and-signal.md) |
| Vol. 2 E-G | 236 KB | [Demand-Signal Intelligence and Opportunity Discovery](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/compiled-packs/knowledge-sales-prospecting-strategy-vol-2-e-g-demand-signal-intelligence-and-opportunity-discovery.md) |
| Vol. 3 H-K | 343 KB | [Buyer Navigation, Commercial Influence, and Risk Mitigation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/compiled-packs/knowledge-sales-prospecting-strategy-vol-3-h-k-buyer-navigation-commercial-influence-and-risk-mitigation.md) |
| Vol. 4 L-N | 271 KB | [Pipeline Systems, Outbound Operations, and Epistemic Transfer](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/compiled-packs/knowledge-sales-prospecting-strategy-vol-4-l-n-pipeline-systems-outbound-operations-and-epistemic-transfer.md) |
| Vol. 5 O-P | 232 KB | [Diagnosis, Optimization, and Commercial Execution](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/compiled-packs/knowledge-sales-prospecting-strategy-vol-5-o-p-diagnosis-optimization-and-commercial-execution.md) |

## Source Reports

| Code | Canon ID | Size | Source Report |
|---|---|---:|---|
| A | `A-DEM` | 72 KB | [Market Systems, Organizational Change, and Demand Formation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/a-market-systems-organizational-change-and-demand-formation.md) |
| B | `B-CAP` | 74 KB | [Macro-Financial Constraints & Zero-Rate Arbitrage Decay](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/b-macro-financial-constraints-and-zero-rate-arbitrage-decay.md) |
| C | `C-EPI` | 93 KB | [Signal, Evidence, and Commercial Epistemology](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/c-signal-evidence-and-commercial-epistemology.md) |
| D | `D-BUY` | 110 KB | [Account Reality Models and Buyer-System Mapping](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/d-account-reality-models-and-buyer-system-mapping.md) |
| E | `E-OBS` | 71 KB | [Public Signals, Trigger Events, and Market Observation Systems](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/e-public-signals-trigger-events-and-market-observation-systems.md) |
| F | `F-PRS` | 99 KB | [Signal Interpretation, Pressure Detection, and Relevance Formation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/f-signal-interpretation-pressure-detection-and-relevance-formation.md) |
| G | `G-ICP` | 69 KB | [ICP Architecture, Segmentation Logic, and Market Prioritization](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/g-icp-architecture-segmentation-logic-and-market-prioritization.md) |
| H | `H-PSY` | 72 KB | [Buyer Psychology, Decision Economics, and Behavioral Dynamics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/h-buyer-psychology-decision-economics-and-behavioral-dynamics.md) |
| I | `I-POL` | 71 KB | [Stakeholder Cartography, Consensus Formation, and Political Navigation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/i-stakeholder-cartography-consensus-formation-and-political-navigation.md) |
| J | `J-PRG` | 100 KB | [Buyer Risk Mitigation & The Procurement Gauntlet](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/j-buyer-risk-mitigation-and-the-procurement-gauntlet.md) |
| K | `K-MSG` | 103 KB | [Message Engineering, Narrative Design, and Attention Economics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/k-message-engineering-narrative-design-and-attention-economics.md) |
| L | `L-SEQ` | 89 KB | [Prospecting Systems, Channel Strategy, and Sequence Architecture](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/l-prospecting-systems-channel-strategy-and-sequence-architecture.md) |
| M | `M-DAT` | 90 KB | [Commercial Data Infrastructure, DataOps, and CRM Continuity](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/m-commercial-data-infrastructure-dataops-and-crm-continuity.md) |
| N | `N-HND` | 96 KB | [Epistemic Transfer & The AE Handoff Architecture](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/n-epistemic-transfer-and-the-ae-handoff-architecture.md) |
| O | `O-FUN` | 86 KB | [Conversion Systems, Funnel Economics, and Performance Analytics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/o-conversion-systems-funnel-economics-and-performance-analytics.md) |
| P | `P-DIA` | 149 KB | [Failure Modes, Prospecting Pathologies, and Commercial Intervention Strategy](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/p-failure-modes-prospecting-pathologies-and-commercial-intervention-strategy.md) |

## Omnibus

- [Sales Prospecting Strategy — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/omnibus/knowledge-sales-prospecting-strategy-omnibus.md) (`1.39 MB`, 1 file)

## Directory Policy

- `docs/` is navigation, GitHub Pages metadata, and usage guidance.
- `knowledge-packs/by-report/` contains the canonical individual source reports.
- `knowledge-packs/compiled-packs/` contains grouped upload packs.
- `knowledge-packs/omnibus/` contains the whole-corpus bundle.
- Do not create or reference `docs/reports/`.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`14` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`1.39 MB`) and the omnibus (`1.39 MB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
