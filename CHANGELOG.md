# CHANGELOG — `rasa.module.flavor`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.0 — INITIAL (2026-07-14)

First scaffold. The **flavor-problem capability** — a mountable module
for Yukawa / flavor-mixing analysis on the NCG substrate.

### Ships

- **Module shell** (`kind: module`, `shape_pattern: toolkit`): a
  `content/framework/` home for the flavor write-up (**scaffold — author
  fills**) + the inherited Element-mechanics skills (`/sync`, `/promote`,
  `/whoami`). Domain-authoring baggage from the `domain-core` fork
  (codify/handoff/new-skill/onboard/resume/update-docs, `rules/`,
  `agents/`, `templates/`, `SHAPE.md`) stripped.

### Shape + wiring

- `requires.parent_kind: [domain, tenant]`.
- `requires.elements[] → rasa.module.calculations >=0.1.0` (flavor
  produces numbers; `/calc` logs them). Deliberately does **not**
  hard-require `domain.ncg` — substrate-agnostic via the adapter seam.
- `capabilities: [flavor.problem, flavor.yukawa, flavor.mixing]`.
- `contract_version: 1.3.0` (fleet convention until the v1.4.0 lock).
- Public.

### Not yet

The flavor content (the Yukawa/mixing write-up, any flavor skills) is
authored by hand — this release is the validated shell + wiring only.
