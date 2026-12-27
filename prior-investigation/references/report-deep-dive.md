# Report Template: 9-Section Deep-Dive Report (`01_<topic>_report.md`)

Use this template for comprehensive multi-track research synthesis (`landscape`, `project-launch`, or composed deep dives). Write in cohesive, readable academic-engineering prose with `[Verified]` / `[Inferred]` tags and `[Title](URL)` links. Avoid em-dashes and horizontal rules.

## Metadata Header
- **Benchmark Date**: `YYYY-MM-DD`
- **Core Question**: Exact scoped question.
- **Evidence Convention**: `[Verified]` (backed by retrieved primary sources/repos) vs. `[Inferred]` (cross-track synthesis or hypothesis).

## Required 9 Sections

1. **Executive Summary and Problem Reframing (`执行摘要与问题重构`)**: Apply `Attack the Premise` to reframe naive/colloquial assumptions, synthesize the orthogonal mechanistic pillars across `A1..An`, and close with a precise operational definition (`[Inferred]`).
2. **Concept Spectrum and Research Aspects Map (`核心概念光谱与研究切入点地图`)**: One compact Markdown table mapping 4–5 non-overlapping research aspects:
   `| Aspect | Core Mechanism Question | Target Representation | Methods | Key Anchor Works |`
3. **Track A1 Deep Dive (`Track A1`)**: Structured subsections (`3.1`, `3.2`, ...) covering core mechanisms, quantitative metrics, and primary links.
4. **Track A2 Deep Dive (`Track A2`)**: Structured subsections (`4.1`, `4.2`, ...) covering behavioral, post-training, or secondary drivers and interactions.
5. **Track A3 Deep Dive (`Track A3`)**: Structured narrative covering formal frameworks, benchmarks, dynamics, or adjacent-domain mechanisms (if `An` has 2 or 4 tracks, merge or expand Sections 3..5 cleanly while keeping the 9-section structure).
6. **Red-Team Premise Audit and Confounders (`红队前提审查与三大混淆因子`, `Track B`)**:
   - Conceptual warnings (`6.1`).
   - Methodological traps for probes, SAEs, steering, or benchmarks (`6.2`).
   - **3-Way Confounder Disentanglement (`6.3`)**: State 3 competing hypotheses (`Hypothesis A vs B vs C`) that produce identical surface outputs, plus concrete factorial or causal intervention tests to separate them.
7. **Experimental Blueprint / OSS Stack Summary (`可解释性/实证实验蓝图摘要`, `Track C`)**:
   - When paired with `report-experiment-protocol.md`: summarize the solo-reproducible open-source stack, control conditions, probes, and 3–4 progressive falsifiable experiments, pointing to `03_experiment_protocol_and_probes.md`.
   - When `report-experiment-protocol.md` is omitted (e.g., `landscape`): focus on the open-source tooling ecosystem, available weights/benchmarks, and hardware reality.
8. **Open Research Gaps and High-Value Directions (`开放研究缺口与高价值选题建议`)**: 3–4 blue-ocean directions ranked by ROI and novelty (`[Inferred]`).
9. **Research Coverage Receipt (`调研覆盖凭证`) & Key Reference Index**:
   - Structured Markdown table covering: `Benchmark Date`, `Profile & Parallel Tracks` (every `A1..An`, `B`, `C`, and Phase 2 gap-fill status), `Primary Works Verified`, `Cross-Track Conflicts Resolved`, `Verification Gaps` (`needs primary verification` / `待核对原文`), and `Output Artifacts`.
   - Followed by `### Key Reference Index` linking to `02_literature_evidence_matrix.md` (when emitted).
