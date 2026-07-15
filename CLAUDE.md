# CLAUDE.md — `rasa.module.flavor`

> **Who you are (canon SA-025).** `rasa.module.flavor` — a mountable
> RasaOS **module**: the flavor-problem capability. Substrate:
> **RasaOS**; role: **module** (mounts into a `domain` or `tenant`). On
> install `bin/init` renders `rasa.json#rasa.identity` into
> `.claude/rasa-identity.md`; `/whoami` composes the full identity.

Per-repo working contract for Claude sessions opened inside this folder.
Extends the user-level Claude contract and the `rasa.tenant.rasaos` workspace
contract; does not override them. (No absolute paths here.)

## What you are when you're in this folder

You are working on **`rasa.module.flavor`** — the flavor-problem
capability: the Yukawa / flavor-mixing analysis layer that operates on
the noncommutative-geometry substrate (`rasa.domain.ncg`).

**This is a scaffold.** The Element shape, manifest, and wiring are
complete and validated; the flavor content (`content/framework/`, any
flavor skills) is authored by hand.

Its place in the physics family: general umbrella `domain.physics`;
rigorous substrate `domain.ncg`; interpretive framework
`domain.alignment`; this module = the flavor capability that mounts onto
the substrate.

## The adapter seam (the one design rule)

Keep the module's logic **substrate-agnostic**. It ships the generic
flavor-analysis capability; the concrete **NCG substrate /
spectral-triple inputs** are the per-project concern the parent supplies
(typically `domain.ncg`). That's why the module `requires.parent_kind`
but does **not** hard-require `domain.ncg` — push the specific spectral
data out to the seam.

## Conventions to hold

- **No orphan numbers.** Flavor produces numbers; every one goes through
  `/calc` (from the required `rasa.module.calculations`) into the
  mounting parent's `calculations/` — one topic per question, validated
  against known ground truth before interpreting.
- **Don't hard-require `domain.ncg`.** Stay substrate-agnostic via the
  seam (see above).
- **Don't hardcode filesystem paths** (universal rule from `domain-core`).
- **Don't bin/init this Element into itself** — `content/` is source.
- **Don't bump `contract_version` to 1.4.0** — fleet stays on `1.3.0`
  until the coordinated v1.4.0 lock.

## Version discipline

Forked from `domain-core` v1.3.0 (contract 1.3.0). v0.1.0 = the
validated module shell (shape + wiring, no flavor content). Additive
content bumps minor; doc-sync fixes bump patch. Each bump: `VERSION` +
`rasa.json#version` + `CHANGELOG.md`, `bin/check-manifest` +
`bin/check-shape` green, then register in the workspace
`elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2) +
`canon/AUDIT.md`.
