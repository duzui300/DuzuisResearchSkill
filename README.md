# DuzuisResearchSkill

A modular, rigorous AI/ML and mechanistic interpretability research workflow skill suite for Gemini and AI coding agents.

## Philosophy

High-velocity AI-assisted research fails in four predictable ways: moving so slowly on controls that creative intuition dies, moving so fast in exploration that framework bugs and confirmation bias look like discoveries, scaling a study without checking whether prior art already solved the core claim, or letting an autonomous agent run away for 20 minutes and hijack the researcher's thinking loop.

This repository separates **broad landscape framing**, **empirical rigor**, and **human-in-the-loop pacing** across three companion skills:

1. **`prior-investigation` (`prior-investigation/SKILL.md`)**: Standalone multi-track prior investigation skill for quickly mapping a new idea for human reading, without getting bogged down in low-level implementation minutiae. Runs serial terminology alignment -> parallel orthogonal subagents (`A1..An` + Red Team `B` + Open-Source/Engineering `C`) -> optional 1-round gap-fill -> standardized **4-file research suite** (`00_README.md`, `01_<topic>_report.md`, `02_literature_evidence_matrix.md`, `03_experiment_protocol_and_probes.md`) with `[Verified]` / `[Inferred]` grading and a tabular `Research Coverage Receipt`.
2. **`duzuis-research-workflow` (`SKILL.md`)**: Core two-beat empirical research meta-workflow plus two user-triggered modules:
   - **Instrument Calibration**: Verify model internals, normalization, tokenizer splits, and hook ordering before trusting measurements.
   - **Beat 1 (Fast Intuition Probe)**: Quickly test intuition-driven hypotheses and inspect raw outputs / top-K token distributions before computing heavy derived metrics.
   - **Beat 2 (Layered Attribution Ladder)**: Systematically rule out bugs, lexical/prompt artifacts, random-noise degradation, and evaluator/rollout-filtering bias before promoting any claim from `[Exploratory]` to `[Verified]`.
   - **Role-Separated Red-Teaming**: Run lightweight independent reviews at both pre-run design gates and milestone audits to break single-thread confirmation bias.
   - **Showroom + `lab/` Hygiene**: Keep code, configs, and logs in Git; separate clean top-level presentation from exploratory scratch work; ban hardcoded numbers in plotting scripts.
   - **Optional User-Triggered Modules**:
     - `prior-art-design-survey`: Survey the closest 2 to 5 primary papers and official repos to directly guide and sharpen our own experimental design (choosing strong baselines, controls, measurement/intervention paradigms, evaluation rubrics, and avoiding known pitfalls) without getting bogged down in minutiae for their own sake.
     - `research-distiller`: Distill verified experiments, reproduction code, and conclusions into a clean Showroom + `lab/` repository.
3. **`research-copilot` (`research-copilot/SKILL.md`)**: Interactive, human-in-the-loop copilot mode that prevents autonomous agent runaway, enforces bounded literature lookups, supports optional full-experiment blueprint proposals on request, and delivers ARENA-style modular code blocks with clear explanatory comments so the user can run, inspect, and iterate step-by-step.

## Repository Structure

```text
DuzuisResearchSkill/
├── SKILL.md                        # Core research workflow skill (duzuis-research-workflow)
├── prior-investigation/
│   └── SKILL.md                    # Standalone broad landscape survey skill (prior-investigation)
├── research-copilot/
│   └── SKILL.md                    # Standalone human-in-the-loop pacing skill (research-copilot)
├── README.md                       # Overview and roadmap
└── .gitignore
```

## Roadmap for Future Standalone Sub-Skills

As individual stages mature, they can be spun out into dedicated companion skills inside this repository:

- `instrument-calibration/`: Automated model-norm, hook-order, and tokenizer verification harnesses.
- `red-team-review/`: Structured multi-agent blind review prompts (methodology, theory/literature, code/reproducibility).
- `confirmatory-controls/`: Reusable random-direction, external-judge, and Wilson/bootstrap CI templates.

## Usage

- Import `SKILL.md` into Gemini Skills as `duzuis-research-workflow` when initializing a research project, designing experiments, using prior art to guide experimental design (`prior-art-design-survey`), or distilling results (`research-distiller`).
- Import `prior-investigation/SKILL.md` into Gemini Skills as `prior-investigation` and invoke `prior-investigation` (or `/prior-investigation`) whenever you want a fast, readable, multi-track landscape survey and 4-file research suite on a new idea.
- Import `research-copilot/SKILL.md` into Gemini Skills as `research-copilot` and invoke `research-copilot` (or "copilot mode") whenever you want step-by-step research discussion and ARENA-style modular, commented code delivery without autonomous agent runaway.
