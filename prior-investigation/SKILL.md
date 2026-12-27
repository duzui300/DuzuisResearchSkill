---
name: prior-investigation
description: Compositional, modular investigation engine for research, engineering/DIY builds, and structured learning. Defines scenario profiles (learn, build, research: quick-scan, landscape, project-launch) and three closed orthogonal axes (Depth x Lenses x Reports) in SKILL.md, composing standalone report-type templates stored under references/. Use when the user invokes prior-investigation, /prior-investigation, asks for a quick prior-art sanity check, wants a structured learning map, compares engineering/training recipes and OSS stacks, or requests a broad landscape survey.
---
# Prior Investigation (`prior-investigation` / `/prior-investigation`)

A compositional investigation engine built on **one invariant evidence core**, **three closed orthogonal axes (`Depth x Lenses x Reports`)**, and **scenario profiles** defined here that compose standalone **report-type templates** from `references/`. Stay lightweight when exploring or learning, and load only the exact report template(s) needed for the chosen profile or combination.

- **Boundary vs. `prior-art-design-survey` (in `duzuis-research-workflow`)**: Use `prior-investigation` to learn a domain, evaluate engineering/training recipes, check whether an idea already exists, or map a field. Once a research direction is locked and you want the closest 2–5 primary papers/repos to **directly calibrate Beat 2 experimental design** (baselines, controls, rubrics, hook/pooling choices), switch to `duzuis-research-workflow`'s `prior-art-design-survey`.
- **Boundary vs. plain chat**: Skip this skill for single-concept Q&A (e.g., "explain LoRA math"); invoke `learn` only when you want a multi-source mental model, misconception check, and curated primary resources.

## 1. Invariant Core (Always Active, Non-Negotiable)

Regardless of profile or combination, never drop these four rules:

1. **Phase 0 Serial Framing**: Before searching or fanning out, lock the **Goal**, **Out-of-Scope Boundaries**, **Hard Constraints** (hardware/VRAM, budget, tooling), and **Domain Terminology** so tracks do not search on vague colloquial words. For `full` depth, partition the space into 2–4 mutually exclusive sub-tracks (`A1..An`, default 3) with distinct keyword sets.
2. **Evidence Grading**: Tag every substantive claim as `[Verified]` (backed by an actual retrieved paper, repo, official doc, benchmark, or primary URL) or `[Inferred]` (synthesis, recommendation, or hypothesis). Never invent citations, metrics, or URLs; mark unverified specifics `needs primary verification` (`待核对原文`).
3. **Domain Reality Check**: Always include a skeptical counterweight matched to the scenario (research: `Attack the Premise`, confounders, and negative results; build: VRAM/OOM/repro traps and hidden costs; learn: common misconceptions and outdated fads).
4. **Evidence-Card Subagent Contract, Clean Prose & Coverage Receipt**:
   - Subagents are read-only and return structured Evidence Cards only (never full essays). Never collapse `focused`/`full` into a single-thread search when `invoke_subagent` is available.
   - Wakeup safety: never emit `ask_question` or write-confirmation cards while subagents are active; on `<Automated subagent execution update>`, check `conversations:list(only_return_subagents=true, statuses=["CONVERSATION_STATUS_ACTIVE"], page_size=100)` and wait for all active tracks to converge. Never reuse a completed subagent via `send_message`; dispatch fresh read-only subagents for gap-fill.
   - Write in direct, readable prose preserving `[Title](URL)` links and CJK punctuation; never use em-dashes or horizontal rules.
   - End every output with a **Coverage Receipt**: 2–3 compact lines in inline chat briefs, or a tabular `Research Coverage Receipt` (`调研覆盖凭证`) in saved reports.

## 2. Three Closed Orthogonal Axes

Every investigation is a combination of `(Depth, Lenses, Reports)`:

- **Depth**:
  - `inline`: 1–2 focused searches in the main session, zero subagents.
  - `focused`: 2–3 parallel read-only subagents, no gap-fill unless a critical blocker appears.
  - `full`: 5–6 parallel read-only subagents (`A1..An + B + C`) + Phase 2 conflict audit and optional 1-round gap-fill (1–2 fresh subagents).
- **Lenses**:
  - `A` (**Concepts, Mechanisms & Literature**): Core mental models, key papers/works, theoretical framing.
  - `B` (**Reality Check / Red Team**, default ON): Deflationary null hypotheses, confounders, failure modes, repro traps, or common misconceptions.
  - `C` (**Engineering, OSS & Hardware Reality**): Repos, weights, tooling, VRAM/compute costs, hidden API dependencies.
  - `D` (**Options Matrix & Actionable Recipe**): Side-by-side comparison of viable stacks/approaches and a concrete minimal runnable path.
- **Reports (Standalone Report-Type Templates under `references/`)**:
  Load only the selected report template(s) via `get_skill_resources` (or from `prior-investigation/references/` in `duzui300/DuzuisResearchSkill`):
  - `chat-brief` *(inline, no file)*: Concise 4-item structured chat answer.
  - `references/report-learning-map.md`: Structured concept mental model, misconception audit, barbell 2–3 primary resources, and hands-on starter check.
  - `references/report-engineering-playbook.md`: Recommended stack, options comparison matrix, hardware/VRAM & repro traps checklist, and minimal runnable MVP recipe.
  - `references/report-index.md` (`00_README.md`): Directory index and reading-order table for multi-file suites.
  - `references/report-deep-dive.md` (`01_<topic>_report.md`): Full 9-section synthesis report (`Attack the Premise`, concept spectrum map, Tracks `A1..A3`, Red-Team 3-way confounder disentanglement, blueprint/OSS summary, ranked open gaps, `Research Coverage Receipt`).
  - `references/report-evidence-matrix.md` (`02_literature_evidence_matrix.md`): Track-by-track primary source and OSS tooling tables (`A1..An`, `B`, `C`).
  - `references/report-experiment-protocol.md` (`03_experiment_protocol_and_probes.md`): Solo-hardware stack, leakage-proof `C1/C2/C3a/C3b` controls, factorial disentanglement matrix, and progressive falsifiable Beat 1 MVP experiments.

*Validity rule*: Do not pair `inline` with a multi-file suite (shallow search cannot fill multi-file reports).

## 3. Scenario Profiles & Compositional Presets

Choose the profile that best fits the user's intent, then load and produce its composed report templates (or honor any one-line override):

- **Profile: `learn` (Structured Domain Onboarding, Not Research)**
  - **Use when**: Building a clean mental model of an unfamiliar topic, separating real concepts from outdated fads, and picking 2–3 high-signal resources.
  - **Default**: `inline` or `focused` | Lenses `[A, B]` | Reports: `[report-learning-map.md]` (in chat or single Markdown file).
- **Profile: `build` (Engineering / DIY Model Training / Stack Selection)**
  - **Use when**: Training a small model, evaluating OSS libraries/frameworks, or building a tool under concrete hardware/VRAM limits.
  - **Default**: `focused` | Lenses `[C, B, D]` | Reports: `[report-engineering-playbook.md]` (add `report-evidence-matrix.md` if comparing many repos/benchmarks).
- **Profile: `research` (Empirical & Academic Investigation)**
  - **`quick-scan` *(default for new sparks & throwaway mini-projects)***: `inline` | Lenses `[A, B]` | Reports: `chat-brief` (4 items: already-done check, closest 2–3 primary works, biggest confounder/trap, fastest Beat 1 Fail-Fast probe).
  - **`landscape` *(broad field reading without forcing experiment design)***: `full` | Lenses `[A1..A3, B, C]` | Reports: `[report-index.md, report-deep-dive.md, report-evidence-matrix.md]` (in `report-deep-dive.md` Section 7, cover the OSS/tooling ecosystem without pointing to `03_experiment_protocol_and_probes.md`).
  - **`project-launch` *(full research project kick-off)***: `full` | Lenses `[A1..A3, B, C]` | Reports: `[report-index.md, report-deep-dive.md, report-evidence-matrix.md, report-experiment-protocol.md]`.

**One-Line Composition & Overrides**: Mix profiles or swap report templates freely:
- `learn + build`: `focused` | `[A, C, B, D]` | `[report-learning-map.md, report-engineering-playbook.md]` (merged into one guide or saved as 2 files).
- `build + protocol`: `focused` | `[C, B, D]` | `[report-engineering-playbook.md, report-experiment-protocol.md]`.
- `landscape + playbook`: `full` | `[A1..A3, B, C, D]` | `[report-index.md, report-deep-dive.md, report-evidence-matrix.md, report-engineering-playbook.md]`.
- `quick-scan + C`: Add OSS/hardware check to an inline quick scan.
- `focused [B]`: Pure Red-Team premise & confounder audit in chat.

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

## Gotchas

- Never default to `project-launch` (5–6 subagents, 4 files) for casual ideas, DIY builds, or learning requests; pick the lightest profile that answers the real question.
- Never force academic report templates (`report-deep-dive.md`, `report-experiment-protocol.md`) onto `learn` or `build` profiles unless explicitly composed.
- Keep `prior-investigation` sharp and human-readable; switch to `duzuis-research-workflow`'s `prior-art-design-survey` when translating closest papers into Beat 2 experimental controls.
