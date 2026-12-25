# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 14 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `O, P`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 32 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 16 source reports.
  - Converted 615 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 5 compiled packs (`1.39 MB`), and the omnibus (`1.39 MB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive canon accuracy, compliance, mathematical, citation, packaging, and runtime-unification overhaul across all 16 reports, compiled bundles, and repository metadata.

### Repository & Metadata Hygiene

- Removed accidental/internal root files (`README - Copy.md` carrying an obsolete non-commercial license notice and `COPY_CONTEXT.md`).
- Fixed broken scheme-less `stunspot.com/#guides` link in `README.md` to `https://stunspot.com/#guides`.
- Corrected out-of-scope wording in `SECURITY.md` from copy-pasted `"macroeconomic..."` text to B2B sales prospecting, outbound compliance, CRM data privacy, and commercial intelligence scope.
- Reconciled `CC BY 4.0`, `version: "1.1"`, `date_released: "2026-12-22"`, and DOI `10.5281/zenodo.21039256` consistently across `README.md`, `LICENSE.md`, `CITATION.cff`, `manifest.json`, `MANIFEST.md`, `STATUS.md`, `CHANGELOG.md`, and `docs/*.md`.
- Updated `MANIFEST.md` to enumerate 100% of tracked repository files (including `.github/`, `.editorconfig`, `.gitattributes`, `.gitignore`, committed brand assets, and `knowledge-packs/README.md`) with zero unclassified source filenames.
- Normalized all tracked text files across the repository to pure LF (`\n`) line endings.

### Substantive Domain, Mathematical, Compliance & Schema Repairs (Reports A–P)

- **Report D:** Removed an accidentally concatenated 68 KB verbatim duplicate of Report G (`lines 1130–1820`), fixed broken Roman numeral sequence (`IX`/`X` → `VII`/`VIII`), replaced raw underscore frames with fenced blocks, and fixed typos (`Sired` → `Hired`, `ARCHEPLAY` → `ARCHETYPE`, `Executable` → `Executes`).
- **Mathematical & Formula Audits:** Fixed Report C's exponential decay retention table (`70.7%/35.4%`, `63.0%/25.0%`, `55.2%/16.8%`, `50.0%/12.5%`, `37.1%/5.1%`, `22.6%/1.2%`) and explicit segment multiplier formula; fixed Report E's `lambda = ln(2)/t_1/2` table rounding and JSON decay reconciliation (`0.970` / `2026-08-04` for 45-day half-life); fixed Report G's Fit Score (`S_F`) exclusionary product gate, restored the missing revenue term in `ECV`, and eliminated `(1 - sigma_amb)` double-counting in `C_A`; fixed Report L's `multi_thread_coverage_score` (`0.66` → `0.75` for 3/4 contacted roles) and SMTP code (`000_SMTP_SUCCESS` → `250_SMTP_OK`); fixed Report O's expected revenue `E(R)` vs. margin-adjusted gross profit `E(GP)` formulas, aligned `R_MH` (Meeting-to-Accepted-Handoff) across Section 5 and Section 15 worked examples, and corrected `pipeline_yield_ratio` (`4.25` → `0.24`), leakage ratio (`30.4%`), and explicit false-pipeline hourly cost accounting.
- **Compliance & Regulatory Accuracy (December 2026):** Upgraded Report E's penalty schedule (GDPR Art. 3(2) EU/EEA territorial scope + Art. 83(5) vs. Art. 28/83(4); CCPA/CPRA 2025–2026 `$26,625,000` / `$2,663` / `$7,988` and Jan 1, 2027 `$28,488,750` / `$2,849` / `$8,547` thresholds; COPPA `$53,088`; CA AB 45 effective Jan 1, 2026; SEC Form 8-K Item 1.05 four business days); upgraded Report L with Microsoft Outlook.com May 5, 2025 enforcement (`550 5.7.515`), GDPR vs. national ePrivacy B2B distinctions (UK PECR corporate subscriber, CNIL 36-month guideline, Germany UWG § 7 opt-in), CAN-SPAM 15 U.S.C. § 7701 et seq. (10 business days, `$53,088` under 16 CFR § 1.98), and TCPA 47 U.S.C. § 227 including the Eleventh Circuit's Jan 24, 2025 vacatur of the FCC 1:1 consent rule (*IMC v. FCC*) plus FTC TSR 3% abandonment limits; fixed Report K's Baton Rouge / UK Procurement Act 2023 jurisdictional conflation and stale Q1 2026 DORA future tense; fixed Report M's `"CCPA for New York"` error to `UK GDPR / PECR` (London), `NY SHIELD Act / CAN-SPAM` (New York), and `APPI` (Tokyo).
- **JSON/YAML & Markdown Hygiene:** Repaired all malformed JSON arrays and YAML trailing citation artifacts across Reports C, E, F, G, H, and K; fixed four-backtick fences and unfenced diagrams/formulas in Reports C, D, E, F, G, H, I, K, O, and P; eliminated all unbalanced-emphasis `*` formula collisions and bare multi-`$` currency warnings; aligned all cross-report forward-bridge titles across Reports A–P; purged glued Deep Research inline footnote numbers and `[cite: ...]` brackets throughout.

### Primary Anchor Bibliographies & 16-Artifact Runtime Unification

- Replaced scraped Deep Research URL dumps across all 16 reports—and added a full bibliography to Report N (previously zero references)—with curated, web-verified **Primary Anchor Bibliographies** (strictly one authoritative work or statutory/RFC standard per bullet line).
- Assigned and formally bound all **16 operational Canon Artifact IDs (`A-DEM` through `P-DIA`)** across Reports A–P.
- Added the **Canon Execution & Unification Layer** to Report P, integrating all 16 Canon Artifact IDs into both a **Unified Canon Artifact Registry** (16/16) and a **Commercial Lens-Trigger Routing Matrix** (16/16), governed by the Anti-Bureaucracy Rule and Decision-Delta Test.
- Deterministically regenerated all 5 compiled packs (`Vol. 1`–`Vol. 5`) and the complete omnibus with clean H1 titles (no `[KNOWLEDGE]` prefix), valid GFM `#anchors`, bold TOC/volume headers (zero H2-over-H1 inversions), and 100% verbatim byte-for-byte parity with `knowledge-packs/by-report/`.

## v1.0 — 2026-06-28

Initial public canon release.

- Added 16 source reports in `knowledge-packs/by-report/`.
- Added 5 compiled packs in `knowledge-packs/compiled-packs/`.
- Added 1 omnibus file in `knowledge-packs/omnibus/`.
- Added public navigation docs for the canon map, usage guidance, and knowledge-pack selection.
- Added repository metadata files: `MANIFEST.md`, `manifest.json`, `STATUS.md`, `CITATION.cff`, and `LICENSE.md`.
- Clarified the repository directory policy: `docs/` is navigation and guidance; the source-report corpus lives under `knowledge-packs/`.
