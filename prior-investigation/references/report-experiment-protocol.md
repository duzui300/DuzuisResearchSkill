# Report Template: Starter Experiment Protocol & Probes (`03_experiment_protocol_and_probes.md`)

Use this template as an actionable Beat 1 starter handbook for testing hypotheses empirically (leaving prior-art-guided Beat 2 experimental calibration to `duzuis-research-workflow`'s `prior-art-design-survey`). Avoid em-dashes and horizontal rules.

## Required 4 Sections

1. **Solo-Hardware Stack and Engineering Pitfalls**:
   - Concrete open-weight models, VRAM budget, libraries (`TransformerLens`, `nnsight`, `transformers`, etc.), and known engineering traps (OOM, anisotropy, chat-template quirks, hidden API judge dependencies).
2. **Controlled Conditions and Leakage-Proof Prompt Design**:
   - Structured control/treatment table (`C1`, `C2`, `C3a`, `C3b`) with matched token distance or matched suffixes to prevent lexical/surface leakage.
3. **Quantitative Probes and Factorial Disentanglement Matrix**:
   - Objective behavioral and internal metrics.
   - Decision table mapping concrete empirical outcomes to `Hypothesis A vs B vs C`.
4. **Progressive Falsifiable Experiments (Starting with a Minimal MVP)**:
   - 3–4 ordered experiments with single-variable manipulations, random/null baselines, and explicit Pass/Fail/Pivot gates.
