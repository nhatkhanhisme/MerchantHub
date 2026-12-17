# Handoff: PRD proposals

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-15 |
| Branch | `docs/prd` (stacked on `chore/agent-infra`, not pushed) |
| From → to | Claude → Codex |
| Role requested | Reviewer |
| Status snapshot | [status.md](../status.md) |

## Objective
Planner task: propose PRD §3–§7 from the scope decisions in §5 and principle 2, check the scope against constraints C1–C2, then apply Khanh's payment decisions of 2026-12-15.

## Done
- Personas (§3), journeys J1–J5 (§4), priority per §5 row, Must/Should/Could rule, qualitative scope-fit check (§6), metrics M1–M3 (§7). (`85202bb`, `1f2e5d6`)
- Payment decision applied: new §5 row, COD and sandbox online payment both Must `[Decided]`; platform admin row moved to Could `[Decided]`. J3 checkout and J4 lifecycle updated; M1 gained a payment-race test. (`1f2e5d6`)
- Payment open question removed; the Open questions lead-in split into Answered, Open (ADR) and Open (Khanh). Five questions stay open: audit, first staff access, staff roles, customer identity across orders, suspended workspace. (`1f2e5d6`)
- Glossary: added Cart, Product, Cash on delivery (COD), Online payment, Payment provider. (`85202bb`, `1f2e5d6`)
- Effort figures removed from the PRD, status and this handoff, per `AGENTS.md` §4 (`e367c21`). `85202bb` still carries them in its history; the net diff has none.

## Files changed
- `docs/01-product/PRD.md`: §2 metric links, §3–§7, Open questions, one Review resolution updated.
- `docs/00-foundation/glossary.md`: five terms added.
- `docs/07-progress/status.md`: waiting-on-Khanh and next action.

## Verification
- Docs: no verification command exists. Not run. Links and structure checked by reading only.
- A grep of the PRD, glossary and status for hour figures found none. `[Fact]`

## Decisions
- Payment (COD and sandbox online payment, both Must) and platform admin to Could: recorded in PRD §5 and Open questions, `[Decided]` by Khanh, 2026-12-15.
- Everything else in §3–§7 is a `[Proposal]` awaiting Khanh.

## Next
- Run `cross-review` on `a3859ee..HEAD` (base `a3859ee`) (PRD: Full gate; glossary: Light).
- **Payments/money is a human-review area** (`AGENTS.md` §4). Give the payment row, J3/J4 payment wording, the payment-race part of M1 and the payment terms in the glossary to Khanh's review, not only the agent review.
- Check: tags correct; no `[Decided]` text reworded; the §6 rule applied to every §5 row; fit check still honest now that payment is Must (little room is left; figures are not in the docs, ask Khanh); metrics measurable; new open questions are real gaps; glossary terms are all used by the PRD; no payment mechanics leak into the PRD (provider choice and hold rules belong to the ADR and spec).
- Findings go in the PRD's Review section, labelled by reviewer.
- Out of scope: committing, answering open questions, ADRs, SRS.

## Open items
- Fit with payment as Must leaves little room; the figures were reported to Khanh in chat only. `[Fact]`
- Order history is not tagged `[Decided]` in §5 but is named in the vision (§1); the cut-order list treats it as Khanh-only. `[Fact]`
- The effort guesses behind the fit check have no measured basis. `[Assumption]`

## Cautions for the next session
- Do not answer the open questions or edit `[Decided]` text.
- `docs/prd` still carries the unmerged `chore/agent-infra` commits; use the range above, not `develop...HEAD`.
- Do not write effort estimates into docs or commit messages (`AGENTS.md` §4).
