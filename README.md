# DuzuisResearchSkill

A modular, rigorous AI/ML and mechanistic interpretability research workflow skill suite for Gemini and AI coding agents.

## Philosophy

High-velocity AI-assisted research fails in four predictable ways: moving so slowly on controls that creative intuition dies, moving so fast in exploration that framework bugs and confirmation bias look like discoveries, scaling a study without checking whether prior art already solved the core claim, or letting an autonomous agent run away and hijack the researcher's understanding loop.

This repository separates **barbell literature scoping**, **empirical rigor**, and **human-in-the-loop comprehension** across three companion skills:

1. **`prior-investigation` (`prior-investigation/SKILL.md`)**: Two-tier barbell literature and landscape survey skill:
   - **Tier 1 (Quick-Scan Mode)**: Default lightweight anti-reinventing-the-wheel check for new sparks and throwaway mini-projects (closest 2–3 works, biggest obvious trap, fastest Beat 1 probe).
   - **Tier 2 (Full 4-File Suite)**: Serial terminology alignment -> parallel orthogonal subagents (`A1..An` + Red Team `B` + Open-Source/Engineering `C`) -> optional 1-round gap-fill -> standardized **4-file research suite** (`00_README.md`, `01_<topic>_report.md`, `02_literature_evidence_matrix.md`, `03_experiment_protocol_and_probes.md`) with `[Verified]` / `[Inferred]` grading and a tabular `Research Coverage Receipt`.
2. **`duzuis-research-workflow` (`SKILL.md`)**: Core empirical research meta-workflow plus two user-triggered modules:
   - **Lightweight Start & 3-Tier Goals**: Start minimal (`lab/` + `EXPERIMENT_LOG.md`), anchor with `Goal / Sub-goal / Objective`, track Highlights and informal pre-registration, and defer heavy `Showroom` packaging until Beat 2 stabilization or distillation.
   - **Instrument Calibration**: Verify model internals, normalization, tokenizer splits, and hook ordering before trusting measurements.
   - **Beat 1 (Fast Exploration, Surface Area & Fail-Fast)**: Prioritize information gain, try black-box/simple baselines first, inspect raw outputs / top-K tokens before derived metrics, and zoom out/pivot with a brief post-mortem when information gain stalls.
   - **Beat 2 (Confirmatory Attribution Ladder & Good Science)**: Treat unusually exciting signals as high-risk alerts; rule out bugs, lexical/prompt artifacts, strong non-sandbagged baselines, component ablations, random-direction degradation, evaluator bias, and cherry-picking before promoting claims to `[Verified]`.
   - **Independent Anti-Sycophancy Red-Team & Code Audits**: Use third-party adversarial framing at pre-run design gates, milestone audits, and pre-distillation line-by-line code audits.
   - **Optional User-Triggered Modules**:
     - `prior-art-design-survey`: Survey the closest 2 to 5 primary papers and official repos to directly guide and sharpen our own experimental design (strong baselines, controls, measurement/intervention paradigms, evaluation rubrics, and pitfalls).
     - `research-distiller`: Package verified work into `Showroom + lab/` and run an iterative public write-up pipeline (`1–3 Core Claims -> TL;DR -> Bullet Outline -> Key Figures + Random Samples -> Prose`) with honest limitations.
3. **`research-copilot` (`research-copilot/SKILL.md`)**: Fluid, human-in-the-loop collaboration loop focused on **deep comprehension over hand-coding boilerplate**: anti-sycophancy discussion, lightweight prediction checks for research taste, bounded literature lookups, ARENA-style commented single-block code delivery, and independent fresh-agent code audits to catch subtle bugs.

## Repository Structure

```text
DuzuisResearchSkill/
├── SKILL.md                        # Core research workflow skill (duzuis-research-workflow)
├── prior-investigation/
│   └── SKILL.md                    # Two-tier barbell literature survey skill (prior-investigation)
├── research-copilot/
│   └── SKILL.md                    # Fluid comprehension-first copilot skill (research-copilot)
├── README.md                       # Overview and roadmap
└── .gitignore
```

## Roadmap for Future Standalone Sub-Skills

As individual stages mature, they can be spun out into dedicated companion skills inside this repository:

- `instrument-calibration/`: Automated model-norm, hook-order, and tokenizer verification harnesses.
- `red-team-review/`: Structured multi-agent blind review prompts (methodology, theory/literature, code/reproducibility).
- `confirmatory-controls/`: Reusable random-direction, external-judge, and Wilson/bootstrap CI templates.

## Usage

- Import `SKILL.md` into Gemini Skills as `duzuis-research-workflow` when starting a research project, designing experiments, using prior art to guide experimental design (`prior-art-design-survey`), or distilling results (`research-distiller`).
- Import `prior-investigation/SKILL.md` into Gemini Skills as `prior-investigation` and invoke `prior-investigation` (or `/prior-investigation`) for either a Quick-Scan sanity check or a full 4-file multi-track landscape survey.
- Import `research-copilot/SKILL.md` into Gemini Skills as `research-copilot` and invoke `research-copilot` (or "copilot mode") for step-by-step research discussion, commented modular code delivery, and independent agent code audits.
