# framework/ — the flavor-problem write-up

> **Scaffold — author fills this.** `framework/` holds the flavor
> capability's own knowledge: the flavor-problem statement, the
> Yukawa/flavor-mixing construction, the results (fixed angles,
> theorems), and how it draws on the NCG substrate (`domain.ncg`).

## Convention

- **One concept per file**, kebab-case (`yukawa-emergence.md`,
  `mixing-angles.md`).
- State the **register** (rigorous vs interpretive) and the `sources:`.
- Every quoted number goes through `/calc` (from
  `rasa.module.calculations`) into the mounting parent's `calculations/`
  first — no orphan numbers here.

## The adapter seam

This module supplies the **generic flavor-analysis capability**; the
per-project concern it delegates is the concrete **NCG substrate /
spectral-triple inputs** the parent supplies (typically `domain.ncg`).
Keep the module's logic substrate-agnostic; push the specific spectral
data out to the seam.

## Index

TODO: table of concept files as they land.
