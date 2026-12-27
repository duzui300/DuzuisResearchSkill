---
name: prior-investigation
description: Compositional, modular investigation engine for research, engineering/DIY builds, and structured learning. Combines an invariant evidence-hygiene core with three closed orthogonal axes (Depth x Lenses x Deliverable) and five named presets across three scenario profiles (learn, build, research: quick-scan, landscape, project-launch) plus one-line composition/override and full 4-file suite schemas. Use when the user invokes prior-investigation, /prior-investigation, asks for a quick prior-art sanity check, wants a structured learning map, compares engineering/training recipes and OSS stacks, or requests a broad landscape survey.
---
# Prior Investigation (`prior-investigation` / `/prior-investigation`)

A compositional investigation engine built on **one invariant evidence core**, **three closed orthogonal axes**, and **five named presets across three scenario profiles (`learn`, `build`, `research`)**. Stay lightweight when exploring or learning, and scale to multi-track parallel depth only when the task earns it.

- **Boundary vs. `prior-art-design-survey` (in `duzuis-research-workflow`)**: Use `prior-investigation` to learn a domain, evaluate engineering/training recipes, check whether an idea already exists, or map a field. Once a research direction is locked and you want the closest 2–5 primary papers/repos to **directly calibrate Beat 2 experimental design** (baselines, controls, rubrics, hook/pooling choices), switch to `duzuis-research-workflow`'s `prior-art-design-survey`.
- **Boundary vs. plain chat**: Skip this skill for single-concept Q&A (e.g., "explain LoRA math"); invoke `learn` only when you want a multi-source mental model, misconception check, and curated primary resources.

## 1. Invariant Core (Always Active, Non-Negotiable)

Regardless of preset or combination, never drop these four rules:

1. **Phase 0 Serial Framing**: Before searching or fanning out, lock the **Goal**, **Out-of-Scope Boundaries**, **Hard Constraints** (hardware/VRAM, budget, tooling), and **Domain Terminology** so tracks do not search on vague colloquial words. For `full` depth, partition the space into 2–4 mutually exclusive sub-tracks (`A1..An`, default 3) with distinct keyword sets.
2. **Evidence Grading**: Tag every substantive claim as `[Verified]` (backed by an actual retrieved paper, repo, official doc, benchmark, or primary URL) or `[Inferred]` (synthesis, recommendation, or hypothesis). Never invent citations, metrics, or URLs; mark unverified specifics `needs primary verification` (`待核对原文`).
3. **Domain Reality Check**: Always include a skeptical counterweight matched to the scenario (research: `Attack the Premise`, confounders, and negative results; build: VRAM/OOM/repro traps and hidden costs; learn: common misconceptions and outdated fads).
4. **Evidence-Card Subagent Contract, Clean Prose & Coverage Receipt**:
   - Subagents are read-only and return structured Evidence Cards only (never full essays). Never collapse `focused`/`full` into a single-thread search when `invoke_subagent` is available.
   - Wakeup safety: never emit `ask_question` or write-confirmation cards while subagents are active; on `<Automated subagent execution update>`, check `conversations:list(only_return_subagents=true, statuses=["CONVERSATION_STATUS_ACTIVE"], page_size=100)` and wait for all active tracks to converge. Never reuse a completed subagent via `send_message`; dispatch fresh read-only subagents for gap-fill.
   - Write in direct, readable prose preserving `[Title](URL)` links and CJK punctuation; never use em-dashes or horizontal rules.
   - End every output with a **Coverage Receipt**: 2–3 compact lines in `chat-brief`, or a tabular `Research Coverage Receipt` (`调研覆盖凭证`) in `single-doc` / `suite`.

## 2. Three Closed Orthogonal Axes

Every investigation is a combination of `(Depth, Lenses, Deliverable)`:

- **Depth**:
  - `inline`: 1–2 focused searches in the main session, zero subagents.
  - `focused`: 2–3 parallel read-only subagents, no gap-fill unless a critical blocker appears.
  - `full`: 5–6 parallel read-only subagents (`A1..An + B + C`) + Phase 2 conflict audit and optional 1-round gap-fill (1–2 fresh subagents).
- **Lenses**:
  - `A` (**Concepts, Mechanisms & Literature**): Core mental models, key papers/works, theoretical framing.
  - `B` (**Reality Check / Red Team**, default ON): Deflationary null hypotheses, confounders, failure modes, repro traps, or common misconceptions.
  - `C` (**Engineering, OSS & Hardware Reality**): Repos, weights, tooling, VRAM/compute costs, hidden API dependencies.
  - `D` (**Options Matrix & Actionable Recipe**): Side-by-side comparison of viable stacks/approaches and a concrete minimal runnable path.
- **Deliverable**:
  - `chat-brief`: Concise, structured chat reply (no file sprawl).
  - `single-doc`: One clean Markdown guide/report with inline comparison or evidence tables.
  - `suite(...)`: Modular subset of files chosen from `{README, report, matrix, protocol}` following the exact schemas in Section 5 (save to the requested local directory or workspace output and return a concise chat TL;DR plus the `Research Coverage Receipt`; collapse into `01_<topic>_report.md` only if the user explicitly asks for a single file or inline chat only).

*Validity rule*: Do not pair `inline` with `suite(...)` (shallow search cannot fill a multi-file suite).

## 3. Scenario Profiles, Named Presets & One-Line Composition

Select the matching preset by default (inferring from user intent when unstated), and allow one-line composition or overrides:

| Profile | Preset | Default `(Depth, Lenses, Deliverable)` | Best For & Required Sections |
| :--- | :--- | :--- | :--- |
| **Learn** | `learn` | `inline` or `focused`, `[A, B]`, `chat-brief` or `single-doc` | Structured domain onboarding (not research): core mental model & analogies, common misconceptions/fads to avoid, barbell curated 2–3 primary resources, minimal hands-on starter path. Zero academic matrices. |
| **Build** | `build` | `focused`, `[C, B, D]`, `single-doc` | Engineering / DIY builds (e.g., training a small model, picking a framework): viable stacks/recipes comparison table, hardware/VRAM/cost reality, repro traps & gotchas checklist, minimal runnable MVP recipe. |
| **Research** | `quick-scan` *(default)* | `inline`, `[A, B]`, `chat-brief` | New sparks & throwaway mini-projects: (1) already-done check, (2) closest 2–3 primary works, (3) biggest obvious confounder/trap, (4) fastest Beat 1 Fail-Fast probe. |
| **Research** | `landscape` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix)` | Broad field reading & mental-model mapping without forcing an experiment protocol. Uses exact `README`, `report` (Section 7 covers OSS/tooling landscape), and `matrix` schemas below. |
| **Research** | `project-launch` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix, protocol)` | Full research project kick-off using all 4 exact schemas in Section 5 (`00_README.md`, 9-section `01_<topic>_report.md`, `02_literature_evidence_matrix.md`, `03_experiment_protocol_and_probes.md`). |

**One-Line Composition & Overrides**: Combine profiles or tweak any axis naturally:
- `learn + build`: `focused` + `[A, C, B, D]` + `single-doc` (mental model first, then hardware-grounded runnable MVP recipe).
- `build + research`: `focused` or `full` + `[A, C, B, D]` + `single-doc` or `suite(README, report, matrix)`.
- `quick-scan + C`: Add OSS/hardware check to a quick scan.
- `landscape + protocol`: Add `03_experiment_protocol_and_probes.md` to a landscape survey.
- `focused [B]`: Pure Red-Team premise & confounder audit on an existing idea.

## 4. Subagent Evidence Card Contract (`focused` / `full`)

Paste verbatim into every read-only `invoke_subagent` prompt (with today's date, assigned lens/track, and hard constraints):

```text
[Investigation Evidence Card Contract]
1. Read-only: do not push commits, save skills, or mutate external state.
2. Stay strictly inside your assigned lens/track and scope boundary.
3. Evidence discipline: attach exact primary source titles, authors/repos, dates, and retrieved URLs to every `[Verified]` claim; mark synthesis as `[Inferred]`. Never invent citations or numbers.
4. Structured output only (no long essay): open with `TRACK: <id> | STATUS: COMPLETE | PARTIAL | BLOCKED`, followed by:
   - Key Primary Sources / Repos (title/repo, author/org, date, URL, models/methods, 1-line takeaway)
   - Core Mechanisms, Recipes, or Measured Metrics
   - Limitations, Traps, Failure Modes, or Practical Costs (VRAM/data/misconceptions)
   - Unresolved Gaps or High-Signal Leads
```

## 5. Exact 4-File Suite Schemas (`suite(...)`)

Whenever `suite(...)` includes any of these artifacts, follow its exact structure and table columns verbatim:

### File 1: `00_README.md` (Directory Index)
- Benchmark date, trigger observation, core research question, preset/axes used, and a compact file-index table: `| Filename | Role | Recommended Reading Order |`.

### File 2: `01_<topic>_report.md` (Main 9-Section Research Report)
Open with 3 metadata bullets (`Benchmark Date`, `Core Question`, `Evidence Convention`: `[Verified]` vs `[Inferred]`), then write these 9 sections in cohesive, readable prose:
1. **Executive Summary and Problem Reframing (`执行摘要与问题重构`)**: Apply `Attack the Premise` to reframe naive/colloquial assumptions, synthesize the orthogonal pillars across `A1..An`, and close with a precise operational definition (`[Inferred]`).
2. **Concept Spectrum and Research Aspects Map (`核心概念光谱与研究切入点地图`)**: One compact Markdown table mapping 4–5 non-overlapping research aspects: `| Aspect | Core Mechanism Question | Target Representation | Methods | Key Anchor Works |`.
3. **Track A1 Deep Dive (`Track A1`)**: Structured subsections (`3.1`, `3.2`, ...) covering core mechanisms, quantitative metrics, and primary links.
4. **Track A2 Deep Dive (`Track A2`)**: Structured subsections (`4.1`, `4.2`, ...) covering secondary/behavioral/post-training drivers and interactions.
5. **Track A3 Deep Dive (`Track A3`)**: Structured narrative covering formal frameworks, benchmarks, dynamics, or adjacent-domain mechanisms (if `An` has 2 or 4 tracks, merge or expand Sections 3..5 cleanly while keeping the 9-section structure).
6. **Red-Team Premise Audit and Confounders (`红队前提审查与三大混淆因子`, `Track B`)**:
   - Conceptual warnings (`6.1`).
   - Methodological traps for probes, SAEs, steering, or benchmarks (`6.2`).
   - **3-Way Confounder Disentanglement (`6.3`)**: State 3 competing hypotheses (`Hypothesis A vs B vs C`) that produce identical surface outputs, plus concrete factorial or causal intervention tests to separate them.
7. **Experimental Blueprint / OSS Stack Summary (`可解释性/实证实验蓝图摘要`, `Track C`)**: Summarize the solo-reproducible open-source stack, control conditions, probes, and 3–4 progressive falsifiable experiments (pointing to `03_experiment_protocol_and_probes.md` when `protocol` is included; when `protocol` is omitted as in `landscape`, focus on the OSS/tooling ecosystem and hardware reality).
8. **Open Research Gaps and High-Value Directions (`开放研究缺口与高价值选题建议`)**: 3–4 blue-ocean directions ranked by ROI and novelty (`[Inferred]`).
9. **Research Coverage Receipt (`调研覆盖凭证`) & Key Reference Index**:
   - Structured Markdown table covering: `Benchmark Date`, `Preset & Parallel Tracks` (every `A1..An`, `B`, `C`, and Phase 2 gap-fill status), `Primary Works Verified`, `Cross-Track Conflicts Resolved`, `Verification Gaps` (`needs primary verification` / `待核对原文`), and `Output Artifacts`.
   - Followed by `### Key Reference Index` linking to `02_literature_evidence_matrix.md`.

### File 3: `02_literature_evidence_matrix.md` (Full Literature Evidence Matrix)
Track-by-track structured Markdown tables covering every verified primary source:
- **Tracks `A1..An`**: `| # | Title | Authors & Affiliation | Date | Models & Methods | Core Findings | Status |`
- **Track `B` (Red Team)**: `| # | Title | Authors & Affiliation | Date | Critique Target | Core Evidence & Warning | Status |`
- **Track `C` (Open-Source Tooling & Suites)**: `| Tool / Suite | Source Link | Key Specs & Use Case | Status |`

### File 4: `03_experiment_protocol_and_probes.md` (Starter Experimental Protocol & Probes)
Readable, actionable starter handbook for Beat 1 intuition probes (leaving prior-art-guided Beat 2 experimental design to `prior-art-design-survey`):
1. **Solo-Hardware Stack and Engineering Pitfalls**: Concrete models, VRAM budget, libraries, and known traps (OOM, anisotropy, hidden API judges).
2. **Controlled Conditions and Leakage-Proof Prompt Design**: Control/treatment table (`C1`, `C2`, `C3a`, `C3b`) with matched token distance or matched suffixes to prevent lexical leakage.
3. **Quantitative Probes and Factorial Disentanglement Matrix**: Objective behavioral/internal metrics and a decision table mapping empirical outcomes to Hypothesis A/B/C.
4. **Progressive Falsifiable Experiments (Starting with a Minimal MVP)**: 3–4 ordered experiments with single-variable manipulations, random/null baselines, and explicit Pass/Fail/Pivot gates.

## Gotchas

- Never default to `project-launch` (5–6 subagents, 4 files) for casual ideas, DIY builds, or learning requests; pick the lightest preset that answers the real question.
- Never force academic boilerplate (3-way confounder matrices, 9-section paper structure) onto `learn` or `build` outputs.
- Keep `prior-investigation` sharp and human-readable; switch to `duzuis-research-workflow`'s `prior-art-design-survey` only when translating closest papers into Beat 2 experimental controls.
