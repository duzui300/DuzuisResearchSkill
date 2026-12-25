---
name: duzuis-research-workflow
description: Initialize and govern rigorous AI, ML, and mechanistic interpretability research projects using 3-tier goal prioritization, progress-based zoom-out and pivoting, lightweight exploration with black-box/fail-fast probes, instrument calibration, layered confirmatory attribution (with strong baselines, ablations, random sampling, and excitement alerts), anti-sycophancy red-team/code audits, plus optional prior-art design surveys and narrative research distillation. Use when starting a new research project, initializing a research repo or experiment log, designing experiments, reviewing results, auditing prior art to guide experimental design, distilling a repo and write-up, or when the user invokes duzuis-research-workflow.
---
# Duzuis Research Workflow

A reusable meta-workflow for running rigorous empirical AI/ML and mechanistic interpretability research without sacrificing exploratory speed or falling into rabbit holes, instrument artifacts, redundant rediscovery, and confirmation bias.

## When to Use

- Starting or initializing a new empirical AI, ML, or mechanistic interpretability research project.
- Setting goals, prioritizing next experiments, or deciding whether to continue or pivot.
- Designing a new experiment stage, intervention, probe, or evaluation benchmark.
- Interpreting surprising metrics, unexpected curves, or strong preliminary results before promoting them to conclusions.
- Manually triggered optional modules: surveying closest prior art to guide experimental design (`prior-art-design-survey`) or distilling verified work into a showcase repo and public write-up (`research-distiller`).
- For quick anti-reinventing-the-wheel checks or broad landscape surveys before locking onto a direction, use `prior-investigation`. For step-by-step interactive coding and discussion, pair with `research-copilot`.

## Core Workflow

### Step 1: Lightweight Start, 3-Tier Goals, and Evidence Hygiene

Keep early exploration low-friction (flexible notebooks and DataFrames for rapid arbitrary plots); defer heavy `Showroom` packaging and strict zero-hardcoding artifact contracts until Beat 2 stabilization or `research-distiller`.

- Start minimal: create `lab/` for exploratory runs and an `EXPERIMENT_LOG.md` in Git (excluding large binary caches/weights via `.gitignore`).
- Anchor `EXPERIMENT_LOG.md` at the top with a **3-Tier Goal Hierarchy** and keep **Prioritizing mode** separate from **Executing mode** (zoom out at natural checkpoints rather than second-guessing mid-code):
  - **Goal**: Overall north star of the project.
  - **Sub-goal**: Current milestone or core question being investigated.
  - **Objective**: Concrete immediate outcome for the current experiment step.
- Maintain three lightweight sections in `EXPERIMENT_LOG.md` (or companion notes):
  1. **Run Log**: Tag every claim `[Exploratory]` (unverified signal) or `[Verified]` (passed falsification controls).
  2. **Highlights & Open Curiosities**: Capture surprising anomalies and side questions for future ideation without derailing the current objective.
  3. **Things I Believe to Be True (Informal Pre-Registration)**: Explicitly distinguish predictions stated *before* seeing data from *post-hoc* explanations formulated after observing results.

### Step 2: Calibrate the Instrument Before Running Science

Inspect the target model, tokenizer, and software stack before trusting any measurement, because framework behavior often masquerades as model behavior.

- Verify model internals: normalization placement (especially final-layer norm), residual stream indexing, hook registration order, and quantization or autograd behavior.
- Verify tokenizer behavior on target languages and cues: check single-token vs. multi-token splits, chat/reasoning template tokens, and assert disjointness across contrasting lexical pools.
- Encode physical invariant assertions into shared utilities:
  1. Final-layer Logit Lens must match forward-pass logits within `1e-3` (catches double normalization).
  2. Post-intervention residual delta norm must match the intended perturbation magnitude (catches hook-order or device mismatches).
  3. Saved activation caches must record metadata (`model_id`, `quant_mode`, `layer`, `pooling_mode`) and validate parity on load.

### Step 3: Run Beat 1 (Fast Exploration, Surface Area & Fail-Fast)

North Star: **Information Gain (gaining surface area)**. Keep most probability mass on *"something I haven't thought of yet"*, and resist rushing into formal hypothesis testing before exploring anomalies.

- **Black-Box & Simple Methods First**: Before building complex white-box hooks, SAEs, or steering pipelines, talk to the model, inspect outputs/CoT, vary prompts, or test a simple prompting baseline to check whether internals are actually needed.
- **Fail-Fast First**: Before scaling, ask: *"If this direction is doomed, how can I discover that as cheaply and directly as possible?"* De-risk on the smallest viable model or data slice first.
- **Quick Raw-Observation Check**: Before trusting any compressed scalar metric (cosine similarity, judge score, Logit Lens, accuracy), inspect 5 to 10 raw outputs or top-K next-token distributions at the exact decision slot.
- **Anti-Rabbit-Hole Zoom-Out & Post-Mortem**:
  - Before launching any heavy or expensive experiment, pause to check whether a simpler, cheaper test can yield the same information.
  - Judge progress by **information gain**: when an approach stops teaching you anything new, zoom out and switch approaches or pivot (default to pivoting away from dead ends rather than sunk-cost persistence).
  - When wrapping up or pivoting a direction, run a brief **Post-Mortem** (what worked, what failed, friction points, and process updates).

### Step 4: Switch to Beat 2 (Confirmatory Attribution Ladder & Good Science)

Once an exploratory signal looks real, explicitly switch to confirmation and write down concrete falsification criteria ("what result would disprove this?").

- **Excitement = High-Risk Alert**: Treat unusually clean, exciting, or intuition-confirming results as an automatic red flag for bugs or confounders—intensify falsification before celebrating.
- Eliminate trivial causes in order from shallowest to deepest:
  1. **Implementation or framework bug**: Verify hook placement/order, normalization, pooling parity, and deterministic seeding.
  2. **Surface lexical, tokenizer, or prompt artifact**: Test alternative neutral prefixes, cleaned disjoint token pools, and paraphrased prompts.
  3. **Baselines, ablations & capability degradation**:
     - Compare against **strong practical baselines** (e.g., system prompt / prompting vs. steering vector) tuned with equal effort (**do not sandbag baselines**).
     - Run **component ablations** removing each moving part of a multi-part method to prove it is necessary.
     - Compare against equal-norm orthogonal random direction controls and verify basic capability preservation under the same intervention strength.
  4. **Evaluator bias, data noise & cherry-picking**: Filter rollouts with an external judge when behavior compliance is uncertain; cross-check with an independent external judge, label-order swap debiasing, and a small blinded human sample (reporting inter-rater agreement). Whenever presenting qualitative analysis, include **randomly sampled un-cherry-picked examples**.
  5. **True internal representation or circuit mechanism**: Only after levels 1 to 4 are ruled out, promote the claim to `[Verified]`, and enforce the zero-hardcoding contract (compute scripts emit `.json`/`.npz` artifacts; plotting scripts only read saved artifacts).

### Step 5: Independent Anti-Sycophancy Red-Team & Code Audits

Break shared confirmation bias in long single-thread conversations by invoking independent reviewers (fresh subagents or separate review passes) using **third-party anti-sycophancy framing** (e.g., *"Someone else proposed this claim/plan/code and it looks suspicious—give brutally honest feedback on what simple, boring explanation or subtle bug they missed"*):

- **Pre-Run Design Gate**: Before expensive GPU sweeps, audit the experimental plan for confounders, sandbagged/missing baselines, and statistical power.
- **Milestone Audit Gate**: After completing a core sub-claim, run parallel blind reviews across methodology rigor, theoretical/literature grounding, and code reproducibility.
- **Pre-Distillation Code Audit**: Before treating results as final or writing up, have an independent agent audit core measurement and intervention code line-by-line against subtle LLM/framework bugs (hook order, norm placement, pooling, tokenization).

## Optional User-Triggered Modules

Executed **only when explicitly triggered by the user**:

### Module A: `prior-art-design-survey` (Prior-Art Survey to Guide Experimental Design)

Trigger when the user invokes `prior-art-design-survey` or asks to survey the closest prior art to **guide, calibrate, and sharpen our own experimental design** before scaling or entering Beat 2.

1. **Read primary sources and code with a design lens**: Locate the 2 to 5 closest papers (arXiv full text, appendices, not just abstracts) and their official open-source repositories.
2. **Extract design-relevant patterns and key gotchas**:
   - **Data & elicitation**: Core prompt/role design, sample-size scale, and rollout filtering logic.
   - **Measurement & representation**: Key hook site, layer range, token pooling window, and vector extraction choices.
   - **Intervention & controls**: Steering/capping design, scaling/threshold calibration, strong baselines, random/orthogonal controls, and capability checks.
   - **Evaluation & practical pitfalls**: Judge model, label schema, human-annotation checks, and subtle gotchas to avoid.
3. **Partition claims ruthlessly**: Separate **Already Covered / Solved** from **Genuine Open Gaps**.
4. **Translate into our concrete experimental design**: Specify what to adopt directly, what to modify, and the exact next experiment.

### Module B: `research-distiller` (Showroom Packaging & Iterative Public Write-Up)

Trigger when the user invokes `research-distiller` or asks to distill verified work into a presentation-ready repository or public write-up (blog post, LessWrong/AF post, arXiv/workshop paper). Remember: **Distillation has a higher evidence bar than Understanding**—convince a skeptical outsider, not just yourself.

1. **Package Showroom + `lab/`**:
   - **Showroom (top-level)**: Crisp `README.md` with exact claims, scope limits, and hero figures; clean `src/` + `experiments/` reproduction entrypoints; `figures/` generated strictly from saved `.json`/`.npz` artifacts.
   - **`lab/`**: Archive exploratory probes, negative runs, and chronological logs without cluttering the showcase.
   - Sync every number and figure to saved artifacts and accurate `[Verified]` vs. `[Exploratory]` tags.
2. **Iterative Write-Up Pipeline**:
   - **1–3 Core Claims & Narrative**: Compress the takeaway to 1–3 concrete, defensible claims.
   - **TL;DR / Abstract**: Draft the condensed pitch first.
   - **Bullet-Point Outline**: Map each claim to its supporting evidence and controls (best checkpoint for mentor/red-team feedback).
   - **Key Figures + Random Samples**: Build clear, self-contained figures and include randomly sampled qualitative examples (in appendix if needed) to prove no cherry-picking.
   - **Intro -> Prose**: Write simply to inform, not to hype; assume the reader has zero prior context.
3. **Honest Limitations & Negative Results**: Explicitly state key limitations and failure modes. Treat well-analyzed negative or inconclusive results as high-value findings rather than forcing an inflated positive story.

## Gotchas

- Do not skip the raw-observation check when a summary metric looks clean; lexical contamination and syntax-slot mismatches frequently produce smooth, plausible-looking curves.
- Do not promote `[Exploratory]` or post-hoc findings into summary figures, papers, or public posts before they pass attribution controls.
- Do not clear all forward hooks indiscriminately on modern transformer libraries, as built-in output-recorder hooks may be registered on every layer.
