# content/ — what `rasa.module.flavor` ships

A **module shell** (the flavor-problem capability). This is a scaffold —
the flavor content is authored by hand. Everything here is generic
Element structure until then.

| Path | Installs to | What it is |
|---|---|---|
| `framework/` | `.claude/flavor/framework/` | The flavor-problem write-up (Yukawa emergence, mixing angles). **Scaffold — author fills.** |
| `skills/{sync,promote,whoami}/` | `.claude/skills/…` | Inherited Element-mechanics (SA-024/025). |
| `skills/README.md` | `.claude/skills/README.md` | Skill-folder conventions. |

## The adapter seam

This module supplies the generic **flavor-analysis capability**; the
per-project concern it delegates to the parent is the concrete **NCG
substrate / spectral-triple inputs** (typically from `rasa.domain.ncg`).
Keep the module's logic substrate-agnostic; push the specific spectral
data out to the seam.

## Dependencies

- **`rasa.module.calculations`** (`requires.elements[]`) — flavor
  produces numbers; `/calc` logs each into the mounting parent's
  `calculations/` (no orphan numbers).

Mounts into a `domain` or `tenant` (`requires.parent_kind`). It does
**not** hard-require `domain.ncg` — it operates on whatever NCG substrate
the parent supplies via the seam.
