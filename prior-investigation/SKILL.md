---
name: prior-investigation
description: Two-tier barbell literature and landscape survey for AI/ML and technical research ideas: Quick-Scan mode (lightweight anti-reinventing-the-wheel check for new sparks and mini-projects) and Full 4-File Multi-Track Suite mode (5-6 parallel subagents, Red-Team premise audit, and evidence matrix for full projects). Use when the user invokes prior-investigation, /prior-investigation, asks for a quick prior-art sanity check, or requests a broad landscape survey before diving into experimental design.
---
# Prior Investigation (`prior-investigation` / `/prior-investigation`)

Structured two-tier prior investigation workflow built on the **Barbell Literature Strategy**: stay fast and lightweight on new sparks so momentum stays high, and deploy full multi-track parallel depth only when committing to a larger direction.

- **Boundary vs. `prior-art-design-survey` (in `duzuis-research-workflow`)**: Use `prior-investigation` to check whether an idea already exists, map the concept landscape, and spot major confounders. Once you lock onto a concrete direction and want the closest 2–5 primary papers/repos to **directly guide and calibrate your experimental design** (baselines, controls, rubrics, hook/pooling choices), switch to `duzuis-research-workflow`'s `prior-art-design-survey`.

## Choose the Right Tier (Barbell Strategy)

### Tier 1: Quick-Scan Mode (Default for New Sparks & Throwaway Mini-Projects)

Use by default when the user has a fresh idea, anomaly, or lightweight mini-project and hasn't explicitly asked for a full 4-file report. Goal: **prevent accidentally reinventing the wheel quickly without killing experimental momentum**.

Run 1–2 focused searches (no 5-subagent fan-out, no 4-file suite) and return a concise, citation-backed chat brief covering exactly 4 items:
1. **Already Done Check**: Has this exact claim, phenomenon, or method already been published? (Tag `[Verified]` / `[Inferred]`).
2. **Closest 2–3 Primary Works**: Title, authors, date, URL, and 1-line finding/limitation for each—these are the only papers worth deep-diving if the idea survives Beat 1.
3. **Biggest Obvious Confounder / Trap**: The simplest boring alternative explanation or engineering pitfall to check first.
4. **Fastest Next Move**: One concrete minimal Beat 1 MVP / Fail-Fast probe before investing in a full literature survey.

### Tier 2: Full 4-File Research Suite Mode (For Full Projects or Explicit Deep Survey)

Trigger when the user explicitly requests a full/deep survey, a 4-file report, or is scoping a major research project.

## Non-Negotiable Rules (Tier 2)

- **Align terms before fanning out**: Complete Phase 0 serial framing first so every track searches with precise domain terminology and mutually exclusive boundaries.
- **No solo-search shortcut**: When `invoke_subagent` is available, dispatch all planned `A1..An` tracks plus `B` (Red Team) and `C` (Engineering/Open-Source) in parallel.
- **Evidence cards only from subagents**: Subagents return structured, citation-backed evidence cards, never full prose reports. The main session resolves conflicts and writes the final research suite in one consistent, human-readable voice.
- **Strict evidence grading**: Tag every substantive claim as `[Verified]` (backed by an actual retrieved paper, official postmortem, repo, benchmark, or primary source URL) or `[Inferred]` (synthesis, cross-track integration, or experimental hypothesis). Never fabricate authors, metrics, or URLs; mark unverified specifics as `needs primary verification` (`待核对原文`).
- **Premise audit before deep dives**: Always open the main report with `Attack the Premise` reframing and include a Red-Team 3-way confounder disentanglement test before proposing mechanistic claims.
- **Clean prose**: Write in direct, readable academic-engineering prose with concrete specifics. Preserve `[Title](URL)` links and CJK punctuation; never use em-dashes or horizontal rules.
- **Mandatory Output Gate**: Every completed Tier 2 report must end with a tabular `Research Coverage Receipt` (`调研覆盖凭证`) listing benchmark date, dispatched tracks and status, primary works verified, cross-track conflicts resolved, verification gaps, and output file paths.

## Tier 2 Workflow Phases

### Phase 0: Serial Framing and Mutually Exclusive Track Split

1. Run 1 fast serial scoping pass to:
   - Lock the **Research Goal**, **Out-of-Scope Boundaries**, and **Hard Constraints** (compute, VRAM, data, or tooling).
   - Map colloquial user terms to formal academic and engineering terminology.
   - Partition the solution space into **2 to 4 mutually exclusive sub-tracks (`A1..An`, default 3)** with distinct keyword sets so parallel tracks do not retrieve the same top-cited papers.

### Phase 1: Parallel Orthogonal Fan-Out (Default 5 Subagents, Up to 6)

Dispatch **N + 2 independent, read-only subagents** in parallel via `invoke_subagent` (default: `A1..A3` + `B` + `C` = 5; up to 6 for broad topics):

- **Subagents `A1..An` (Multi-Track Deep Dives)**: Each receives one exclusive track, its formal keywords, and its scope boundary. Collect representative papers/works, authors/affiliations, dates, tested models/methods, core mechanisms, and measured metrics.
- **Subagent `B` (Independent Red Team / Falsification)**: Isolated from optimistic framing. Search across all tracks for deflationary null hypotheses, negative results, failure modes, broken ablations, confounder leakage, and strongest counterarguments.
- **Subagent `C` (Engineering and Open-Source Grounding)**: Search across all tracks for GitHub implementations, open-weight models, SAE/probing suites, real compute/VRAM requirements, hidden API judge dependencies, and reproduction traps.

Paste this contract verbatim into every subagent prompt (along with today's date):

```text
[Prior Investigation Evidence Card Contract]
1. Read-only: do not push commits, save skills, or mutate external state.
2. Stay strictly inside your assigned track and keyword boundary.
3. Evidence discipline: attach exact primary source titles, authors/affiliations, dates, and retrieved URLs to every `[Verified]` claim; mark synthesis as `[Inferred]`. Never invent citations or numbers.
4. Structured output only (no long essay): open with `TRACK: <id> | STATUS: COMPLETE | PARTIAL | BLOCKED`, followed by:
   - Key Works & Primary Sources (title, authors, year/month, URL, models/methods, 1-line finding)
   - Core Mechanisms & Measured Metrics
   - Limitations, Failure Modes, or Practical Costs
   - Unresolved Gaps or Unexpected Adjacent Leads
```

**Wakeup safety**: Never call `ask_question` or trigger write-confirmation cards while subagents are active. On `<Automated subagent execution update>`, call `conversations:list(only_return_subagents=true, statuses=["CONVERSATION_STATUS_ACTIVE"], page_size=100)` first and wait until all dispatched tracks complete before reconciling.

### Phase 2: Conflict Audit and Optional Gap-Fill Round (Max 1 Round)

1. Read all completed subagent transcripts via `conversations:read`.
2. Audit coverage and cross-track contradictions across `A1..An`, `B`, and `C`.
3. If a material contradiction or blind spot remains, dispatch **at most 1 targeted gap-fill round** (1 to 2 fresh read-only subagents with narrow verification questions) and wait for convergence.

### Phase 3: 4-File Research Suite and Output Gate

Synthesize all evidence cards in the main session into a **4-file Markdown research suite** in the user's language (collapse into `01_<topic>_report.md` only when the user explicitly asks for a single file or inline chat only):

1. **`00_README.md`**: Benchmark date, trigger observation, core research question, and compact file-index table (`Filename | Role | Recommended Reading Order`).
2. **`01_<topic>_report.md` (9-Section Report)**:
   - Metadata (`Benchmark Date`, `Core Question`, `Evidence Convention`: `[Verified]` vs `[Inferred]`).
   - Sections: (1) Executive Summary & `Attack the Premise` Reframing; (2) Concept Spectrum & Research Aspects Map table; (3–5) Tracks `A1..A3` Deep Dives; (6) Red-Team Premise Audit, Methodological Traps & 3-Way Confounder Disentanglement (`Track B`); (7) Experimental Blueprint Summary (`Track C`); (8) Open Research Gaps ranked by ROI; (9) `Research Coverage Receipt` table & Key Reference Index.
3. **`02_literature_evidence_matrix.md`**: Track-by-track Markdown tables for `A1..An`, `B` (Red Team), and `C` (Open-Source Tooling & Suites).
4. **`03_experiment_protocol_and_probes.md`**: Starter Beat 1 handbook (solo-hardware stack & pitfalls, leakage-proof control/treatment table, quantitative probes & factorial disentanglement matrix, and 3–4 progressive falsifiable experiments starting with a minimal MVP).

## Gotchas

- Do not launch a heavy 5-subagent Tier 2 suite on a casual new idea—default to Tier 1 Quick-Scan first so the researcher gets hands-on quickly.
- Do not drown the reader in hyper-specific repo implementation minutiae during `prior-investigation`; switch to `duzuis-research-workflow`'s `prior-art-design-survey` once a direction is locked.
- Never reuse a completed subagent via `send_message` across Phase 1 and Phase 2; dispatch fresh read-only subagents for gap-fill.
