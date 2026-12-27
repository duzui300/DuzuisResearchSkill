# Report Template: Engineering & Build Playbook (`engineering_playbook.md` or inline)

Use this template for engineering builds, DIY model training, and open-source stack selection. Focus on runnable reality, hardware/VRAM constraints, and failure modes rather than academic literature surveys. Avoid em-dashes and horizontal rules.

## Metadata Header
- **Benchmark Date**: `YYYY-MM-DD`
- **Build Goal & Hard Constraints**: Target outcome + exact hardware/VRAM, budget, OS, or latency limits.
- **Evidence Convention**: `[Verified]` (backed by official repo/docs/benchmarks) vs. `[Inferred]` (engineering judgment or trade-off synthesis).

## Required Sections

1. **Recommended Stack & Decision Summary (`推荐方案与核心结论`)**:
   - Lead directly with the 1 recommended stack for the user's exact hardware/constraints, plus the 1–2 decision thresholds where you would switch to an alternative.
2. **Viable Options & Stack Comparison Matrix (`主流方案与开源栈对比`, Lenses `C` + `D`)**:
   - Compact Markdown table (`<= 5` columns):
     `| Option / Repo | Core Strength | Hardware / VRAM Reality | Hidden Costs / Dependencies | Status |`
   - Note maintenance status, license/API dependencies, and real memory/compute footprint.
3. **Hardware, Data & Repro Traps (`硬件现实与踩坑避雷清单`, Lens `B`)**:
   - Concrete engineering failure modes to avoid before writing code: OOM bottlenecks, tokenizer/chat-template mismatches, quantization/autograd quirks, dataset formatting traps, hidden API or cloud costs, and silent degradation bugs.
4. **Minimal Runnable MVP Recipe (`最小可跑通 MVP 配方`, Lens `D`)**:
   - Concrete end-to-end starter configuration (exact base model/repo, key hyperparameters or flags, sanity-check dataset slice, and what observable output confirms the pipeline is working before scaling up).
5. **Coverage Receipt (`覆盖凭证`)**:
   - Compact Markdown table listing `Benchmark Date`, `Profile & Parallel Tracks`, `Primary Repos / Docs Verified`, `Key Trade-Offs Resolved`, `Verification Gaps`, and `Output Artifacts` (when saved to a file).
