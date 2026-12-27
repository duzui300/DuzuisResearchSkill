# DuzuisResearchSkill

A modular, rigorous AI/ML and mechanistic interpretability research workflow skill suite for Gemini and AI coding agents.

## Philosophy

High-velocity AI-assisted research fails in four predictable ways: moving so slowly on controls that creative intuition dies, moving so fast in exploration that framework bugs and confirmation bias look like discoveries, scaling a study without checking whether prior art already solved the core claim, or letting an autonomous agent run away and hijack the researcher's understanding loop.

This repository separates **compositional investigation**, **empirical rigor**, and **human-in-the-loop comprehension** across three companion skills:

1. **`prior-investigation` (`prior-investigation/SKILL.md` + `references/`)**: Compositional, modular investigation engine built on **one invariant evidence core** (Phase 0 term/constraint framing, `[Verified]`/`[Inferred]` grading, domain reality check, Evidence-Card subagent contract, Coverage Receipt), **three closed orthogonal axes** (`Depth` x `Lenses` x `Deliverable`), **five named presets across three scenario profiles**, and **pluggable report templates** under `prior-investigation/references/`:
   - **Learn (`learn` -> `references/template-learn.md`)**: Structured domain onboarding (mental model, misconceptions/fads to avoid, barbell curated 2–3 primary resources, starter path; zero academic matrices).
   - **Build (`build` -> `references/template-build.md`)**: Engineering and DIY builds (viable recipes/repos comparison, hardware/VRAM reality, repro traps checklist, minimal runnable MVP path).
   - **Research (`quick-scan`, `landscape`, `project-launch` -> `references/template-research-suite.md`)**: Scales smoothly from lightweight anti-reinventing-the-wheel checks to broad field reading (`README + report + matrix`) to full 4-file project kick-offs (`+ protocol`), with one-line composition/overrides (e.g., `learn + build`, `quick-scan + C`, `landscape + protocol`, `focused [B]`).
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
├── SKILL.md                                        # Core research workflow skill (duzuis-research-workflow)
├── prior-investigation/
│   ├── SKILL.md                                    # Compositional investigation engine router (learn / build / research)
│   └── references/
│       ├── template-learn.md                       # Learn profile report template
│       ├── template-build.md                       # Build / DIY engineering report template
│       └── template-research-suite.md              # Exact 4-file research suite schemas
├── research-copilot/
│   └── SKILL.md                                    # Fluid comprehension-first copilot skill (research-copilot)
├── README.md                                       # Overview and roadmap
└── .gitignore
```

## Roadmap for Future Standalone Sub-Skills

As individual stages mature, they can be spun out into dedicated companion skills inside this repository:

- `instrument-calibration/`: Automated model-norm, hook-order, and tokenizer verification harnesses.
- `red-team-review/`: Structured multi-agent blind review prompts (methodology, theory/literature, code/reproducibility).
- `confirmatory-controls/`: Reusable random-direction, external-judge, and Wilson/bootstrap CI templates.

## Usage

- Import `SKILL.md` into Gemini Skills as `duzuis-research-workflow` when starting a research project, designing experiments, using prior art to guide experimental design (`prior-art-design-survey`), or distilling results (`research-distiller`).
- Import `prior-investigation/` into Gemini Skills as `prior-investigation` and invoke `prior-investigation` (or `/prior-investigation`) with any preset (`learn`, `build`, `quick-scan`, `landscape`, `project-launch`) or combination (e.g., `learn + build`, `quick-scan + C`, `focused [B]`).
- Import `research-copilot/SKILL.md` into Gemini Skills as `research-copilot` and invoke `research-copilot` (or "copilot mode") for step-by-step research discussion, commented modular code delivery, and independent agent code audits.
