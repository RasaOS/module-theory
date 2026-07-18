# CHANGELOG — `rasa.module.theory`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.0 — 2026-07-18

Initial ship — the **spine + seam + template** for a portable theory workspace
(greenfield, author-requested; the first of a planned suite of composable
research modules). The domain-specific `/theory` skill is **deferred to v0.2.0**
by author choice: prove the spine before authoring the driver.

### The capability

- **Track theories** — stated, cross-cutting patterns held against evidence, both
  already-established third-party theories and internally-developed ones, on one
  `type: theory` node shape. Each theory is a `theories/<slug>/` folder:
  `README.md` (Statement + Scope + Assessment + Support & Tension, rewritten),
  `predictions.md` (`P#`, the falsifiable surface, append-only), `challenges.md`
  (`C#`, anomalies + the theory's response, append-only), and an optional
  seam-gated `structure.md` (`A#` assumptions → derivation → `P#`).

### Design decisions locked

- **A theory is a SEPARATE module**, not a research topic-type. Discriminator:
  *does it make falsifiable predictions across multiple topics?*
- **`origin` (established | internal | hybrid) is orthogonal to `status`.** An
  established theory still enters a corpus at `proposed`; an `internal` theory
  cannot reach `corroborated` on internal coherence alone — it needs independent
  external evidence.
- **No `true`/`proven` state.** Lifecycle:
  `proposed → developing → corroborated ⇄ challenged → {refuted|superseded|dormant} → archived`.
  The ceiling is standing-but-provisional.
- **Zero first-party evidence.** Every support/challenge cites a
  `rasa.module.research` finding by reference; confidence + sources stay
  research-owned. Drop research and every theory node still stands.
- **Coupling to `rasa.module.research` is SOFT** (present-if-mounted; never in
  `requires.elements[]`): findings flow up as evidence, predictions flow down as
  new topics. No new link syntax; research's `/xref` traverses theory folders.
- **The four longitudinal/cross-unit disciplines** (a re-test cadence clock,
  held-open rivalry, a shared-foundations registry, a dated evidence axis) are
  ADDED BY the consuming domain (`rasa.domain.proverbs`), never absorbed here.
- **Formal `structure.md` is optional, seam-gated OFF** by default so informal
  patterns stay low-friction.
- **Self-contained** — a future `module.graph` / `module.evidence` is recorded as
  a future consideration only; this module does not restructure
  `rasa.module.research`.

### Ships

- **Spine** — `content/theory-rules.md` → `.claude/theory-rules.md`
  (file-replace): the theory node, the origin×standing model, the two ledgers,
  the zero-first-party-evidence rule, the soft research↔theory seam, the INDEX
  conventions, and the one `standing_criteria` hard-stop. Distinct filename so it
  never collides with `research-rules.md` on co-mount.
- **Per-theory template** — `content/theory-template/` → `.claude/theory-template/`
  (directory-mirror): `README.md`, `predictions.md`, `challenges.md`, and the
  optional `structure.md`, with `{{TH_ID}}/{{THEORY_SLUG}}/{{THEORY_TITLE}}/{{ORIGIN}}/{{TODAY}}`
  placeholders a future `/theory new` fills.
- **Seam** — `seed/theory-canon.md.template` → `.claude/theory-canon.md`
  (skip-if-exists): theory root + tag taxonomy + `formal_structure` +
  **required** `standing_criteria` + `evidence_source` + optional
  `promotion_target`/`promotion_criteria` + sibling presence. The strong-standing
  move hard-stops until `standing_criteria` is set.
- **Index** — `seed/theories/INDEX.md.template` → `theories/INDEX.md`
  (skip-if-exists): the theory registry (a plain frontmatter rollup; no graph-map
  block from the theory side).
- **Inherited house skills** — `content/skills/{sync,promote,whoami}/SKILL.md` →
  `.claude/skills/` (directory-mirror). The domain-specific `/theory` skill is
  deferred to v0.2.0.
- **Author docs** — `content/README.md` + `content/BUILD_PLAN.md` (opt-in).
- Canon-required files: Apache-2.0 LICENSE, `bin/init`, `bin/check-manifest`,
  SHA-stamped lockfile template, `.gitignore`.

### Notes

- Forked from the `rasa.module.research` house pattern (spine + seam + template +
  house skills); the `/xref`/`/link`/`/research` topic skills were not carried —
  theory reuses research's link machinery by reference and adds none of its own.
- Soft cross-references to `rasa.module.research` (evidence substrate),
  `rasa.module.notes` (graduation target), and `rasa.module.jobs` (a due-theory
  sweep). None hardened into `requires.elements[]`.
- `bin/check-manifest` GREEN. Built locally; not yet pushed. Target repo:
  `RasaOS/module-theory`.
