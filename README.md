# DuzuisResearchSkill

A modular, rigorous AI/ML and mechanistic interpretability research workflow skill for Gemini and AI coding agents.

## Philosophy

High-velocity AI-assisted research easily falls into two failure modes: moving so slowly on controls that creative intuition dies, or moving so fast in exploration that framework bugs, tokenizer artifacts, and shared confirmation bias get mistaken for scientific discoveries.

`duzuis-research-workflow` solves this with a structured **two-beat loop**:

1. **Instrument Calibration**: Verify model internals, normalization, tokenizer splits, and hook ordering before trusting measurements.
2. **Beat 1 (Fast Intuition Probe)**: Quickly test intuition-driven hypotheses and inspect raw outputs / top-K token distributions before computing heavy derived metrics.
3. **Beat 2 (Layered Attribution Ladder)**: Systematically rule out bugs, lexical/prompt artifacts, random-noise degradation, and judge bias before promoting any claim from `[Exploratory]` to `[Verified]`.
4. **Role-Separated Red-Teaming**: Run lightweight independent reviews at both pre-run design gates and milestone audits to break single-thread confirmation bias.
5. **Single-Source Hygiene**: Keep code, configs, and logs in Git; keep binary caches and outputs separate; ban hardcoded numbers in plotting scripts.

## Repository Structure

```text
DuzuisResearchSkill/
├── SKILL.md          # Core top-level research initializer skill
├── README.md         # Overview and roadmap
└── .gitignore
```

## Roadmap for Modular Sub-Skills

As individual stages mature, they can be expanded into dedicated companion skills inside this repository:

- `instrument-calibration/`: Automated model-norm, hook-order, and tokenizer verification harnesses.
- `red-team-review/`: Structured multi-agent blind review prompts (methodology, theory/literature, code/reproducibility).
- `confirmatory-controls/`: Reusable random-direction, external-judge, and Wilson/bootstrap CI templates.

## Usage

Import `SKILL.md` into Gemini Skills (or any agent supporting `SKILL.md`), then invoke it when initializing a new research project, designing a new experimental stage, or auditing preliminary results.
