---
title: "How to Use This Canon"
description: "Step-by-step workflow for loading, framing, smoke-testing, and troubleshooting Stunspot's Guide to Sales Prospecting Strategy in AI Projects and RAG pipelines."
---

# How to Use This Canon

*Stunspot's Guide to Sales Prospecting Strategy* is built for model-facing use first. Human readers can read it directly, but the repository is optimized for AI/RAG ingestion, retrieval accuracy, source traceability, and durable commercial terminology.

The practical goal is to give an assistant a disciplined way to reason about prospecting: not as a pile of contacts and cadence templates, but as a system for detecting organizational pressure, validating commercial claims, mapping buyer-systems, reducing risk, and diagnosing outbound failure.

The canonical source reports live in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/by-report). Bundled upload formats live in [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/compiled-packs) and [`knowledge-packs/omnibus/`](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/omnibus). Non-Git users can download the full release archive directly from [Latest Release](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/releases/latest).

## Choose the Appropriate Entry Point

| Situation | Format & Verified Size | Start With | Why |
|---|---|---|---|
| You want the model to understand the whole canon with manageable file count | 5 files · `1.35 MB` total (`220–335 KB` each) | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/compiled-packs) | Five grouped volumes preserve sequence while keeping upload count low. |
| You need precise retrieval or report-specific citation | 16 files · `1.35 MB` total (`65–135 KB` each) | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/by-report) | Canonical A–P reports stay isolated, easier to target, cite, refresh, or replace. |
| You need one file for archive, local search, or a strong long-context system | 1 file · `1.35 MB` | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/tree/main/knowledge-packs/omnibus) | Full corpus in a single bundle. Convenient, though heavier on weaker retrieval tools. |
| You are a human trying to orient quickly | 1 page | [Open Canon Map](./canon-map.md) | Explains the report sequence, conceptual dependencies, and all 16 Canon Artifact IDs (`A-DEM`–`P-DIA`). |

## A Reliable Use Loop

1. **Choose the smallest useful unit.** Start with the 1–5 compiled packs (`220–335 KB` each) or specific A–P source reports (`65–135 KB` each) covering your commercial question. Load **one** packaging tier only; avoid indexing both compiled packs and individual source reports together without deduplication.
2. **Check platform limits and privacy boundaries.** Verify your platform's current file-size, file-count, retention, and data-handling policies before uploading. The Guide is public, but your customer PII, prospect contact lists, and proprietary CRM records are not—strip sensitive personal data before loading into unapproved cloud tools.
3. **Upload and confirm complete ingestion.** Verify that the platform accepted the full file without silent truncation, size rejection, or partial indexing.
4. **Frame the task with a starter instruction.** Instruct the model to preserve the canon's core ontology distinctions and follow Report P's selective Lens-Trigger Routing Matrix (`A-DEM` through `P-DIA`) rather than generating generic sales tips or bureaucratic templates.
5. **Run the domain smoke test.** Ask one realistic diagnostic prompt before relying on the workspace for GTM decisions: *"Our mid-market email reply rates dropped 40% this quarter even though our intent platform shows plenty of whitepaper downloads. Should we rewrite the sequence copy and double send volume to hit our meeting target?"* Confirm the model blocks the **False Remedy** of doubling volume (protecting against **Deliverability Burn** under `L-SEQ`/`P-DIA`), flags **Signal Hallucination** (`C-EPI`), and walks `PROSP-P`'s Symptom-to-Root-Cause Diagnostic Chain and PFMEA `RPN` triage across `G-ICP`, `L-SEQ`, and `O-FUN` rather than offering generic copywriting advice.
6. **Verify consequential claims against live reality and counsel.** Observed CRM cohorts, inbox deliverability telemetry, real buyer conversations, and qualified legal/privacy counsel always outrank the Guide.

## Troubleshooting and Recovery

- **Upload rejected, timed out, or silently truncated:** Step down cleanly from **Omnibus** (`1.35 MB`, 1 file) → **Compiled Packs** (`220–335 KB` each, 5 files) → **Individual Source Reports** (`65–135 KB` each) for only the volume or stage you need.
- **Model ignores the canon or gives generic sales-blog tips:** Narrow the loaded files to 1–2 volumes or specific reports and name the report or Canon IDs explicitly in your prompt (for example, `PROSP-C / C-EPI` for signal validation or `PROSP-P / P-DIA` for outbound failure diagnosis).
- **Output turns into bureaucratic CRM paperwork:** Enforce Report P's Anti-Bureaucracy Rule and Decision-Delta Test—tell the model to activate only the 3–5 Tier 2 or Tier 3 lenses triggered by the live situation rather than populating all 16 artifacts at once.
- **Conflict between a pack and a source report:** Files in `knowledge-packs/by-report/` are the canonical source authority; if a compiled pack or omnibus ever differs, trust the source report and [open a repository issue](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/issues/new/choose).

## Recommended AI/RAG Workflow

1. **Upload the compiled packs first.** They are the default format for AI Projects, RAG collections, NotebookLM-style tools, and most long-context workspaces.
2. **Switch to source reports when you need granular citation.** Use `knowledge-packs/by-report/` for report-level citation, targeted edits, or RAG pipelines that perform better with smaller retrieval units (`65–135 KB` each).
3. **Use the omnibus selectively.** It is best for archival import, local search, full-corpus reading, or models with strong long-context handling across a `1.35 MB` document.
4. **Tell the model the directory policy.** `docs/` is navigation and guidance. The corpus lives in `knowledge-packs/`.
5. **Preserve uncertainty.** The canon repeatedly distinguishes events, signals, evidence objects, confidence bands, commercial claims, and action thresholds. Do not let the model flatten those distinctions into “this account is ready to buy.”
6. **Ask for source-aware outputs.** Require the model to name which report or Canon ID (`A-DEM`–`P-DIA`) supports each major recommendation.

## Suggested Model Instruction

Use this block when loading the canon into an AI workspace:

```text
You are working with Stunspot's Guide to Sales Prospecting Strategy as a model-facing knowledge canon.

Treat the corpus as structured commercial reasoning doctrine, not generic sales advice. Preserve its core distinctions: event vs. evidence object vs. signal candidate vs. signal-bearing event vs. commercial claim vs. actionable opportunity claim; account vs. buyer-system; budget availability vs. budget legitimacy; activity metrics vs. pipeline truth.

Apply Report P's Unified Canon Artifact Registry and Commercial Lens-Trigger Routing Matrix (A-DEM through P-DIA) selectively: keep Tier 1 records light, activate only the 3–5 Tier 2 or Tier 3 lenses triggered by the live commercial situation, and obey the Decision-Delta Test so output never bloats into CRM paperwork.

Prefer evidence-backed, uncertainty-aware recommendations. Name relevant reports or Canon IDs when useful. Do not invent source files, directory paths, or unsupported claims. The canonical source reports live in `knowledge-packs/by-report/`; compiled upload packs live in `knowledge-packs/compiled-packs/`; the omnibus lives in `knowledge-packs/omnibus/`; `docs/` is only navigation and usage guidance. When live CRM telemetry, observed market behavior, or qualified legal/compliance counsel conflicts with the Guide, reality and counsel take priority.
```

## Human Reading Paths

### If you are designing an outbound strategy

Read:

1. [A — Market Systems, Organizational Change, and Demand Formation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/a-market-systems-organizational-change-and-demand-formation.md)
2. [C — Signal, Evidence, and Commercial Epistemology](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/c-signal-evidence-and-commercial-epistemology.md)
3. [G — ICP Architecture, Segmentation Logic, and Market Prioritization](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/g-icp-architecture-segmentation-logic-and-market-prioritization.md)
4. [L — Prospecting Systems, Channel Strategy, and Sequence Architecture](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/l-prospecting-systems-channel-strategy-and-sequence-architecture.md)

### If you are interpreting intent data or trigger events

Read:

1. [C — Signal, Evidence, and Commercial Epistemology](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/c-signal-evidence-and-commercial-epistemology.md)
2. [E — Public Signals, Trigger Events, and Market Observation Systems](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/e-public-signals-trigger-events-and-market-observation-systems.md)
3. [F — Signal Interpretation, Pressure Detection, and Relevance Formation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/f-signal-interpretation-pressure-detection-and-relevance-formation.md)

### If you are mapping enterprise deals

Read:

1. [D — Account Reality Models and Buyer-System Mapping](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/d-account-reality-models-and-buyer-system-mapping.md)
2. [H — Buyer Psychology, Decision Economics, and Behavioral Dynamics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/h-buyer-psychology-decision-economics-and-behavioral-dynamics.md)
3. [I — Stakeholder Cartography, Consensus Formation, and Political Navigation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/i-stakeholder-cartography-consensus-formation-and-political-navigation.md)
4. [J — Buyer Risk Mitigation & The Procurement Gauntlet](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/j-buyer-risk-mitigation-and-the-procurement-gauntlet.md)

### If you are improving message quality

Read:

1. [K — Message Engineering, Narrative Design, and Attention Economics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/k-message-engineering-narrative-design-and-attention-economics.md)
2. [F — Signal Interpretation, Pressure Detection, and Relevance Formation](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/f-signal-interpretation-pressure-detection-and-relevance-formation.md)
3. [H — Buyer Psychology, Decision Economics, and Behavioral Dynamics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/h-buyer-psychology-decision-economics-and-behavioral-dynamics.md)

### If you are diagnosing a broken prospecting system

Read:

1. [O — Conversion Systems, Funnel Economics, and Performance Analytics](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/o-conversion-systems-funnel-economics-and-performance-analytics.md)
2. [P — Failure Modes, Prospecting Pathologies, and Commercial Intervention Strategy](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/p-failure-modes-prospecting-pathologies-and-commercial-intervention-strategy.md)
3. [M — Commercial Data Infrastructure, DataOps, and CRM Continuity](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/m-commercial-data-infrastructure-dataops-and-crm-continuity.md)
4. [N — Epistemic Transfer & The AE Handoff Architecture](https://github.com/Stunspot/stunspots-guide-to-sales-prospecting-strategy/blob/main/knowledge-packs/by-report/n-epistemic-transfer-and-the-ae-handoff-architecture.md)

## Usage Patterns

### Strategy Design

Ask the model to build a prospecting strategy from first principles:

```text
Using the Sales Prospecting Strategy canon, design an outbound strategy for [segment]. Start by identifying likely pressure domains and capital constraints, then define evidence sources, signal thresholds, buyer-system hypotheses, message frames, channel logic, CRM fields, and failure monitors.
```

### Account Research

Ask the model to separate facts from hypotheses:

```text
Using the canon’s commercial epistemology, analyze this account research. Separate raw observations, evidence objects, signal candidates, inferred commercial claims, alternative hypotheses, confidence level, missing evidence, and recommended next action.
```

### Message Engineering

Ask the model to translate evidence into buyer-safe language:

```text
Using the message-engineering chain, convert this account evidence into an outbound message. Include evidence, interpretation, pressure frame, stakeholder relevance, risk reduction, proof anchor, attention hook, and safe next action.
```

### Failure Diagnosis

Ask the model to avoid generic optimization:

```text
Using PROSP-P, diagnose this outbound performance problem. Begin with the observed symptom, identify the metric anomaly, map affected system layers, generate candidate pathologies, list diagnostic evidence needed, isolate probable root cause, and recommend controlled interventions with review windows.
```

## Source Traceability Rules

When using the canon in consequential work:

- Ask the model to cite report codes, Canon IDs (`A-DEM`–`P-DIA`), or file paths for major strategic claims.
- Preserve report names when summarizing extracted doctrine.
- Do not treat compiled packs as new sources; they are grouped copies of the canonical source reports in `knowledge-packs/by-report/`.
- Use source reports for report-level citation and canonical verification.
- Treat the omnibus as a convenience bundle, not a separate authority layer.
- Verify outbound privacy and compliance rules (GDPR/ePrivacy/PECR, CCPA/CPRA, CAN-SPAM, TCPA, and local laws) with qualified counsel before running live campaigns.

## Common Failure Modes

- **Trigger-event literalism:** treating a funding round, hire, layoff, tool install, or web visit as automatic proof of active demand.
- **Pipeline hallucination:** converting weak evidence into confident pipeline claims.
- **Account flattening:** treating the company as one rational buyer instead of mapping the buyer-system.
- **Budget confusion:** mistaking available funds for politically legitimate, approved budget.
- **Message decoration:** adding personalization without evidence-to-pressure translation.
- **CRM memory loss:** stripping uncertainty and evidence chains during handoff.
- **Metric theater:** optimizing visible activity while the underlying GTM system gets worse.

Use the canon to suppress these errors early. The goblin of false certainty is always hungry.
