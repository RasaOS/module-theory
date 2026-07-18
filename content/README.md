# `rasa.module.theory` — content

What this module ships and where it installs. This file is author-time
documentation (not installed into consumer projects).

## The one-liner

The **theory** module: a portable, folder-per-theory workspace for tracking
stated, cross-cutting patterns held against evidence — established and
internally-developed — with an append-only prediction ledger, an append-only
challenge ledger, a provenance-of-origin axis, and an epistemic-standing
lifecycle that never reaches "true."

## What installs where

| Source | Installs to | Policy | What it is |
|---|---|---|---|
| `content/theory-rules.md` | `.claude/theory-rules.md` | file-replace | The spine — the theory node, the origin×standing model, the two append-only ledgers, the zero-first-party-evidence rule, the soft research↔theory seam, INDEX conventions, and the one `standing_criteria` hard-stop. Element-owned; refreshed on upgrade. Distinct filename (never collides with `research-rules.md`). |
| `content/theory-template/` | `.claude/theory-template/` | directory-mirror | The per-theory skeleton (`README` + `predictions` + `challenges` + optional `structure`) a future `/theory new` instantiates into `theories/<slug>/`. Element-owned. |
| `content/skills/` | `.claude/skills/` | directory-mirror | The inherited house skills only at v0.1.0: `/sync`, `/promote`, `/whoami`. The domain-specific `/theory` skill is deferred to v0.2.0. Element-owned. |
| `seed/theory-canon.md.template` | `.claude/theory-canon.md` | skip-if-exists | **The seam** — theory root + tag taxonomy + `formal_structure` + the **required** `standing_criteria` + `evidence_source` + optional promotion target. Project-owned; the strong-standing move hard-stops until `standing_criteria` is filled. |
| `seed/theories/INDEX.md.template` | `theories/INDEX.md` | skip-if-exists | The theory registry (a plain frontmatter rollup). Project-owned; also creates the `theories/` root. |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Connection-Contract lockfile, SHA-stamped at init. |
| `seed/rasa-deployment.md.template` | `.claude/rasa-deployment.md` | skip-if-exists | The deployment identity layer (SA-025); project-owned. `bin/init` also generates `.claude/rasa-identity.md` from `rasa.identity`. |

## The capability (the reason it exists)

**Track theories** — each theory is a `theories/<slug>/` folder with a fixed
shape (`README` Statement/Scope/Assessment + `predictions` + `challenges` +
optional `structure`), two orthogonal axes (`origin` = where the claims came
from; `status` = standing, with no "true" state), and a row in the regenerable
`theories/INDEX.md`. It holds **zero first-party evidence** — every
support/challenge cites a `rasa.module.research` finding by reference.

## The seam — the one per-project thing

`.claude/theory-canon.md` names what varies per vertical: the theory root, the
tag taxonomy, whether the formal `structure.md` layer is on, **what counts as
strong standing** (`standing_criteria`, required — drives the one hard-stop),
where evidence comes from, and where a corroborated theory graduates. Ships
placeholder-free with commented per-vertical examples.

## The shape

Toolkit module, `requires.parent_kind: [domain, tenant]`. Pure Element-layer
convention — no kernel engine. Cross-refs to `rasa.module.research` (the evidence
substrate — findings up, predictions down), `rasa.module.notes` (a graduation
target), and `rasa.module.jobs` (a due-theory sweep) are all soft
(present-if-mounted; never in `requires.elements[]`).

## See also

- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the full spec + design record (the boundary,
  the node model, the deferred `/theory` skill, the version + suite plan).
- `content/theory-rules.md` — the installed spine (the discipline).
- `../../module-research/` — the investigation substrate; a theory cites its
  findings as evidence. The boundary is load-bearing: research is where truth is
  looked for; theory is where the patterns it resides in are held.
- `../../domain-proverbs/` — the reference consuming domain (the four additive
  overlays: cadence, rivalries, foundations, evidence-axis).
