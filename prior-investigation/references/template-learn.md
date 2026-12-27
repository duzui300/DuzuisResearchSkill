# Template: Learn Profile (`learn`)

Use this structure for structured domain onboarding and mental-model building (not research papers). Keep prose crisp, intuitive, and free of academic boilerplate, em-dashes, or horizontal rules.

## Metadata Header
- **Benchmark Date**: `YYYY-MM-DD`
- **Topic & Learning Goal**: 1 sentence stating what the reader wants to understand.
- **Evidence Convention**: `[Verified]` (backed by primary docs/papers/repos) vs. `[Inferred]` (synthesis or pedagogical framing).

## Required Sections

### 1. Core Mental Model (`核心心智模型与直觉`)
- Explain the big picture in plain, gears-level terms before introducing jargon.
- Name the 3–5 load-bearing concepts and how they connect (one compact table: `| Concept | Plain-Language Role | Key Mechanism / Formula |`).
- Clarify the boundary: what problem this actually solves vs. adjacent concepts people confuse it with.

### 2. Common Misconceptions & Outdated Fads (`常见误区与过时范式`, Lens `B`)
- List 3–5 traps that trip up newcomers (outdated tutorials, misleading terminology, overhyped methods that the field has moved past, or subtle conceptual confusions) with `[Verified]` citations where available.

### 3. Barbell Curated Reading & Resource Path (`精选一手学习路径`)
- Apply the **Barbell Strategy**: skip bloated 50-link lists. Recommend **only the 2–3 highest-signal primary resources** (official docs, seminal walkthroughs, interactive tutorials, or reference implementations) in a compact table:
  `| Order | Resource | Type | Why This One | What to Skip / Focus On |`

### 4. Minimal Hands-On Starter Path (`最小上手验证路径`)
- Give 1–2 concrete, low-friction ways to verify understanding empirically (a tiny toy script, interactive visualization, or a 3-question self-check) rather than passive reading.

### 5. Coverage Receipt (`覆盖凭证`)
- Compact 2–3 line receipt in `chat-brief`, or a small table in `single-doc` listing `Benchmark Date`, `Preset & Lenses`, `Primary Sources Verified`, and `Verification Gaps`.
