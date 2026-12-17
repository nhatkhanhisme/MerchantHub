# Handoff: v2 rules review

| Field | Value |
|---|---|
| Class | Living (see `docs/README.md` §2) |
| Date | 2026-12-16 |
| Branch | `docs/prd` (stacked on `chore/agent-infra`; not pushed per prior status, remote state not checked) |
| From → to | Claude (Planner) → Codex (Reviewer, read-only), on the local Draft commit `docs: align v2 ADR and review gates` |
| Role requested | Reviewer |
| Status snapshot | [status.md](../status.md) |

## Objective
Preserve in git the chat review of the v2 rule set (`AGENTS.md`, `docs/README.md` v2, `docs/06-engineering/agent-collaboration.md`, templates), which has no Review section (`docs/README.md` §2). This note records findings and resolutions only. It records no approval, and it gives the Draft v2 rules no force: v1 (Approved 2026-12-13) stays in effect until Khanh approves v2 through its gate.

## Done
- Round 1, Codex (cross-review, chat), review base `fac3eb6`: 3 Important, 3 Minor (6 findings). All six verified and fixed; none pushed back. Resolutions are in the Round 1 table below.
- Round 2, Codex (diff re-review of the uncommitted tree, chat): 2 Important, 1 Minor (3 findings). All three verified and fixed; none pushed back. Resolutions are in the Round 2 table below.
- Round 3, Codex (Full-gate review of the committed range `fac3eb6..b7d3df2`): not ready, 1 Important. Verified and fixed in the address-review commit; resolution in the Round 3 table below.
- Round 4, Codex (re-review of the committed range `b7d3df2..ed9e284`): 0 Critical, 0 Important, 1 Minor. Verified and fixed in the commit `docs: address v2 rules re-review`; resolution in the Round 4 table below.
- Khanh authorised local commits only ("Commit local. Không push"): the Draft commit `docs: align v2 ADR and review gates`, then the address-review commits `docs: address v2 rules review` (`ed9e284`) and `docs: address v2 rules re-review`. Nothing is pushed or merged.

## Review record
Round 1: Codex (cross-review), 2026-12-16.
| Severity | Finding | Resolution |
|---|---|---|
| Important | ADR "Proposed" was treated as In Review, so an ADR could skip the committed-Draft and agent-review steps of the Full gate. | Fixed. `docs/README.md` §2: Proposed is the ADR's Draft state; commit, agent review on that commit, findings in the ADR's Review section, then Khanh. `AGENTS.md` §4 Gates also forbids moving an ADR past Proposed. |
| Important | Revising an Approved Full-gate document could skip Draft and the agent review. | Fixed. `docs/README.md` §2: the revision returns to Draft, is committed, gets the agent review, then moves to In Review. Light: back to Draft. |
| Important | Plan review findings on ADRs had no owner: `AGENTS.md` and `docs/README.md` put them all in the plan's Review section. | Fixed. Findings go in the Review section of the document they concern (plan or ADR); the plan links its ADRs. Changed in `AGENTS.md` §7, `docs/README.md` §2 and §8, `agent-collaboration.md` §6. |
| Minor | ADR numbering undefined for the first ADR and for the registry. | Fixed. `docs/README.md` §6: first is `ADR-0001`, next is highest + 1, no registry; planning labels are not IDs. ADR template comment matches. |
| Minor | Reviewer placeholders in the templates named a skill, not the agent and date. | Fixed. `adr`, `feature-spec`, `plan`, `prd`, `srs` templates use `<agent> (<skill>), <date>`. |
| Minor | The status template had no Review base field. | Fixed. `docs/_templates/status.md` adds a Review base line. |

Round 2: Codex (diff re-review of the uncommitted tree), 2026-12-16.
| Severity | Finding | Resolution |
|---|---|---|
| Important | `docs/README.md:35` said findings go in the approval commit body only. They would be lost before approval, and on a squash merge, against `AGENTS.md` §10. | Verified: true. Fixed in `docs/README.md` §2: the writer records findings and resolutions in a handoff linked from `status.md` before Khanh is asked to approve. The approval commit may cite it but is not the only record. |
| Important | `status.md:35` asked Khanh to approve after a review of an uncommitted diff. The Full gate in v1 (Approved) requires: Draft commit, review of the committed range, In Review, then Khanh. | Verified: true. Fixed in `status.md`: the uncommitted re-review is not the Full-gate review. After Khanh approved the commit (local only; it was then committed), Codex reviewed the committed range; only then does Khanh decide. v2 stays Draft. No gate exception is requested. |
| Minor | `status.md:35` Light-gate list omitted the `adr`, `feature-spec`, `plan`, `prd` and `srs` templates. | Verified: true. It also wrongly named the handoff template, which this diff does not change. Fixed: the list is `adr`, `feature-spec`, `plan`, `prd`, `srs`, `status`; the Light gate waits for Khanh. |

Round 3: Codex (Full-gate review of the committed range `fac3eb6..b7d3df2`), 2026-12-16. Verdict: not ready. 0 Critical, 1 Important, 0 Minor.
| Severity | Finding | Resolution |
|---|---|---|
| Important | `status.md:35` and handoff line 54 omit `CLAUDE.md` v2 from the list awaiting Khanh's approval, although it is Draft and Full gate; it is only unchanged in this diff. | Verified: true. `CLAUDE.md` is Draft v2 and absent from `git diff --stat fac3eb6..b7d3df2` (committed earlier), and neither list named it. The handoff line 54 also said it "is not changed here", which read as out of scope. Fixed in `status.md` (Waiting on Khanh, Review base, Next action) and in Next below: `CLAUDE.md` v2 is in the Full-gate approval set with `AGENTS.md` and `docs/README.md`, unchanged in the reviewed range but within the scope of the v2 approval. No rule text changed; `CLAUDE.md` not edited. |

Round 4: Codex (re-review of the committed range `b7d3df2..ed9e284`), 2026-12-16. 0 Critical, 0 Important, 1 Minor.
| Severity | Finding | Resolution |
|---|---|---|
| Minor | Handoff line 59 (Next) kept the old instruction to review `fac3eb6..HEAD` as "one local Draft commit", which contradicts the current Next (`b7d3df2..HEAD`). | Verified: true. Fixed in Next below: the old instruction is now Round 3 history with the fixed range `fac3eb6..b7d3df2`; the live next step is the scoped re-review. Also checked, as asked: (a) the Round 2 resolution said "After Khanh approves the commit", which is stale because Khanh authorised the local commit; reworded to past tense, decision unchanged. (b) The Open item "`CLAUDE.md` v2 not checked" is stale because Codex read `CLAUDE.md` in the committed review (Round 3) and raised no finding on it; reworded. No rule text, ADR or approval state changed. |

Round 5: Codex (scoped re-review of the committed range `ed9e284..55736fa`), 2026-12-16. Verdict: Ready. 0 Critical, 0 Important, 0 Minor. No findings, so nothing to resolve. `CLAUDE.md` v2 is unchanged in this fix range but was read in the review and is in the Full-gate set. On this verdict the Planner moved the three Full-gate documents (`AGENTS.md`, `CLAUDE.md` v2, `docs/README.md` v2) from Draft to In Review. Light-gate documents (`agent-collaboration.md`, templates) stay Draft.

## Files changed
- `AGENTS.md`, `docs/README.md`, `docs/06-engineering/agent-collaboration.md`: v2 rule changes from round 1; `docs/README.md` §2 rule-document paragraph changed in round 2.
- `docs/_templates/{adr,feature-spec,plan,prd,srs,status}.md`: round 1 template fixes.
- `docs/07-progress/status.md`: review base, owner, waiting-on-Khanh and latest handoff.
- This new handoff.
- Unchanged: PRD, glossary, ADRs, `CLAUDE.md`, the handoff template, earlier handoffs.

## Verification
- Docs only: no project verification command exists. Application tests not run because no code changed.
- `git diff --check`: no output, exit 0, run after the final `status.md` and handoff edits. The new handoff file is untracked, so this check covers the ten tracked files; the handoff is checked by the staged-diff check before commit.

## Decisions
None recorded here. Gate rules live in `docs/README.md` §2. Approval of the v2 rule set is Khanh's and is not yet given.

## Next
- History, Round 3: Codex reviewed the fixed range `fac3eb6..b7d3df2` (the Draft commit `docs: align v2 ADR and review gates`): not ready, 1 Important, fixed in `docs: address v2 rules review` (`ed9e284`).
- History, Round 4: Codex re-reviewed `b7d3df2..ed9e284`: 1 Minor, fixed in `docs: address v2 rules re-review` (this note and `status.md` only).
- History, Round 5: Codex re-reviewed `ed9e284..55736fa`: Ready, no findings. The three Full-gate documents are now In Review.
- Next step is Khanh's: approve or ask for changes, before F1. Khanh approves or amends: `AGENTS.md`, `docs/README.md` and `CLAUDE.md` v2 (Full gate, all In Review; `CLAUDE.md` is unchanged in the reviewed range but within the v2 approval scope); `agent-collaboration.md` and the six templates (Light gate).
- Out of scope: ADR drafting, PRD, glossary, push, merge.

## Open items
- `CLAUDE.md` v2 and the round 2 fix: the Planner grepped for "approval commit" (no match); Codex read `CLAUDE.md` in the Round 3 committed review and raised no finding on it. No further check made.
- Remote state of `docs/prd` and `chore/agent-infra`: not checked. `[Assumption]`

## Cautions for the next session
- The Draft commit is local only and not pushed. Review it as committed; do not rewrite it. Fixes go in a separate "address review" commit by the Planner.
- This note edits no earlier handoff and gives Draft v2 no force over Approved v1.
