# CLAUDE.md — `rasa.module.theory`

> **Who you are (SA-025).** `rasa.module.theory` — the RasaOS module for tracking theories (established and internally-developed) as patterns held against evidence, never asserted true. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.

Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `rasa.tenant.rasaos` tenant
contract; does not override them. (Referenced by identity, not filesystem path.)

## What you are when you're in this folder

You are working on **`rasa.module.theory`** — a `module`-kind Element: a portable
theory workspace that tracks **theories** (stated, cross-cutting patterns held
against evidence) as structured folders. Sibling to `rasa.module.research` (the
investigation substrate whose findings a theory cites as evidence) and
`rasa.module.notes` (a graduation target for a corroborated theory).

A `module` (canon Spec §6) is "a focused capability that extends a domain or
orchestrator, mountable into one or more parents." Parents pull it via their own
`requires.elements[]`.

You are working on **the module — the method and machinery — not a theory
corpus.** If you find yourself writing about an actual theory (physics, an
economic model, a historical pattern), stop — that content belongs in a
deployment's `theories/`, never in this Element. The one exception is an
obviously-placeholder example inside a doc.

## The load-bearing ideas

**1. A theory is a separate unit from a research topic.** The discriminator:
*does it make falsifiable predictions across multiple topics? → theory; is it the
evidenced answer to one question? → finding (stays in research).* Don't collapse
the two, and don't reopen the "should this be a topic-type" decision — it was
settled at v0.1.0 (see `BUILD_PLAN.md`).

**2. No `true` state — ever.** The lifecycle ceiling is `corroborated` (standing
but provisional). `origin: established` is provenance, not settledness. The whole
point is to track patterns without letting one harden into asserted truth.

**3. `origin` ⟂ `status`.** Where the claims came from
(`established|internal|hybrid`) is independent of the corpus's engagement
(`proposed…corroborated⇄challenged…`). An established theory still enters at
`proposed`; an `internal` theory cannot reach `corroborated` on coherence alone —
it needs independent external evidence.

**4. Zero first-party evidence.** A theory node cites `rasa.module.research`
findings by reference and holds no confidence ratings or sources of its own. Drop
research and the node still stands. If you start shelving sources or rating
confidence here, that's research's job — stop.

**5. The seam is load-bearing, with one hard-stop.** The per-project things —
theory root, tag taxonomy, `standing_criteria`, `formal_structure`, optional
`promotion_target` — live in project-owned `.claude/theory-canon.md`. Moving a
theory to `corroborated`/`refuted`/`superseded` hard-stops until
`standing_criteria` is filled. Asserting a theory's standing is the one inference
the module won't make on its own.

**6. Append-only ledgers; living README.** `predictions.md` and `challenges.md`
never lose a line (a failed prediction is the record). `README.md`
Statement/Assessment are rewritten — but every reformulation is logged in
`challenges.md`. The file boundary *is* the mutable/immutable enforcement.

**7. The four overlays are the domain's, not ours.** Cadence, held-open rivalry,
the shared-foundations registry, and the dated evidence axis are added by a
consuming domain (`rasa.domain.proverbs`), additively. Don't build them here.

## Current status — v0.1.0 (spine, `/theory` deferred)

Ships the spine (`content/theory-rules.md`), the seam
(`seed/theory-canon.md.template`), the per-theory template
(`content/theory-template/`), the seeded registry
(`seed/theories/INDEX.md.template`), and the inherited house skills (`/sync`,
`/promote`, `/whoami`). The domain-specific **`/theory` skill is deferred to
v0.2.0** — prove the spine first. `bin/check-manifest` GREEN.

## Source of truth

- **Canon** (`rasa.tenant.rasaos` workspace `canon/`) — authoritative. Spec §6
  defines the `module` kind; ELEMENT_CONTRACT.md §7 the install policies.
- **`content/theory-rules.md`** — the installed spine (the discipline).
- **`content/BUILD_PLAN.md`** — the spec + the boundary + the deferred skill
  contract + the version/suite plan.
- **`rasa.json`** — the formal declaration + install manifest.

## Don'ts

- **You are NOT the template, and NOT `module.research`.** If this contract ever
  describes another Element, that's the template-CLAUDE.md drift class — flag it.
- **Don't give a theory first-party evidence.** No `findings.md`, no `sources.md`,
  no confidence ratings here — cite `rasa.module.research`. Soft-reference it;
  never harden it into `requires.elements[]`.
- **Don't add a `true`/`proven` status**, and don't use `origin: established` to
  mean "settled."
- **Don't add a second link system or an `/xref`.** The substrate's three layers
  and its `/xref` do the graph work on co-mount.
- **Don't build cadence / rivalries / foundations / evidence-axis here** — those
  are the consuming domain's additive overlays.
- **Don't let the standing move promote on its own authority.** It hard-stops
  without `standing_criteria`; graduation stages, the human commits.
- **Don't bump `contract_version`.** Stays `1.3.0` — the last LOCKED + published
  contract; authored to v1.4.0 rules, declaring 1.3.0 like the whole fleet.
  Migration is a coordinated `bin/lock-sequence`, never a per-element bump.
- **Don't `bin/init` this Element into itself.** `content/` is the source.
- **Don't push from the Cowork sandbox.** Local commit + tag only; the author
  pushes from their machine (workspace rule).

## How a version bump works

- **Patch** — wording/template fix. **Minor (→0.2.0)** — the `/theory` skill,
  seam hardening after a first consumer, a new optional field. **Major
  (→1.0.0)** — node shape + origin×standing model + seam locked after two real
  verticals run the pipeline unchanged, or a `requires`-floor change that forces
  a research upgrade.

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry, run
`bin/check-manifest`, commit + tag `v<version>`. Update the workspace
`elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2) + a line in
`canon/AUDIT.md`.
