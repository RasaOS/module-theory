---
id: {{TH_ID}}
slug: {{THEORY_SLUG}}
type: theory
origin: {{ORIGIN}}          # established | internal | hybrid
origin_ref:                 # established/hybrid: the source/citation; internal: the sparking finding
author:                     # REQUIRED when origin is internal or hybrid
status: proposed            # proposed | developing | corroborated | challenged | refuted | superseded | dormant | archived
created: {{TODAY}}
updated: {{TODAY}}
tags: []
related: []
# --- added by a consuming domain (e.g. rasa.domain.proverbs); inert without it:
# cadence: 90d
# last_tested: {{TODAY}}
---

# {{THEORY_TITLE}}

**Status:** proposed · **Origin:** {{ORIGIN}} · **Stated:** {{TODAY}}

## Statement

<!-- The pattern as currently articulated — one or two paragraphs a reader can
     absorb to know what this theory claims. REWRITTEN as it sharpens; every
     reformulation gets a line in challenges.md. Keep it bounded — if it runs
     long, the theory probably wants splitting into linked theories. -->

_Not yet stated._

## Scope

- **Explains:** <!-- the class of phenomena this pattern covers -->
- **Boundary:** <!-- where it stops applying -->
- **Does NOT claim:** <!-- stated explicitly — the commonest source of a false
     challenge is a reader testing a claim the theory never made -->

## Assessment

<!-- One living paragraph: where this stands against the evidence NOW. Not a
     history (that's challenges.md) — the present verdict, honestly calibrated.
     A thin Assessment with two open predictions beats a fluent one resting on
     nothing. Empty at proposed. -->

_No assessment yet._

## Support & Tension

<!-- Pointers to the research findings that bear on this theory. ZERO first-party
     evidence: cite a rasa.module.research finding by reference; record only the
     bearing (supports / is-in-tension-with) and which P#. Never restate the
     finding's confidence or re-shelve its source. -->

- **Support:** <!-- @research/<topic-slug>/findings.md#F1 — bears on P1 -->
- **Tension:** <!-- @research/<topic-slug>/findings.md#F4 — see C1 -->

## Related theories

<!-- Layer 2 (the topic graph), reused from the substrate. Add [[theory-slug]]
     wikilinks and mirror them in `related:` frontmatter. State the RELATION in
     prose here (rival / shares-an-assumption / specialises) — never as a typed
     frontmatter edge. Under a consuming domain, a live rivalry moves to
     theory/rivalries/<slug>.md with its discriminating test. -->

- <!-- [[other-theory]] — one line on how it relates -->

## Contents

- [`predictions.md`](predictions.md) — the falsifiable surface (`P#`, append-only)
- [`challenges.md`](challenges.md) — anomalies + the theory's response (`C#`, append-only)
<!-- - [`structure.md`](structure.md) — assumptions → derivation → predictions (only when the seam sets formal_structure: on) -->

## Promoted-to

<!-- Filled when a corroborated theory graduates to the project's durable layer
     (a domain content/framework/ chapter, a module.notes decision, canon via a
     task). The challenge ledger travels with it — graduation carries the
     provisionality, never launders it into certainty. -->

_Not yet promoted (status is not `corroborated`)._
