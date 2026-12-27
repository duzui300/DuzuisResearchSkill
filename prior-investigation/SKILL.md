---
name: prior-investigation
description: Compositional, modular investigation engine for research, engineering/DIY builds, and structured learning. Combines an invariant evidence-hygiene core with three closed orthogonal axes (Depth x Lenses x Deliverable), five named presets across three scenario profiles (learn, build, research: quick-scan, landscape, project-launch), one-line composition/override, and modular report templates under references/. Use when the user invokes prior-investigation, /prior-investigation, asks for a quick prior-art sanity check, wants a structured learning map, compares engineering/training recipes and OSS stacks, or requests a broad landscape survey.
---
# Prior Investigation (`prior-investigation` / `/prior-investigation`)

A compositional investigation engine built on **one invariant evidence core**, **three closed orthogonal axes**, **five named presets across three scenario profiles (`learn`, `build`, `research`)**, and **pluggable report templates** under `references/`. Stay lightweight when exploring or learning, and load only the exact deliverable template(s) matching the chosen profile(s).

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
  - `single-doc`: One clean Markdown guide/report following the loaded profile template(s).
  - `suite(...)`: Modular subset of files chosen from `{README, report, matrix, protocol}` following `references/template-research-suite.md` (collapse into `01_<topic>_report.md` only if the user explicitly asks for a single file or inline chat only).

*Validity rule*: Do not pair `inline` with `suite(...)` (shallow search cannot fill a multi-file suite).

## 3. Scenario Profiles, Named Presets & Template Routing

Select the matching preset by default (inferring from user intent when unstated), and load the corresponding template file(s) from `references/` via `get_skill_resources` (or from `prior-investigation/references/` in `duzui300/DuzuisResearchSkill` if needed):

| Profile | Preset | Default `(Depth, Lenses, Deliverable)` | Template to Load |
| :--- | :--- | :--- | :--- |
| **Learn** | `learn` | `inline` or `focused`, `[A, B]`, `chat-brief` or `single-doc` | `references/template-learn.md` |
| **Build** | `build` | `focused`, `[C, B, D]`, `single-doc` | `references/template-build.md` |
| **Research** | `quick-scan` *(default)* | `inline`, `[A, B]`, `chat-brief` | Inline (4 items: already-done check, closest 2–3 works, biggest trap, fastest Beat 1 probe) |
| **Research** | `landscape` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix)` | `references/template-research-suite.md` (Files 1–3) |
| **Research** | `project-launch` | `full`, `[A1..A3, B, C]`, `suite(README, report, matrix, protocol)` | `references/template-research-suite.md` (Files 1–4) |

**One-Line Composition & Overrides**: Combine profiles or tweak any axis naturally, loading and merging only the relevant templates:
- `learn + build`: `focused` + `[A, C, B, D]` + `single-doc` (load `template-learn.md` + `template-build.md`: mental model first, then stack matrix, hardware reality, traps, and MVP recipe).
- `build + research`: `focused` or `full` + `[A, C, B, D]` + `single-doc` or `suite(README, report, matrix)` (load `template-build.md` + `template-research-suite.md`).
- `quick-scan + C`: Add OSS/hardware check to a quick scan.
- `landscape + protocol`: Load `template-research-suite.md` (Files 1–4).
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

## Gotchas

- Never default to `project-launch` (5–6 subagents, 4 files) for casual ideas, DIY builds, or learning requests; pick the lightest preset that answers the real question.
- Never force academic boilerplate (`template-research-suite.md`) onto `learn` or `build` outputs.
- Load only the template file(s) needed for the active profile(s) to keep context lean.
