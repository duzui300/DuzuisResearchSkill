---
name: duzuis-research-workflow
description: Initialize and govern rigorous AI, ML, and mechanistic interpretability research projects using a two-beat exploration-to-confirmation workflow, instrument calibration, layered attribution elimination, raw-observation sanity checks, recurring independent red-team reviews, plus optional user-triggered prior-art design surveys and research distillation. Use when starting a new research project, initializing a research repo or experiment log, designing experiments, reviewing results, auditing prior art experimental details, distilling a repo into Showroom + lab/, or when the user invokes duzuis-research-workflow.
---
# Duzuis Research Workflow

A reusable meta-workflow for initializing and running rigorous empirical AI/ML research projects without sacrificing exploratory speed or falling into instrument artifacts, redundant rediscovery, and confirmation bias.

## When to Use

- Starting or initializing a new empirical AI, ML, or mechanistic interpretability research project.
- Designing a new experiment stage, intervention, probe, or evaluation benchmark.
- Interpreting surprising metrics, unexpected curves, or strong preliminary results before promoting them to conclusions.
- Organizing research repositories, experiment logs, and milestone reviews.
- Manually triggered optional modules: auditing detailed experimental designs and implementation gotchas in closest prior art (`prior-art-design-survey`) or distilling exploratory work into a clean showcase repo (`research-distiller`).
- For broad, human-readable landscape surveys and initial idea framing before locking onto a specific experimental design, use the standalone companion skill `prior-investigation` (`prior-investigation/SKILL.md`).

## Core Workflow

### Step 1: Initialize Project Structure and Evidence Hygiene

Establish a clean boundary between source code, presentation artifacts, and exploratory scratch work before writing experiment scripts.

- Prefer a dual-layer **"Showroom + `lab/`"** layout: keep clean top-level presentation (`README.md`, `src/`, `experiments/`, `figures/`, `EXPERIMENT_LOG.md`) separate from `lab/` (`lab/exploratory/`, `lab/logs/`, `lab/archive/`).
- Keep code, configs, notebooks, and docs in Git as the single source of truth; keep large binary caches, weights, and archived pilot folders excluded via `.gitignore`.
- Maintain an `EXPERIMENT_LOG.md` tagging every claim as either `[Exploratory]` (unverified signal) or `[Verified]` (passed falsification controls).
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

Preserve creative velocity when testing a new idea instead of over-engineering controls for a dead end. Keep instrument calibration, fast intuition probing, and raw-sample inspection as distinct, low-friction steps rather than one heavy bundle.

- Design the smallest, cheapest experiment that tests your intuition-driven hypothesis directly.
- Run a 15-second raw-observation check before trusting any compressed scalar metric (cosine similarity, judge score, Logit Lens, accuracy): inspect 5 to 10 raw outputs or top-K next-token distributions at the exact decision slot.
- Record the outcome as `[Exploratory]`. If no signal exists, pivot quickly.

### Step 4: Switch to Beat 2 (Confirmatory Attribution Ladder)

Once an exploratory signal looks real, explicitly switch from exploration to confirmation. Write down concrete falsification criteria ("what result would disprove this explanation?") and eliminate trivial causes in order from shallowest to deepest:

1. **Implementation or framework bug**: Verify hook placement, normalization, pooling parity, and deterministic seeding.
2. **Surface lexical, tokenizer, or prompt artifact**: Test alternative neutral prefixes, cleaned disjoint token pools, and paraphrased prompts.
3. **Random noise or general capability degradation**: Compare against equal-norm orthogonal random direction controls and run a brief basic-capability sanity check under the same intervention strength.
4. **Evaluator bias & data-extraction noise**: Filter rollouts with an external judge before extracting steering/persona vectors when behavior compliance is uncertain; replace or cross-check self-judges with an independent external judge, label-order swap debiasing, and a small blinded human annotation sample (reporting inter-rater agreement such as Cohen's kappa).
5. **True internal representation or circuit mechanism**: Only after levels 1 to 4 are ruled out, promote the mechanistic claim to `[Verified]`.

### Step 5: Run Lightweight Independent Red-Team Reviews at Two Gates

Break shared confirmation bias in long single-thread conversations by invoking independent reviewers (subagents or fresh review passes) that evaluate strictly on raw code and data:

- **Pre-Run Design Gate**: Before expensive GPU sweeps, audit the experimental plan for confounders, missing baselines, and statistical power.
- **Milestone Audit Gate**: After completing a core sub-claim, run parallel blind reviews across methodology rigor, theoretical/literature grounding, and code reproducibility before advancing to the next stage.

## Optional User-Triggered Modules

These modules are part of the main skill and are executed **only when explicitly triggered by the user** (do not force them onto quick exploratory turns):

### Module A: `prior-art-design-survey` (Deep Experimental Design & Detail Audit)

Trigger when the user invokes `prior-art-design-survey` or asks to audit **exact experimental designs, implementation choices, and methodological gotchas** from the closest prior art before committing to Beat 2. (Distinct from the standalone `prior-investigation` skill, which provides a broad, human-readable landscape survey of a new idea without diving into low-level implementation minutiae.)

1. **Read primary sources and code in full**: Locate the 2 to 5 closest papers (arXiv full text, appendices, not just abstracts) and their official open-source repositories.
2. **Audit experimental design and implementation details**:
   - **Data & elicitation**: Exact prompt/role generation templates, sample sizes, filtering thresholds, and rollout compliance criteria (e.g., external LLM-judge rubrics separating full vs. partial compliance).
   - **Measurement & representation**: Exact hook site (e.g., post-MLP vs. post-attention residual stream), layer selection/depth, token pooling window, centering/standardization, and vector extraction math.
   - **Intervention & controls**: Exact steering/capping formula, norm scaling, threshold calibration (e.g., percentile), layer span, random/orthogonal controls, and capability preservation benchmarks.
   - **Evaluation & edge-case gotchas**: Judge model, label schema, human-annotation agreement, known reproduction pitfalls, and subtle implementation bugs or undocumented defaults in the official repo.
3. **Partition claims ruthlessly**:
   - **Already Covered / Solved**: Stop claiming these as novel discoveries.
   - **Genuine Open Gaps**: Identify concrete mechanisms, failure modes, or regimes (e.g., circuit-level attribution, cross-lingual transfer, sub-axis decoupling) that prior art left untested or listed as limitations.
4. **Adopt strong baselines and design patterns**: Reuse or adapt prior art's verified rubrics, extraction definitions, control designs, and open-source harnesses rather than building weaker ad-hoc proxies.

### Module B: `research-distiller`

Trigger when the user invokes `research-distiller` or asks to distill a messy exploration into a clean, presentation-ready repository or summary.

1. **Prune exploratory scaffolding**: Separate core `[Verified]` experiments, minimal reproducible scripts, and artifact-backed figures from dead ends, debug cells, and superseded drafts.
2. **Apply Showroom + `lab/` layout**:
   - **Showroom (top-level)**: Crisp `README.md` with exact claims, scope limits, and hero figures; clean `src/` + `experiments/` reproduction entrypoints; `figures/` generated strictly from saved artifacts.
   - **`lab/` (archive/workbench)**: Move exploratory probes, negative runs, and chronological logs into `lab/` (or `.gitignore` superseded pilot folders) so history is preserved without distracting readers.
3. **Sync evidence tags**: Verify that every number and figure in the Showroom matches a saved artifact and carries accurate `[Verified]` vs. `[Exploratory]` status.

## Companion Skills

Standalone skills inside this repository that pair with `duzuis-research-workflow`:

- `prior-investigation` (`prior-investigation/SKILL.md`): Human-readable multi-track landscape survey (4-file suite) for quickly mapping a new idea, mechanisms, red-team confounders, and starter probes before deciding whether to invest in a full project or deep `prior-art-design-survey`.

Planned modular sub-skills as individual stages mature:

- `instrument-calibration`: Model architecture, hook-order, and tokenizer audit scripts.
- `red-team-review`: Multi-perspective blind reviewer templates (methodology, theory, code).
- `confirmatory-controls`: Reusable random-direction, external-judge, and statistical CI harnesses.

## Gotchas

- Do not skip the raw-observation check when a summary metric looks clean; lexical contamination and syntax-slot mismatches frequently produce smooth, plausible-looking curves.
- Do not promote `[Exploratory]` findings into summary figures, papers, or public posts before they pass at least one control rung on the attribution ladder.
- Do not wait until the end of a multi-week project to check the closest prior art; run `prior-investigation` to map the broad landscape early, and run `prior-art-design-survey` for deep experimental details as soon as a Beat 1 signal looks worth scaling.
- Do not clear all forward hooks indiscriminately on modern transformer libraries, as built-in output-recorder hooks may be registered on every layer.
