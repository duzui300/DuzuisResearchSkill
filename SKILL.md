---
name: duzuis-research-workflow
description: Initialize and govern rigorous AI, ML, and mechanistic interpretability research projects using a two-beat exploration-to-confirmation workflow, instrument calibration, layered attribution elimination, raw-observation sanity checks, and recurring independent red-team reviews. Use when starting a new research project, initializing a research repo or experiment log, designing experiments, reviewing results, or when the user invokes duzuis-research-workflow or asks to run their standard research workflow.
---

# Duzuis Research Workflow

A reusable meta-workflow for initializing and running rigorous empirical AI/ML research projects without sacrificing exploratory speed or falling into instrument artifacts and confirmation bias.

## When to Use

- Starting or initializing a new empirical AI, ML, or mechanistic interpretability research project.
- Designing a new experiment stage, intervention, probe, or evaluation benchmark.
- Interpreting surprising metrics, unexpected curves, or strong preliminary results before promoting them to conclusions.
- Organizing research repositories, experiment logs, and milestone reviews.

## Core Workflow

### Step 1: Initialize Project Structure and Evidence Hygiene

Establish a clean boundary between source code and binary artifacts before writing experiment scripts, because mixed ad-hoc notebooks and cloud folders cause silent version drift.

- Keep code, configs, notebooks, and docs in Git as the single source of truth; keep large binary caches and figures in external artifact storage excluded via `.gitignore`.
- Create an experiment log that tags every claim as either `[Exploratory]` (unverified signal) or `[Verified]` (passed falsification controls).
- Enforce a zero-hardcoding contract between compute and plotting: experiment scripts emit structured `.json` or `.npz` artifacts, and plotting scripts only read those artifacts. Label any conceptual overlay explicitly as `schematic`.

### Step 2: Calibrate the Instrument Before Running Science

Inspect the target model, tokenizer, and software stack before trusting any measurement, because framework behavior often masquerades as model behavior.

- Verify model internals: normalization placement (especially final-layer norm), residual stream indexing, and quantization or autograd behavior.
- Verify tokenizer behavior on target languages and cues: check single-token vs. multi-token splits and assert disjointness across contrasting lexical pools.
- Encode physical invariant assertions into shared utilities:
  1. Final-layer Logit Lens must match forward-pass logits within `1e-3` (catches double normalization).
  2. Post-intervention residual delta norm must match the intended perturbation magnitude (catches hook-order or device mismatches).
  3. Saved activation caches must record metadata (`model_id`, `quant_mode`, `layer`, `pooling_mode`) and validate parity on load.

### Step 3: Run Beat 1 (Fast Intuition Probe)

Preserve creative velocity when testing a new idea instead of over-engineering controls for a dead end.

- Design the smallest, cheapest experiment that tests your intuition-driven hypothesis directly.
- Before trusting any compressed scalar metric (cosine similarity, judge score, Logit Lens, accuracy), inspect 5 to 10 raw outputs or top-K next-token distributions at the exact decision slot.
- Record the outcome as `[Exploratory]`. If no signal exists, pivot quickly.

### Step 4: Switch to Beat 2 (Confirmatory Attribution Ladder)

Once an exploratory signal looks real, explicitly switch from exploration to confirmation. Write down concrete falsification criteria ("what result would disprove this explanation?") and eliminate trivial causes in order from shallowest to deepest:

1. **Implementation or framework bug**: Verify hook placement, normalization, pooling parity, and deterministic seeding.
2. **Surface lexical, tokenizer, or prompt artifact**: Test alternative neutral prefixes, cleaned disjoint token pools, and paraphrased prompts.
3. **Random noise or general capability degradation**: Compare against equal-norm orthogonal random direction controls and run a brief basic-capability sanity check under the same intervention strength.
4. **Evaluator bias**: Replace or cross-check self-judges with an independent external judge, label-order swap debiasing, and a small blinded human annotation sample (reporting inter-rater agreement such as Cohen's kappa).
5. **True internal representation or circuit mechanism**: Only after levels 1 to 4 are ruled out, promote the mechanistic claim to `[Verified]`.

### Step 5: Run Lightweight Independent Red-Team Reviews at Two Gates

Break shared confirmation bias in long single-thread conversations by invoking independent reviewers (subagents or fresh review passes) that evaluate strictly on raw code and data:

- **Pre-Run Design Gate**: Before expensive GPU sweeps, audit the experimental plan for confounders, missing baselines, and statistical power.
- **Milestone Audit Gate**: After completing a core sub-claim, run parallel blind reviews across methodology rigor, theoretical/literature grounding, and code reproducibility before advancing to the next stage.

## Planned Modular Sub-Skills

This workflow serves as the top-level research initializer. Specialized sub-skills can be spun out as reusable modules when deeper checklists are needed:

- `instrument-calibration`: Model architecture, hook-order, and tokenizer audit scripts.
- `red-team-review`: Multi-perspective blind reviewer templates (methodology, theory, code).
- `confirmatory-controls`: Reusable random-direction, external-judge, and statistical CI harnesses.

## Gotchas

- Do not skip the raw-observation check when a summary metric looks clean; lexical contamination and syntax-slot mismatches frequently produce smooth, plausible-looking curves.
- Do not promote `[Exploratory]` findings into summary figures, papers, or public posts before they pass at least one control rung on the attribution ladder.
- Do not clear all forward hooks indiscriminately on modern transformer libraries, as built-in output-recorder hooks may be registered on every layer.
