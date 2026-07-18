# `rasa.module.theory` — Specification & Design Record

**Status:** v0.1.0 = the spine + seam + per-theory template + the inherited
house skills. The domain-specific `/theory` skill is **deferred to v0.2.0** (see
Version plan). This is the author-time design record behind the installed spine
(`content/theory-rules.md`).

---

## Why this module exists

Requested directly by the workspace author (2026-07-18) as the **first of a
planned suite** of composable research modules: *"any kind of theory, already
established or internally developed, should be kept in a theory skill and folder
structure to keep on-going track — essentially a theory module."* The stance
behind it: *"we search for truth, we don't assert it, we find the patterns truth
resides in."*

Like `rasa.module.research`, this is **greenfield** (author-requested, built from
scratch), so the extract-after-proof gate — which holds distillations like
`module.tasks` / `module.notes` until a second consumer proves the pattern — does
not apply. It ships a working substrate, not a spec-only shell. The author's
first-build scope was, however, chosen deliberately: **prove the spine before
authoring the driver skill** (see Version plan).

## The boundary — is a theory a separate module?

The decisive design question, settled **yes** after a four-design / three-judge
review pass:

> A research **topic** is bounded by a *question* and owns its investigation. A
> **theory** is bounded by a *stated pattern* — a claim with a falsifiable
> surface that spans **many** topics.

**The operational discriminator:** *does it make falsifiable predictions across
multiple topics? → theory. Is it the evidenced answer to one question? → finding
(stays in research).* When in doubt, a finding until it predicts.

Alternatives considered and rejected:

- **A `type: theory` research topic + a thin overlay** — rejected: a theory's
  append-only prediction/challenge ledgers and its origin×standing axes are a
  genuinely different shape from a topic's log/findings/sources, and folding them
  into a topic would either bloat every topic or smuggle a second node in under a
  research folder.
- **A `rasa.domain.proverbs` overlay** (no module) — rejected: theory tracking is
  reusable substrate, not one domain's discipline. Making it a module lets any
  domain (or a bare tenant) mount it, which is the stated endgame.

## Non-goals (hard boundaries)

- **No first-party evidence.** A theory node holds none — every support/challenge
  cites a `rasa.module.research` finding by reference. Confidence and sources are
  research-owned. If a feature here starts shelving sources or rating confidence,
  it belongs in research.
- **No second link system, no `/xref`.** The substrate's three layers (`@path`,
  `[[slug]]`, `tags:`/`related:`) are sufficient; research's `/xref` traverses
  theory folders on co-mount. This module adds no link syntax and no graph tool.
- **No `log.md`.** The investigation narrative lives in the feeding research
  topics; a theory records how the *pattern* moved, in `challenges.md`.
- **No `true` / `proven` state.** The lifecycle ceiling is `corroborated` —
  standing but provisional. Asserting truth is out of scope by design.
- **No cadence / rivalry / foundations / evidence-axis.** Those are the
  consuming domain's additive overlays (see below), not the module's.

---

## Entity model

Project-owned live corpus + one project-owned seam.

### `theories/<slug>/` (a theory) — three files + one optional, fixed shape

- **`README.md`** — frontmatter (`id`, `slug`, `type`, `origin`, `origin_ref`,
  `author`, `status`, `created`, `updated`, `tags`, `related`) + **Statement** +
  **Scope** (incl. what it does *not* claim) + **Assessment** (living, where it
  stands now) + **Support & Tension** (pointers to research findings) + related
  theories + `Promoted-to`. Statement/Assessment rewritten; reformulations logged.
- **`predictions.md`** — `P#`, the falsifiable surface, each with an outcome and a
  soft link to the testing topic. **Append-only.**
- **`challenges.md`** — `C#`, anomalies / failed predictions / rivals / Statement
  reformulations, each with the theory's response. **Append-only.**
- **`structure.md`** *(optional; `formal_structure: on`)* — `A#` assumptions →
  derivation → `P#` for formal verticals.

### `theories/INDEX.md` — the registry
A plain rollup of theory frontmatter (id · theory · origin · status · tags ·
statement). Frontmatter is the source of truth; the index is regenerable. **No
graph-map block** is written from the theory side.

### `.claude/theory-canon.md` (the seam) — the per-project things
`theory_root`, `tags` (taxonomy), `formal_structure` (on|off), the **required**
`standing_criteria` (drives the one hard-stop, incl. the internal-origin external
-evidence rule), `evidence_source` (local|research), optional `promotion_target`
/ `promotion_criteria`, and which sibling modules are present.

### The two axes
- **`origin`** = where the claims came from: `established | internal | hybrid`.
- **`status`** = the corpus's engagement / standing:
  `proposed → developing → corroborated ⇄ challenged → {refuted|superseded|dormant} → archived`.

Orthogonal: an established theory still enters *your* corpus at `proposed`; an
internal theory cannot reach `corroborated` on coherence alone.

---

## The skill contract

### Deferred to v0.2.0 — `/theory` (the driver)
The single entry point for creating and maintaining theory nodes, deferred so the
spine can be proven first. Intended operations:

- **`new`** — assign `TH-NNN`, scaffold from the template, prompt for `origin`
  (and `author` when internal/hybrid), add an INDEX row.
- **`restate`** — rewrite the Statement; **require** a reformulation line in
  `challenges.md`.
- **`predict`** — append a testable `P#`; **refuse an unfalsifiable one**.
- **`challenge`** — append a `C#` + the theory's response.
- **`support`** — record an evidence pointer (up-seam) without concluding a topic.
- **`supersede`** — directed replacement, with a required reason.
- **`status`** — change standing; **hard-stop** on any move to
  `corroborated`/`refuted`/`superseded` until the seam's `standing_criteria` is
  filled (the one principled refusal). Graduation defers to `/research conclude`
  when research is mounted.

**Style/quality bar:** match the `rasa.module.research` SKILL.md files — a crisp
operation list, honest hard-stop behavior, no invented plumbing.

### Shipped at v0.1.0 — the inherited house skills
`/sync` (smart-pull upstream), `/promote` (smart-push local edits upstream),
`/whoami` (compose the RasaOS identity, SA-025). Generic and byte-identical to
the sibling modules' copies; they make the module standalone-pullable and give it
its own identity before `/theory` exists.

---

## Standalone-pullable, better-with-research (the composability contract)

The module works with **zero** other modules mounted: a theory node is a valid,
readable artifact on its own; support/challenge lines degrade to inline prose.
Mount `rasa.module.research` and the seam wires up — findings flow up as
evidence, predictions flow down as topics, `/xref` traverses theory folders. This
is the pattern the rest of the suite should follow.

## What the consuming domain adds (not built here)

`rasa.domain.proverbs` is the reference consumer. Over this module it layers,
**additively**, the four cross-unit / longitudinal disciplines a single theory
node structurally cannot hold: a re-test **cadence** clock (`cadence:` +
`last_tested:`), **held-open rivalry** (`rivalries/`, no winner named), a
shared-**foundations** registry (`fnd-NNNN`), and a dated **evidence axis**. The
node is engineered so these drop on without reshaping. Strip the domain and every
theory remains a valid `module.theory` node — only those four stop.

## Version plan

- **v0.1.0 (this)** — the spine (`content/theory-rules.md`), the seam
  (`seed/theory-canon.md.template`), the per-theory template
  (`content/theory-template/`), the seeded registry
  (`seed/theories/INDEX.md.template`), and the inherited house skills. `/theory`
  **deferred**. `bin/check-manifest` GREEN; `bin/init` smoke-tested. Local commit
  + tag; push is the author's (workspace rule).
- **v0.2.0** — author the `/theory` skill against a proven spine, dogfooding
  first against a real theory corpus (`rasa.domain.alignment` is an existing
  candidate). Raise the `requires` floor on any research change it depends on.
- **v1.0.0** — the node shape + origin×standing model + seam locked after at
  least two real verticals run the pipeline unchanged (the decisive test: does the
  spine survive a second, divergent consumer without reshaping?).

## Suite roadmap (recorded, not committed)

The module is built **self-contained**. Two future modules are noted as
*considerations only* — neither is a dependency and neither restructures
`rasa.module.research` now:

- **`module.graph`** — extract the three-layer link system + `/xref` into a shared
  module so research, theory, and future units share one graph tool.
- **`module.evidence`** — a shared cross-unit registry (the corpus-wide
  `src-NNNN` / `fnd-NNNN` join) at the module layer.

Both imply reshaping a sibling; both wait for a real second need, per
extract-after-proof.

## First consumers (natural)

- **`rasa.domain.proverbs`** — the reference consumer; requires this module and
  layers the four longitudinal/cross-unit disciplines.
- **`rasa.domain.alignment`** — an existing theory-heavy corpus (CKR physics)
  with formal theories; the richest test of `formal_structure: on` and the
  origin/standing model.
