# Theory Rules

The portable theory-tracking discipline that `rasa.module.theory` installs at
`.claude/theory-rules.md`. It covers the one thing the module exists to do —
**track theories**: stated, cross-cutting patterns held against evidence, both
already-established and internally-developed — plus the origin model, the
epistemic-standing lifecycle, the two append-only ledgers, and the boundary
against the research substrate it sits beside. **Read this file when opening a
theory, restating one, recording a prediction or a challenge, deciding a
theory's standing, or asking whether something is a theory at all.**

This file is **Element-owned** — it refreshes on upgrade. It deliberately does
**not** decide the things that vary per project:

- **Where theories live, the tag taxonomy, what counts as strong standing, and
  where a corroborated theory graduates** (the vertical's evidence bar + the
  promotion target).

That lives in the project-owned **`.claude/theory-canon.md`** (the theory
analogue of the research module's `research-canon.md`). This file references the
seam; it hardcodes none of it. The one **standing** move — promoting a theory to
`corroborated`, `refuted`, or `superseded` — **hard-stops** if the seam's
`standing_criteria` is unfilled. Asserting a theory's standing is the one
inference this module refuses to make on its own authority.

---

## The one idea, first: we track the patterns truth resides in — we never assert one is true

A theory here is a **candidate pattern**, held against a moving body of
evidence, with its predictions tracked and its challenges kept. The lifecycle
has **no `true` state** and no `proven` state — the ceiling is *standing but
provisional*. An internally-developed theory can never reach that ceiling on its
own internal coherence; it needs independent external evidence. This is not
humility for its own sake: a corpus that lets a theory harden into asserted
truth loses the ability to notice when the evidence has moved out from under it.

---

## The model in one screen

A **theory** is bounded by a *stated pattern* — a claim with a falsifiable
surface that spans **many** topics. A research **topic** (in
`rasa.module.research`) is bounded by a *question* and owns its investigation.
The module gives each theory a **folder with a standard shape**, keeps them all
in an **index**, and couples them — softly — to the research topics that supply
their evidence.

```
   THE THEORY NODE                          THE COUPLING (soft, bidirectional)
   ──────────────                           ─────────────────────────────────
   theories/<slug>/                         evidence UP:
     README.md   (Statement/Scope/            a research finding instantiates or
                  Assessment + frontmatter)   challenges a prediction — cited by
     predictions.md (P#, append-only)         reference, never restated here
     challenges.md  (C#, append-only)       prediction DOWN:
     structure.md   (optional, seam-gated)    an untested P# becomes the driving
   theories/INDEX.md (the registry)           question of a new research topic

   origin: established | internal | hybrid   ← where the claims came from
   status: proposed … corroborated ⇄ challenged … (no 'true' state)
```

---

## What a theory is — and is not a research topic

**The discriminator:** *does it make falsifiable predictions across multiple
topics? → theory. Is it the evidenced answer to one question? → finding (it
stays in research).* When in doubt, it is a **finding until it predicts.**

- A **research topic** accumulates a log, findings, sources, and open questions
  about **one** line of investigation. Its unit is *an investigation*.
- A **theory** is the cross-cutting **pattern** that findings across many topics
  either instantiate or challenge. Its unit is *a stated pattern held against
  evidence*.

Do not open a theory for every finding. A theory earns its own node only when it
says something testable that reaches beyond the topic it was first noticed in.
Err toward **fewer, larger theories** — a swarm of thin theories defeats the
index and the whole point (a pattern that spans nothing is a finding).

## The theory node

A theory is a folder under the project's theory root (default `theories/`,
overridable in the seam). **One node type**: kind is the `type: theory`
frontmatter field, never a folder. An established third-party theory and your
own half-formed pattern are the **same shape** — only `origin` and `status`
differ. This is deliberate: forcing "established vs mine" into the directory
tree would fix at creation time a distinction that is better carried in two
lines of frontmatter and read off at a glance.

The folder name is the **theory slug**: lowercase, hyphenated, stable, unique.
The slug is the theory's identity — it is what `[[wikilinks]]` and `@path`
references point at, so **renaming a slug is a breaking change** (fix the
back-references, or leave a redirect stub). Pick it carefully once.

### The files — three base, one optional

| File | What it holds | Mutability |
|---|---|---|
| **`README.md`** | Frontmatter + **Statement** (the pattern as currently articulated) + **Scope** (what it explains, its boundary, and *what it does not claim*) + **Assessment** (one living paragraph: where it stands against the evidence *now*) + **Support & Tension** (pointers to the research findings that bear on it) + related theories + `Promoted-to:` | Statement/Assessment are **rewritten** — *provided every reformulation is logged in `challenges.md`* |
| **`predictions.md`** | `P#` — the theory's testable entailments (its falsifiable surface), each with an outcome (`untested` / `borne-out` / `failed`) and a soft link to the topic that tests it | **Append-only** — never delete a prediction; mark its outcome |
| **`challenges.md`** | `C#` — anomalies, failed predictions, refuting findings, a rival fitting better — **each with the theory's response** (accommodated / reformulated / weakened / unresolved-tension) | **Append-only** — the theory's memory of how it moved |
| **`structure.md`** *(optional; seam-gated)* | The formal scaffold for formal verticals: `A#` assumptions → derivation → `P#`, each `P#` naming the `A#` it derives from. Shipped only when the seam sets `formal_structure: on` | Living prose; ids append-only |

Why the two ledgers are **structurally separate** from the rewritten README:
deleting a failed prediction, or quietly rewording the Statement out from under
a challenge, would be *asserting truth by omission* — the exact thing this
module refuses. The file boundary **is** the enforcement of the
rewritten-vs-append-only split. The current picture (README) stays bounded and
readable no matter how long the theory is tracked; the record (the ledgers)
grows monotonically and is never compacted.

There is deliberately **no `log.md`**. The investigation narrative behind a
theory lives in its feeding research topics; a theory node records how the
*pattern* moved (in `challenges.md`), not what the researcher did day to day.

### Frontmatter

```yaml
---
id: TH-004                       # TH-NNN, corpus-unique; the highest + 1
slug: some-pattern               # IDENTITY — stable, unique, the [[link]] target
type: theory                     # the single node type
origin: internal                 # established | internal | hybrid   ← provenance
origin_ref: "[[some-topic]] F2"  # established/hybrid: the source/citation;
                                 # internal: the finding that sparked it
author: "(name)"                 # REQUIRED when origin is internal or hybrid
status: challenged               # see the lifecycle below (no 'true' state)
created: 2026-07-18
updated: 2026-07-18              # bumped when the FORMULATION or standing moves
tags: [tag-a, tag-b]             # from the seam taxonomy only (shared with
                                 #   research on co-mount)
related: [other-slug]            # FLAT, UNTYPED — mirrors the [[...]] in prose
# --- added by a consuming domain (e.g. rasa.domain.proverbs); inert without it:
# cadence: 90d
# last_tested: 2026-07-18
---
```

Only three fields are net-new versus a research topic: **`origin`,
`origin_ref`, `author`**. Everything else mirrors the substrate's names
one-for-one — reuse the substrate's vocabulary, coin only where it is silent.
`related:` is **flat and untyped** on purpose: a typed edge (`rivals`,
`extends`) is an unsourced claim smuggled into frontmatter — state the relation
in prose in the Statement, where it can be qualified and cited.

## Origin — established, internal, hybrid (first-class, orthogonal to standing)

`origin` records **where the claims came from**; `status` records **your
corpus's engagement with them**. They are independent axes. A textbook-solid
established theory still *enters your corpus at `proposed`* — your corpus has not
yet engaged it — and can sit at `challenged` the day you find an anomaly it does
not cover. Provenance discipline differs by origin:

| | `established` | `internal` | `hybrid` |
|---|---|---|---|
| Claims come from | published third-party work | in-house, novel | inherited base + novel additions |
| `author` | none | **required** | **required** |
| Provenance discipline | every claim cites a source | author named + the development trail in `challenges.md` + internal consistency | mixed; each `A#`/`P#` marks `[origin: inherited]` vs `[origin: novel]` |
| Standing ceiling | the vertical's ordinary evidence bar (seam) | **cannot reach `corroborated` on internal coherence alone — requires independent external evidence** | inherited parts inherit; novel parts face the internal bar |

The internal-theory rule **is** the stance made concrete: an
internally-developed theory is held as a candidate pattern, its predictions
tracked, and it is **never self-promoted on its own coherence**. Coherence is
necessary and nowhere near sufficient.

## The lifecycle — epistemic standing

A theory carries a `status:` in its `README.md` frontmatter. It is a different
axis from a research topic's investigation status: it describes **standing
against evidence**, not activity.

```
proposed → developing → corroborated ⇄ challenged → { refuted | superseded | dormant } → archived
```

| Status | Meaning |
|---|---|
| **`proposed`** | Stated, not yet developed or tested. |
| **`developing`** | Actively formulated — predictions derived, evidence gathered via research topics. |
| **`corroborated`** | Predictions have held; no live challenge. **Standing but provisional — never "proven."** The ceiling. |
| **`challenged`** | A live challenge is open (a failed prediction, refuting evidence, or a rival fitting better). Reciprocal with `corroborated`. |
| **`refuted`** | A prediction failed decisively. **Kept and marked**, not deleted; may later be superseded. |
| **`superseded`** | Replaced by a successor (`Superseded-by:` here, `supersedes:` on the successor) — a *directed* replacement. |
| **`dormant`** | Parked; carries a one-line "what would revive it." |
| **`archived`** | Set aside. **Never deleted; ids never recycled.** |

There is deliberately **no `true` / `confirmed` / `proven` state**. That absence
is the philosophy, not an omission. `origin: established` is provenance, never a
status — do not use "established" to mean "settled." Status lives in **exactly
two places that must agree**: the theory's frontmatter and its row in
`theories/INDEX.md`. Nothing else records it, so they cannot drift.

## The two ledgers

### `predictions.md` — the falsifiable surface (append-only)

The predictions are what make the pattern a theory rather than an assertion.
Each `P#` is a testable entailment. **Never delete a prediction** — a prediction
that failed is the most informative line in the file. Mark its outcome; the
failure travels with the theory forever.

```markdown
## P1 — <one-line testable entailment>
- **Outcome:** untested | borne-out | failed
- **Tested by:** [[topic-slug]] · @research/<slug>/findings.md#F3   (soft link)
- **Note:** <what a borne-out / failed result would mean>
```

Refuse to record an **unfalsifiable** "prediction" — if no observation could
count against it, it is part of the Statement or the Scope, not a prediction.

### `challenges.md` — the theory's memory (append-only)

Every anomaly, refuting finding, rival-fits-better, **and every reformulation of
the Statement** goes here, dated, each with the theory's **response**. This is
what makes a diff possible months later: the README tells you what is believed
now; `challenges.md` tells you how the belief moved and why.

```markdown
## C1 (2026-07-18) — <the challenge, one line>
- **Source:** @research/<slug>/findings.md#F4   (the finding that raised it)
- **Bears on:** P2
- **Response:** accommodated | reformulated | weakened | unresolved-tension
- **Detail:** <what was done, or why it is held open>
```

A challenge that resolves does not get erased — it gets a follow-up line. An
unresolved tension is held **open**, exactly as `rasa.domain.proverbs` holds a
contested claim open: resolving a live tension by quietly rewording the Statement
to dodge it is the single most damaging thing that can be done here.

### `structure.md` — the optional formal scaffold

Only present when the seam sets `formal_structure: on` (formal verticals —
physics, mathematics, formal economics). It records `A#` assumptions, the
derivation, and which `A#` each `P#` follows from, so a refuted `P#` can be
traced back to the assumption that must give. Off by default: an informal
pattern (a geographic regularity, a historical tendency) should not be forced to
carry an axiom set it does not have.

## Zero first-party evidence — the iron rule

A theory node **holds no evidence of its own.** Every Support/Tension pointer in
the README and every `C#` in `challenges.md` **cites a research finding by
reference** (`@research/<slug>/findings.md#F3`, optionally ` · [[topic]]` for the
graph edge). The theory
records only the **bearing** — supports or challenges, and which `P#` — and
**never** restates the finding's `**Confidence:**`, re-shelves its source, or
copies its text. Confidence and sources are `rasa.module.research`'s to own.

The payoff: drop `rasa.module.research` from the deployment and **every theory
node remains a valid, readable artifact** — only the finding-join goes quiet,
degrading to inline prose. The overlay must never make the substrate it cites
unreadable without it.

## The research ↔ theory seam (soft, bidirectional)

Coupling to `rasa.module.research` is **soft** — present-if-mounted, and
**never** hardened into `requires.elements[]`. Cross-references use the
substrate's three link layers **verbatim** (`@path`, `[[slug]]`,
`tags:`/`related:`); this module adds **no new link syntax** and ships **no
`/xref`** — when research is mounted, its `/xref` traverses theory folders for
free.

- **Evidence up.** A research finding *instantiates or challenges* a prediction.
  Record it as a Support/Tension pointer or a `C#`, citing
  `@research/<slug>/findings.md#F#`. If a
  vertical sets `research-canon.md`'s `promotion_target` at a theory node,
  `/research conclude` reuses the research machinery to stage the evidence line —
  **no graduation logic is rebuilt here.**
- **Prediction down.** An untested `P#` becomes the driving question of a *new*
  research topic via `/research new` (human-run). Theory is a **source of
  research questions**; it never creates topics itself.

**Two-seam reconciliation (know this on co-mount).** The loop only fully wires
when `research-canon`'s `promotion_target` points at a theory node, `theory-canon`
points prediction-handling at research, and both share **one** taxonomy. Keep a
single tag taxonomy across the two seams; do not maintain two.

## Standing & graduation via the seam

Two seam-gated moves, one of them hard-stopped:

1. **Setting strong standing.** Moving a theory to `corroborated`, `refuted`, or
   `superseded` **hard-stops** until the seam's `standing_criteria` defines the
   vertical's bar (including the internal-origin external-evidence rule). This is
   the module's one principled refusal.
2. **Graduation (optional).** When a theory is `corroborated`, its pattern may
   **graduate** into the project's durable layer — a domain `content/framework/`
   chapter, a `rasa.module.notes` decision, or (in this workspace) canon via a
   task. Where it lands is the seam's `promotion_target`; it is **optional** and
   defers to `/research conclude` when research is mounted. Graduation **carries
   the provisionality with it**: what lands is "best current pattern,
   corroborated, with these open predictions and challenges" — the challenge
   ledger travels along; nothing is laundered into certainty.

Promotion is **staged for the human to ratify**, never auto-committed. Note the
target back in the theory (`Promoted-to:` in `README.md`) so the chain from
pattern → evidence → durable-artifact stays traversable.

## The boundary against the siblings — read before reaching for the wrong tool

Three RasaOS primitives touch "what do we believe." Conflating them is the
failure mode:

- **`rasa.module.theory` (this module)** = a **stated pattern held against
  evidence** — a cross-cutting claim with a falsifiable surface, tracked with
  predictions and challenges, standing kept provisional. Its unit is *a theory*.
  It answers "**what pattern do we think holds, what does it predict, and how has
  it fared?**"
- **`rasa.module.research`** = an **ongoing structured investigation** — a folder
  per topic with a log, findings, sources, open questions. Its unit is *a topic
  under investigation*. A finding **feeds a theory as evidence**; that is the
  designed hand-off, not an overlap. Research is where truth is looked for;
  theory is where the patterns it resides in are held.
- **`rasa.module.notes`** = **ordered, ratified decisions** — institutional
  memory ("why did we decide X"). A corroborated theory may **graduate into** a
  notes decision.

Rule of thumb:

- A cross-cutting pattern that predicts, and could be wrong → **theory** (here).
- An open question you are actively investigating, with sources and a log →
  **`/research`**.
- A ruling you will cite later to stop an argument → **`module.notes` `/decide`**.

If you find yourself giving a theory its own findings, sources shelf, or activity
log **here**, stop — that is `rasa.module.research`'s job, and the theory should
cite it, not copy it.

## What a consuming domain adds — NOT built here

A domain that requires this module layers longitudinal and cross-unit discipline
**on top**, additively. These are **not** part of the module — the node is
engineered so they drop on without reshaping, and the module never absorbs them
(`rasa.domain.proverbs` is the reference consumer):

| Discipline | Added by the domain, over this module |
|---|---|
| A **re-test clock** | `cadence:` + `last_tested:` frontmatter; a theory is *due* for re-test when `last_tested + cadence < today`; a no-change re-test is recorded, not skipped |
| **Held-open rivalry** | a `rivalries/` register holding competing theories side-by-side with the *discriminating test*, **no winner named** — where this module's `superseded`/`refuted` force a winner, the domain suspends judgement |
| A **shared-foundations registry** | a corpus-wide `fnd-NNNN` registry of assumptions/lemmas many theories rest on — "what collapses if this foundation is refuted?" |
| A **dated evidence axis** | a timeline of experiments/observations bearing on N theories, owned by none |

If a deployment wants these, it mounts a domain that provides them. Do not build
them into the module.

## Conventions (mandatory)

- **Slugs are identity.** Lowercase-hyphenated, stable, unique. Renaming breaks
  `[[links]]` and `@paths` — fix back-references or leave a redirect.
- **Status in two places, always agreeing** — theory frontmatter + `INDEX.md`
  row. Frontmatter is the source; the index is the rollup.
- **No `true` state, ever.** The ceiling is `corroborated` — standing but
  provisional. `origin: established` is provenance, not settledness.
- **Predictions and challenges are append-only.** Never delete a `P#` or a `C#`;
  a failed prediction and a raised anomaly are the record. The README is living;
  the ledgers are not.
- **No claim without a bearing.** A Support/Tension line or a `C#` cites a
  research finding (or inline evidence when research is absent). A pattern with
  no evidence and no prediction is a note, not a theory.
- **Contested / rival patterns stay open.** Do not resolve a live tension by
  rewording the Statement to dodge it; log it, hold it, or reformulate *and log
  the reformulation*.
- **Internal theories need external evidence to stand.** Coherence never
  promotes an `internal`-origin theory to `corroborated`.
- **Dates absolute** (`2026-07-18`), never relative.
- **Never delete a theory — archive it.** `status: archived`; ids never
  recycled. Dead patterns are findings too ("we thought X held; it doesn't,
  because…").
- **Standing is ratified.** The strong-standing move hard-stops on
  `standing_criteria`; graduation stages, the human commits.

## Soft cross-references to sibling modules (degrade gracefully)

Present-if-mounted; never hardened into `requires.elements[]`:

- **`rasa.module.research`** — the evidence substrate. Findings feed theories
  (up); untested predictions spawn topics (down). Its `/xref` traverses theory
  folders when mounted.
- **`rasa.module.notes`** — a graduation target for a corroborated theory
  ("so we now hold X").
- **`rasa.module.jobs`** — a scheduled "review due / stale theories" sweep is a
  natural `job.toml` when jobs is mounted (and when a domain has added the
  `cadence:` clock).
- A future **`module.graph`** (shared `/xref`) / **`module.evidence`** (shared
  cross-unit registry) are recorded as *future considerations only* — this module
  does not depend on them and does not restructure `rasa.module.research`.
