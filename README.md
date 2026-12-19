# DuzuisResearchSkill

A modular, rigorous AI/ML and mechanistic interpretability research workflow skill for Gemini and AI coding agents.

## Philosophy

High-velocity AI-assisted research fails in three predictable ways: moving so slowly on controls that creative intuition dies, moving so fast in exploration that framework bugs and confirmation bias look like discoveries, or scaling a study without checking whether prior art already solved the core claim.

`duzuis-research-workflow` solves this with a structured **two-beat loop** plus two **user-triggered modules**:

1. **Instrument Calibration**: Verify model internals, normalization, tokenizer splits, and hook ordering before trusting measurements.
2. **Beat 1 (Fast Intuition Probe)**: Quickly test intuition-driven hypotheses and inspect raw outputs / top-K token distributions before computing heavy derived metrics.
3. **Beat 2 (Layered Attribution Ladder)**: Systematically rule out bugs, lexical/prompt artifacts, random-noise degradation, and evaluator/rollout-filtering bias before promoting any claim from `[Exploratory]` to `[Verified]`.
4. **Role-Separated Red-Teaming**: Run lightweight independent reviews at both pre-run design gates and milestone audits to break single-thread confirmation bias.
5. **Showroom + `lab/` Hygiene**: Keep code, configs, and logs in Git; separate clean top-level presentation from exploratory scratch work; ban hardcoded numbers in plotting scripts.
6. **Optional User-Triggered Modules**:
   - `prior-art-design-survey`: Benchmark against closest primary papers and open-source baselines to separate already-solved claims from genuine open gaps.
   - `research-distiller`: Distill verified experiments, reproduction code, and conclusions into a clean Showroom + `lab/` repository.

## Repository Structure

```text
DuzuisResearchSkill/
├── SKILL.md          # Core top-level research workflow skill (with optional modules)
├── README.md         # Overview and roadmap
└── .gitignore
```

## Roadmap for Future Standalone Sub-Skills

As individual stages mature, they can be spun out into dedicated companion skills inside this repository:

- `instrument-calibration/`: Automated model-norm, hook-order, and tokenizer verification harnesses.
- `red-team-review/`: Structured multi-agent blind review prompts (methodology, theory/literature, code/reproducibility).
- `confirmatory-controls/`: Reusable random-direction, external-judge, and Wilson/bootstrap CI templates.

## Usage

Import `SKILL.md` into Gemini Skills (or any agent supporting `SKILL.md`), then invoke it when initializing a new research project, designing a new experimental stage, auditing prior art, or distilling results.
