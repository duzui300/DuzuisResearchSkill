---
name: prior-investigation
description: Compositional, modular investigation engine for research, engineering/DIY builds, and structured learning. Combines an invariant evidence-hygiene core with three closed orthogonal axes (Depth x Lenses x Deliverable) and five named presets across three scenario profiles (learn, build, research: quick-scan, landscape, project-launch) plus one-line composition/override. Use when the user invokes prior-investigation, /prior-investigation, asks for a quick prior-art sanity check, wants a structured learning map, compares engineering/training recipes and OSS stacks, or requests a broad landscape survey.
---
# Prior Investigation (`prior-investigation` / `/prior-investigation`)

A compositional investigation engine built on **one invariant evidence core**, **three closed orthogonal axes**, and **five named presets across three scenario profiles (`learn`, `build`, `research`)**. Stay lightweight when exploring or learning, and scale to multi-track parallel depth only when the task earns it.

- **Boundary vs. `prior-art-design-survey` (in `duzuis-research-workflow`)**: Use `prior-investigation` to learn a domain, evaluate engineering/training recipes, check whether an idea already exists, or map a field. Once a research direction is locked and you want the closest 2–5 primary papers/repos to **directly calibrate Beat 2 experimental design** (baselines, controls, rubrics, hook/pooling choices), switch to `duzuis-research-workflow`'s `prior-art-design-survey`.
- **Boundary vs. plain chat**: Skip this skill for single-concept Q&A (e.g., "explain LoRA math"); invoke `learn` only when you want a multi-source mental model, misconception check, and curated primary resources.

## 1. Invariant Core (Always Active, Non-Negotiable)

Regardless of preset or combination, never drop these four rules:

1. **Phase 0 Serial Framing**: Before searching or fanning out, lock the **Goal**, **Hard Constraints** (hardware/VRAM, budget, scope), and **Domain Terminology** so tracks do not search on vague colloquial words.
2. **Evidence Grading**: Tag every substantive claim as `[Verified]` (backed by an actual retrieved paper, repo, official doc, benchmark, or primary URL) or `[Inferred]` (synthesis, recommendation, or hypothesis). Never invent citations, metrics, or URLs; mark unverified specifics `needs primary verification` (`待核对原文`).
3. **Domain Reality Check**: Always include a skeptical counterweight matched to the scenario (research: confounders and negative results; build: VRAM/OOM/repro traps and hidden costs; learn: common misconceptions and outdated fads).
4. **Evidence-Card Subagent Contract & Coverage Receipt**:
   - Subagents are read-only and return structured Evidence Cards only (never essays).
   - Wakeup safety: never emit `ask_question` or write-confirmation cards while subagents are active; on `<Automated subagent execution update>`, check `conversations:list(only_return_subagents=true, statuses=["CONVERSATION_STATUS_ACTIVE"], page_size=100)` and wait for all active tracks to converge. Never reuse a completed subagent via `send_message`; dispatch fresh read-only subagents for gap-fill.
   - End every output with a **Coverage Receipt**: 2–3 compact lines in `chat-brief`, or a tabular `Research Coverage Receipt` (`调研覆盖凭证`) in `single-doc` / `suite` (benchmark date, preset/axes used, tracks status, primary sources verified, conflicts resolved, verification gaps, output paths).

## 2. Three Closed Orthogonal Axes

Every investigation is a combination of `(Depth, Lenses, Deliverable)`:

- **Depth**:
  - `inline`: 1–2 focused searches in the main session, zero subagents.
  - `focused`: 2–3 parallel read-only subagents, no gap-fill unless a critical blocker appears.
  - `full`: 5–6 parallel read-only subagents (`A1..An + B + C`) + optional 1-round conflict audit / gap-fill (1–2 fresh subagents).
- **Lenses** (pick the tracks needed):
  - `A` (**Concepts, Mechanisms & Literature**): Core mental models, key papers/works, theoretical framing.
  - `B` (**Reality Check / Red Team**, default ON): Deflationary null hypotheses, confounders, failure modes, repro traps, or common misconceptions.
  - `C` (**Engineering, OSS & Hardware Reality**): Repos, weights, tooling, VRAM/compute costs, hidden API dependencies.
  - `D` (**Options Matrix & Actionable Recipe**): Side-by-side comparison of viable stacks/approaches and a concrete minimal runnable path.
- **Deliverable**:
  - `chat-brief`: Concise, structured chat reply (no file sprawl).
  - `single-doc`: One clean Markdown guide/report with inline comparison or evidence tables.
  - `suite(...)`: Modular subset of files chosen from `{README, report, matrix, protocol}`:
    - `README` (`00_README.md`): Benchmark date, core question, reading-order index.
    - `report` (`01_<topic>_report.md`): Cohesive synthesis in readable prose (no em-dashes or horizontal rules) ending with `Research Coverage Receipt`.
    - `matrix` (`02_literature_evidence_matrix.md`): Track-by-track primary source and OSS tooling tables.
    - `protocol` (`03_experiment_protocol_and_probes.md`): Solo-hardware stack, leakage-proof controls, factorial disentanglement matrix, and progressive falsifiable Beat 1 probes.

*Validity rule*: Do not pair `inline` with `suite(...)` (shallow search cannot fill a multi-file suite).

## 3. Scenario Profiles, Named Presets & One-Line Composition

Select the matching preset by default (inferring from user intent when unstated), and allow one-line composition or overrides:

| Profile | Preset | Default `(Depth, Lenses, Deliverable)` | Best For & Required Sections |
| :--- | :--- | :--- | :--- |
| **Learn** | `learn` | `inline` or `focused`, `[A, B]`, `chat-brief` or `single-doc` | Structured domain onboarding (not research): core mental model & analogies, common misconceptions/fads to avoid, barbell curated 2–3 primary resources, minimal hands-on starter path. Zero academic matrices. |
| **Build** | `build` | `focused`, `[C, B, D]`, `single-doc` | Engineering / DIY builds (e.g., training a small model, picking a framework): viable stacks/recipes comparison table, hardware/VRAM/cost reality, repro traps & gotchas checklist, minimal runnable MVP recipe. |
| **Research** | `quick-scan` *(default)* | `inline`, `[A, B]`, `chat-brief` | New sparks & throwaway mini-projects: (1) already-done check, (2) closest 2–3 primary works, (3) biggest obvious confounder/trap, (4) fastest Beat 1 Fail-Fast probe. |
| **Research** | `landscape` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix)` | Broad field reading & mental-model mapping without forcing an experiment protocol. Includes `Attack the Premise` and concept spectrum map. |
| **Research** | `project-launch` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix, protocol)` | Full research project kick-off: 9-section report (`Attack the Premise`, concept map, Tracks `A1..A3`, Red-Team 3-way confounder disentanglement, blueprint summary, ranked open gaps, coverage receipt) + matrix + Beat 1 protocol. |

**One-Line Composition & Overrides**: Combine profiles or tweak any axis naturally:
- `learn + build`: `focused` + `[A, C, B, D]` + `single-doc` (mental model first, then hardware-grounded runnable MVP recipe).
- `build + research`: `focused` or `full` + `[A, C, B, D]` + `single-doc` or `suite(README, report, matrix)` (compare OSS implementations alongside frontier limitations).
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
   - Key Primary Sources / Repos (title/repo, author/org, date, URL, 1-line takeaway)
   - Core Mechanisms, Recipes, or Measured Metrics
   - Limitations, Traps, Failure Modes, or Practical Costs (VRAM/data/misconceptions)
   - Unresolved Gaps or High-Signal Leads
```

## Gotchas

- Never default to `project-launch` (5–6 subagents, 4 files) for casual ideas, DIY builds, or learning requests; pick the lightest preset that answers the real question.
- Never force academic boilerplate (3-way confounder matrices, 9-section paper structure) onto `learn` or `build` outputs.
- Keep `prior-investigation` sharp and human-readable; switch to `duzuis-research-workflow`'s `prior-art-design-survey` only when translating closest papers into Beat 2 experimental controls.
