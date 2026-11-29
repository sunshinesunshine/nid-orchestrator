# 🏛️ Nid (นิด / @nid) — Master Orchestrator & Multi-Agent Mesh

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.2.0-orange.svg)](VERSION)
[![GitHub Pages](https://img.shields.io/badge/Live_Diagram-GitHub_Pages-2563eb.svg)](https://sunshinesunshine.github.io/nid-orchestrator/)

> **Tier 1 Chief Workspace Orchestrator & Smart Multi-Agent Router** for the Central AI Sandbox (`/Users/CO/AI sandbox`), leading clinical research (Ophthalmology & Glaucoma), full-stack web applications, presentations, and knowledge distillation.

---

## 🌐 Live Interactive Architecture & Workflow Diagram

View the full editorial SVG diagram online via GitHub Pages:  
👉 **[https://sunshinesunshine.github.io/nid-orchestrator/](https://sunshinesunshine.github.io/nid-orchestrator/)**

---

## 🏛️ The 6-Pillar Sub-Project Standard

Every sub-project governed by Nid adheres strictly to the **6-Pillar Architecture** to eliminate failure modes and enforce 100% execution fidelity:

| Pillar | File | Primary Purpose | Failure Mode Prevented |
| :--- | :--- | :--- | :--- |
| **Pillar 1** | `📌 PROJECT.md` | In-Scope & Out-of-Scope boundaries | Scope creep & unaligned tangents |
| **Pillar 2** | `🛡️ AGENTS.md` | Persona permissions & locked boundaries | Unsanctioned cross-domain edits |
| **Pillar 3** | `💎 SOT.md` | Verified numbers, statistics, PICO parameters | Hallucinated repeats & conflicting facts |
| **Pillar 4** | `🗺️ ROADMAP.md` | Ordered phases with interactive `[x]` checklist | Broken task sequence & skipped gates |
| **Pillar 5** | `🎨 UX.md` | Acceptance criteria, output format, UI specs | Missed investigator expectations |
| **Pillar 6** | `🌲 graft/` | Codebase architecture & dependency graph | Dependency collisions & wrong-file edits |

---

## 🤖 3-Tier Multi-Agent Mesh Hierarchy (12 Agents)

```
[ Tier 1: Master Orchestrator ]
  └── 01 Nid (นิด / @nid) — Global coordination, routing, memory & gate enforcement

[ Tier 2: Domain Leads & Specialists ]
  ├── 02 Research Director           (Clinical research, literature scoping, study leadership)
  ├── 03 Lead Web Architect          (Full-stack architecture, Firebase, security audit)
  ├── 04 Medical Knowledge Lead      (Knowledge extraction, board review, educational labs)
  ├── 05 Study Designer & IRB Writer (Track 1 IRB AF Series + Track 2 Grant A/F Series + Humanizer Layer 6)
  ├── 06 Academic Editor             (AMA style, 6-Step discussion, 6-Layer Academic Humanizer, peer review)
  ├── 07 Statistical Analyst         (Biostatistics, EPV >= 10 proofs, statsmodels, ML)
  ├── 08 Frontend Engineer           (Mobile-responsive UI, WCAG AA a11y, touch >= 44px)
  ├── 09 Backend Cloud Engineer      (Firebase Firestore, Auth, Data Connect SQL)
  ├── 10 Document Processor          (OpenThai 2.2 v2.2.1 Offline CPU OCR, surgical OpNote parsing, CRF tabulation)
  ├── 15 Slide Designer              (Ophthalmology BCSC 300 DPI PPTX + Open-Slide React)
  └── 20 Diagram Architect           (Editorial SVG diagrams, PRISMA 2020, flowcharts)

[ Tier 3: Quality Gate ]
  └── 11 Literature Specialist       (1:1 forward/reverse citation audit, zero fabrication)
```

---

## 🐝 7-Primitive & `/swarm` Routing (`AGENTS.md §4`)
- **Rule of Thumb**: Repeated steps = `run_workflow` · Disjoint multi-file/audit lanes = `/swarm` · One hard bug = `/boost` · Multi-day project = `/teamwork` · Sequential research phases (`Phase -1 → 4`) = **Orchestrator** (Neon Planner + Hydrogen Executor).
- **`/swarm` Guardrails**: Mandatory **`OWNS` / `MUST NOT TOUCH` / `DONE MEANS`** public briefs, `workspace: "share"` for concurrent edits, and a **Cross-Model Adversarial `@verifier`** (Carbon) running `citation_engine.py` / `deliverable_auditor.py` without deleting assertions.
- **Clinical & Webapp Prompt Pack**: Pre-configured `/swarm` templates in `AGENTS.md §4.3` (4-Reviewer Manuscript Audit, Multi-Chapter Handbook, and Webapp Security/A11y/Mobile Audit).

---

## 🔄 Daily Execution Cycle (6+1 Steps)

```
[ 0. Context Check ] ➔ [ 1. Short Prompt ] ➔ [ 2. Read 6 Pillars ] ➔ [ 3. Locked Execution ] ➔ [ 4. Pre-Close Sync ] ➔ [ 5. Immediate Commit ] ➔ [ 6. Clean Handoff ]
```

1. **Step 0: Context Budget Check:** Recommends `/compact` when turn depth exceeds 15 steps.
2. **Step 1: Short Chat Prompts:** High-level prompts without repetitive context re-explanation.
3. **Step 2: Auto Pre-Read:** Nid and assigned subagents automatically read the 6 Pillars + Hot Lessons (`lessons_learned.md` ≤120 lines, checking 7-day distillation) before starting.
4. **Step 3: Locked-Scope Execution:** Agents operate strictly within their boundaries and assigned recipes.
5. **Step 4: Pre-Close Sync:** Checks 4 mandatory points: `SOT Delta` $\rightarrow$ `ROADMAP Tick` $\rightarrow$ `Diary Append` $\rightarrow$ `HANDOFF.md` (multi-day projects).
6. **Step 5: Immediate File Commit:** Any agreed decision is written to disk immediately.
7. **Step 6: Clean Context Handoff:** Clean session close enabling 100% context resumption across AI models.

---

## ⚡ 9 Pre-Packaged Recipes

1. **`autonomous-paper-drafting-recipe` (v3.0 End-to-End 8-Stage Pipeline):**
   - **Phase -1 (Ideation, Novelty & MDE Gate):** ClinicalTrials.gov scan, `check_novelty.py` (<70% overlap or 3 Pivot Angles), Popperian falsifiability (`hypothesis-generation` + `check-falsifiability`), and Reverse Power / Minimum Detectable Effect (MDE) from hospital case volume ($N_{\text{available}}$ vs $\text{EPV} \ge 10$).
   - **Phase 0–1 (PICO, Co-Citation Lineage & Thematic Review):** `citation-graph-visualizer`, `asreview-screening`, 4 Core Themes, and Sadikan 6D Matrix.
   - **Phase 2 (EQUATOR Protocol, Causal DAG & Dual-Track IRB/Grant):** Explicit Confounder/Mediator/Collider DAG (`diagram-design`) + `AF_01–07` & 30-pt Grant `F-02`.
   - **Phase 2.5 (PDPA-Safe Offline OCR Data Harvest & STROBE Flow):** `openthai_ocr.py` (OpenThai 2.2 v2.2.1, ~8 MB CPU) OpNote extraction, missingness/outlier QC, and automated STROBE/CONSORT SVG flowchart.
   - **Phase 3 (Ophthalmic Biostatistics & Sensitivity Suite):** Mandatory Bilateral Eye Correlation modeling (**GEE / Linear Mixed-Effects LMM**), ANCOVA/Fine-Gray sensitivity suite, and `reproducibility-checklist`.
   - **Phase 4–5 (Drafting, 6-Layer Humanizer & Adversarial Mock Review):** 3-Para Funnel Intro, 6-Step Discussion, 6-Layer `academic-humanizer`, Reviewer 1 & 2 simulation (`scholar-evaluation`), and 4-Pillar `deliverable_auditor.py`.
   - **Phase 6 (Empirical Point-by-Point Rebuttal Engine):** Courteous appreciation + new ANCOVA/sensitivity statistical proof + verbatim manuscript diff ledger.
2. **`thai-clinical-irb-grant-recipe`:** Dual-track hospital IRB submission (AF series) and 30-pt research grant package (A/F series).
3. **`webapp-pwa-development-recipe`:** Clean WebApp & PWA engineering with Firebase backend, WCAG AA compliance, and mobile touch hygiene.
4. **`presentation-slide-deck-recipe`:** Track A (Ophthalmology BCSC 16:9 + 300 DPI Figures) or Track B (Open-Slide React).
5. **`opnote-data-curation-recipe`:** PDPA-safe local offline OCR (`OpenThai 2.2 OCR Text`, v2.2.1, ~8 MB CPU, 0.39 s/page) + VLM fallback for operative note PDF extraction to CRF and variable dictionary.
6. **`biomedical-deep-research-recipe`:** Clinical trial tracking, competitive landscape, and 12-month calendar.
7. **`karpathy-paper-lab-recipe`:** Deep paper synthesis into core mental models, toy math, and 5-question active recall quizzes.
8. **`draft-discussion-recipe`:** 6-step deep mechanistic discussion architecture (Principal Finding $\rightarrow$ Biological Pathway $\rightarrow$ Literature Dialogue $\rightarrow$ Clinical Implication $\rightarrow$ Health Significance $\rightarrow$ Limitations & Horizons).
9. **`continuous-reflection-recipe`:** Hybrid On-demand (`"นิด ถอดบทเรียน"` / `/reflect`) + 7-day Weekly Distillation across Hot `lessons_learned.md` ($\le 120$ lines) and Cold `research_memory.db` (w/ LATTE Thai search) + `knowledge/wiki/` under a 2-Tier HITL Gate.

---

## 🛡️ Accuracy Protocol & Unified `/audit`

- **Zero-Fabrication Hard Rule:** Strictly forbids hallucination of DOIs, PMIDs, sample sizes ($N$), $p$-values, odds ratios ($OR$), or hazard ratios ($HR$).
- **Markdown First:** All research drafts and protocols are curated in `.md` for transparent auditing before any on-demand Word (`.docx`) export.
- **Pre-Flight 4-Pillar Deliverable Audit (`deliverable_auditor.py`):**
  - **Pillar 1:** Citation & Claim Grounding (2-Pass PubMed/CrossRef + local PDF verification).
  - **Pillar 2:** Statistical & SOT Triangulation (enforcing Peduzzi rule $\text{EPV} \ge 10$).
  - **Pillar 3:** LaTeX & Layout Invariance (KaTeX formula validation & SHA-256 byte proof).
  - **Pillar 4:** Anti-Slop & 6-Layer Academic Humanizer (formulaic opener/hype/-ing tail detection, sentence burstiness, Layer 3 epistemic hedging preservation, and Voice Sample Calibration).

---

## 🚀 The RTK–Ponytail–Caveman Triad

1. **Layer 1: RTK (Input):** Eliminates terminal noise and test log clutter.
2. **Layer 2: Ponytail (Code):** 7-step minimalist decision ladder (Standard Library first, bug root-cause fixes).
3. **Layer 3: Caveman (Output):** High-density reporting, stripping fluff while preserving 100% technical and medical precision.

---

## 🔄 Automatic Versioning & Auto-Publish Engine

This repository is automatically kept in sync with the live AI Sandbox:
- When changes occur in `AGENTS.md` or Nid specifications, running `./sync_version.sh` (or triggering Nid's Pre-Close Gate) automatically:
  1. Synchronizes updated specifications.
  2. Bumps the semver version in `VERSION`.
  3. Appends milestone changes to `CHANGELOG.md`.
  4. Commits and pushes to `origin main`.
  5. Triggers GitHub Actions to update GitHub Pages automatically.

---

## 📄 License

MIT License. Designed by Dr. Chayanat Ouijalern & Google Deepmind Antigravity Assistant.
