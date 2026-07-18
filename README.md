# Rasa · Module · Theory

**Canonical name:** `rasa.module.theory`
**Repo / folder:** `module-theory`
**Kind:** `module` (canon Spec §6)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (spine + seam + template + house skills; `/theory` skill deferred to v0.2.0)
**Status:** Built locally; not yet pushed. Target: `RasaOS/module-theory`.

## What this is

A portable **theory workspace**, mountable into any domain or orchestrator.
Where [`rasa.module.research`](../module-research/) tracks **investigations**
(topics), this tracks **theories** — stated, cross-cutting patterns held against
evidence: both already-established third-party theories and internally-developed
ones, on one node shape.

Its stance, compiled into the lifecycle: **it tracks the patterns truth resides
in, and never asserts a theory is true.** There is no `true` state; the ceiling
is *corroborated — standing but provisional*.

## The theory node

Each theory is a folder with a fixed shape:

```
theories/
  INDEX.md                    # the registry (a rollup of frontmatter)
  <theory-slug>/
    README.md                 # frontmatter + Statement + Scope + Assessment + Support & Tension
    predictions.md            # P# — the falsifiable surface (append-only)
    challenges.md             # C# — anomalies + the theory's response (append-only)
    structure.md              # optional: A# assumptions → derivation → P# (seam-gated off)
```

Two orthogonal axes carry a theory's state:

- **`origin`** — `established | internal | hybrid`: where the claims came from.
  An `internal` theory cannot reach `corroborated` on coherence alone; it needs
  independent external evidence.
- **`status`** — the standing lifecycle:
  `proposed → developing → corroborated ⇄ challenged → {refuted | superseded | dormant} → archived`.

## Zero first-party evidence (the iron rule)

A theory node holds **no evidence of its own**. Every support/challenge cites a
`rasa.module.research` finding by reference (`[[topic]]#F3`); the theory records
only the *bearing*, never the confidence or the source. Drop research and every
theory node still stands — only the finding-join goes quiet.

## The research ↔ theory seam (soft, bidirectional)

- **Evidence up** — a research finding instantiates or challenges a prediction.
- **Prediction down** — an untested `P#` becomes the driving question of a new
  research topic.

Coupling is soft (present-if-mounted; never in `requires.elements[]`). No new
link syntax — the substrate's `@path` / `[[slug]]` / `tags:` layers, and its
`/xref`, do the work on co-mount.

## The seam (the one per-project thing)

Where theories live, the tag taxonomy, **what counts as strong standing**
(`standing_criteria`, the one required field), whether the formal `structure.md`
layer is on, and where a corroborated theory graduates are project-owned, in
`.claude/theory-canon.md` (seeded skip-if-exists). Moving a theory to
`corroborated` / `refuted` / `superseded` hard-stops until `standing_criteria` is
filled — asserting a theory's standing is the one inference the module refuses to
make on its own.

## What a consuming domain adds

`rasa.domain.proverbs` requires this module and layers four longitudinal /
cross-unit disciplines **additively** on top: a re-test **cadence** clock,
**held-open rivalry** (no winner named), a shared-**foundations** registry, and a
dated **evidence axis**. None are built into the module; strip the domain and
every theory node stays intact.

## Skills

| Skill | Ships | Does |
|---|---|---|
| `/sync`, `/promote`, `/whoami` | v0.1.0 | inherited house skills (upstream sync + RasaOS identity) |
| `/theory` | **v0.2.0** | create/maintain theory nodes — `new`, `restate`, `predict`, `challenge`, `support`, `supersede`, `status` (deferred; prove the spine first) |

## Install

`bin/init [target-dir]` reads `rasa.json` and applies each `element.files[]` /
`seed.files[]` entry by its declared policy (no hardcoded file list). Installs
the spine + theory template + skills into `.claude/`, seeds the seam + index +
lockfile.

## See also

- `content/theory-rules.md` — the installed spine (the discipline).
- `content/BUILD_PLAN.md` — the full spec + design record.
- `../module-research/` — the investigation substrate; theories cite its findings
  as evidence (the designed hand-off, a *soft* dependency).
- `../domain-proverbs/` — the reference consuming domain (the four overlays).
- `../REGISTRY.md` — the live workspace snapshot.
