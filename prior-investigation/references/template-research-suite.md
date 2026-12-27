# Template: Research Suite (`landscape` & `project-launch`)

Exact schemas for `suite(...)` deliverables (`README`, `report`, `matrix`, `protocol`). Save all selected files to the requested local directory or workspace output and return a concise chat TL;DR plus the `Research Coverage Receipt`. Collapse into `01_<topic>_report.md` only when the user explicitly asks for a single file or inline chat only. Avoid em-dashes and horizontal rules.

- **`landscape` preset**: Emit Files 1, 2, and 3 (`README`, `report`, `matrix`). In `01_<topic>_report.md` Section 7, focus on the OSS/tooling ecosystem and hardware reality without referencing `03_experiment_protocol_and_probes.md`.
- **`project-launch` preset** (or `landscape + protocol`): Emit all 4 files (`README`, `report`, `matrix`, `protocol`).

## File 1: `00_README.md` (Directory Index)

- Benchmark date, trigger observation, core research question, preset and axes used.
- Compact file-index table:
  `| Filename | Role | Recommended Reading Order |`

## File 2: `01_<topic>_report.md` (Main 9-Section Research Report)

Open with 3 metadata bullets (`Benchmark Date`, `Core Question`, `Evidence Convention`: `[Verified]` vs `[Inferred]`), then write these 9 sections in cohesive, readable prose:

1. **Executive Summary and Problem Reframing (`执行摘要与问题重构`)**: Apply `Attack the Premise` to reframe naive/colloquial assumptions, synthesize the orthogonal mechanistic pillars across `A1..An`, and close with a precise operational definition (`[Inferred]`).
2. **Concept Spectrum and Research Aspects Map (`核心概念光谱与研究切入点地图`)**: One compact Markdown table mapping 4–5 non-overlapping research aspects:
   `| Aspect | Core Mechanism Question | Target Representation | Methods | Key Anchor Works |`
3. **Track A1 Deep Dive (`Track A1`)**: Structured subsections (`3.1`, `3.2`, ...) covering core mechanisms, quantitative metrics, and primary links.
4. **Track A2 Deep Dive (`Track A2`)**: Structured subsections (`4.1`, `4.2`, ...) covering behavioral, post-training, or secondary drivers and interactions.
5. **Track A3 Deep Dive (`Track A3`)**: Structured narrative covering formal frameworks, benchmarks, dynamics, or adjacent-domain mechanisms (if `An` has 2 or 4 tracks, merge or expand Sections 3..5 cleanly while keeping the 9-section structure).
6. **Red-Team Premise Audit and Confounders (`红队前提审查与三大混淆因子`, `Track B`)**:
   - Conceptual warnings (`6.1`).
   - Methodological traps for probes, SAEs, steering, or benchmarks (`6.2`).
   - **3-Way Confounder Disentanglement (`6.3`)**: State 3 competing hypotheses (`Hypothesis A vs B vs C`) that produce identical surface outputs, plus concrete factorial or causal intervention tests to separate them.
7. **Experimental Blueprint / OSS Stack Summary (`可解释性/实证实验蓝图摘要`, `Track C`)**: Summarize the solo-reproducible open-source stack, control conditions, probes, and 3–4 progressive falsifiable experiments, pointing to `03_experiment_protocol_and_probes.md` when `protocol` is included (or focusing on the OSS/tooling ecosystem and hardware reality when `protocol` is omitted).
8. **Open Research Gaps and High-Value Directions (`开放研究缺口与高价值选题建议`)**: 3–4 blue-ocean directions ranked by ROI and novelty (`[Inferred]`).
9. **Research Coverage Receipt (`调研覆盖凭证`) & Key Reference Index**:
   - Structured Markdown table covering: `Benchmark Date`, `Preset & Parallel Tracks` (every `A1..An`, `B`, `C`, and Phase 2 gap-fill status), `Primary Works Verified`, `Cross-Track Conflicts Resolved`, `Verification Gaps` (`needs primary verification` / `待核对原文`), and `Output Artifacts`.
   - Followed by `### Key Reference Index` linking to `02_literature_evidence_matrix.md`.

## File 3: `02_literature_evidence_matrix.md` (Full Literature Evidence Matrix)

Track-by-track structured Markdown tables covering every verified primary source:

- **Tracks `A1..An`**:
  `| # | Title | Authors & Affiliation | Date | Models & Methods | Core Findings | Status |`
- **Track `B` (Red Team)**:
  `| # | Title | Authors & Affiliation | Date | Critique Target | Core Evidence & Warning | Status |`
- **Track `C` (Open-Source Tooling & Suites)**:
  `| Tool / Suite | Source Link | Key Specs & Use Case | Status |`

## File 4: `03_experiment_protocol_and_probes.md` (Starter Experimental Protocol & Probes)

Readable, actionable starter handbook for Beat 1 intuition probes (leaving prior-art-guided Beat 2 experimental design to `duzuis-research-workflow`'s `prior-art-design-survey`):

1. **Solo-Hardware Stack and Engineering Pitfalls**: Concrete models, VRAM budget, libraries, and known traps (OOM, anisotropy, hidden API judges).
2. **Controlled Conditions and Leakage-Proof Prompt Design**: Control/treatment table (`C1`, `C2`, `C3a`, `C3b`) with matched token distance or matched suffixes to prevent lexical leakage.
3. **Quantitative Probes and Factorial Disentanglement Matrix**: Objective behavioral/internal metrics and a decision table mapping empirical outcomes to Hypothesis A/B/C.
4. **Progressive Falsifiable Experiments (Starting with a Minimal MVP)**: 3–4 ordered experiments with single-variable manipulations, random/null baselines, and explicit Pass/Fail/Pivot gates.
