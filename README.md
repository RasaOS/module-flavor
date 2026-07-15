# Rasa · Module · Flavor

**Canonical name:** `rasa.module.flavor`
**Repo / folder:** `module-flavor`
**Kind:** `module` (canon Spec §6; mounts into a `domain` or `tenant`)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (initial scaffold)
**Status:** Scaffold — canon-shaped module shell; flavor content authored by hand.

## What this is

The **flavor-problem capability** for RasaOS — the Yukawa / flavor-mixing
analysis layer. A mountable module that operates on the
noncommutative-geometry substrate (`rasa.domain.ncg`) to work the flavor
problem (fixing mixing angles, Yukawa emergence).

Its place in the physics family:

| Element | Kind | Role |
|---|---|---|
| `rasa.domain.physics` | domain | The general-physics umbrella. |
| `rasa.domain.ncg` | domain | The rigorous NCG substrate this module operates on. |
| `rasa.module.flavor` | module | **This** — the flavor capability, mounted where needed. |
| `rasa.domain.alignment` | domain | CKR's interpretive framework. |

## How it mounts (the adapter seam)

The module ships the generic flavor-analysis capability and delegates
the per-project concern — the concrete **NCG substrate / spectral-triple
inputs** — to a seam the parent supplies (typically `domain.ncg`). It is
**substrate-agnostic**: it does not hard-require `domain.ncg`, so it can
work whatever spectral data a parent provides.

Declare it in a parent's `rasa.json`:

```json
"requires": { "elements": [ { "name": "rasa.module.flavor", "version": ">=0.1.0" } ] }
```

## Layout

| Path | What |
|---|---|
| `content/framework/` | The flavor-problem write-up. **Scaffold — author fills.** |
| `content/skills/{sync,promote,whoami}/` | Inherited Element-mechanics. |
| `rasa.json` | `kind: module`, `requires.parent_kind: [domain,tenant]`, `requires.elements: [module.calculations]`. |

## Dependencies

- **`rasa.module.calculations`** — flavor produces numbers; `/calc` logs
  each into the mounting parent's `calculations/`.

## Status: scaffold

The flavor content (`framework/` write-up, any flavor skills) is
authored by hand. This release is the validated module shell + wiring.

## See also

- Canon Spec §6 — the `module` kind; `requires.parent_kind`.
- `rasa.domain.ncg` — the substrate this module operates on.
- `elements/REGISTRY.md` — this Element's registry row.
