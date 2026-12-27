# Report Template: Evidence & Tooling Matrix (`02_literature_evidence_matrix.md`)

Use this template whenever an investigation needs a structured, track-by-track catalog of verified primary papers, red-team critiques, and open-source tools/repos. Avoid em-dashes and horizontal rules.

## Track Tables

Include every track active in the investigation with these exact column schemas:

### Tracks `A1..An` (Primary Works / Literature / Mechanisms)
`| # | Title | Authors & Affiliation | Date | Models & Methods | Core Findings | Status |`

### Track `B` (Red Team / Negative Results / Failure Modes)
`| # | Title | Authors & Affiliation | Date | Critique Target | Core Evidence & Warning | Status |`

### Track `C` (Open-Source Tooling, Repos & Suites)
`| Tool / Suite | Source Link | Key Specs & Use Case | Status |`

- Populate `Status` strictly with `[Verified]` (primary source/URL retrieved and checked) or `needs primary verification` (`待核对原文`).
