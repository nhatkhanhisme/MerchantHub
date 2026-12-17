# Product Requirements Document

| Field | Value |
|---|---|
| Status | Approved |
| Owner | Khanh |
| Approved | 2026-12-16 (Khanh) |
| Updated | 2026-12-16 |
| Depends on | [constraints](../00-foundation/constraints.md), [glossary](../00-foundation/glossary.md) |

Terms are defined in the glossary and not redefined here. Constraints (deadline, budget, data, payments, AI) bind this document and are not restated. Development process: see [AGENTS.md §7](../../AGENTS.md).

Source of all `[Decided]` content: Khanh's input of 2026-12-15. §3, §4, the priorities in §5, the rule in §6 and §7 were drafted by the Planner on 2026-12-15 and confirmed as written by Khanh on 2026-12-15, so they are `[Decided]`. Khanh approved this document on 2026-12-16 after the independent review.

## 1. Vision
`[Decided]` MerchantHub is a multi-tenant commerce management platform for small online retailers in Vietnam (about 1–20 staff). Each merchant works in an isolated workspace to manage catalog, stock, orders and customer interactions in one place instead of disconnected tools. Stock and product data stay accurate, orders follow a defined lifecycle from placement to fulfilment, customers can never buy more than is in stock even when many buy at once, and staff see a customer's order history when helping them.

## 2. Goals
`[Decided]` Goals and metric links M1–M3, defined in §7.

| # | Goal | Metric (§7) |
|---|---|---|
| G1 | Engineering correctness: tenant isolation and concurrency safety are proven by automated tests. | M1 |
| G2 | Verifiability: every Must requirement traces to a passing test. | M2 |
| G3 | Portfolio: a reviewer can run it locally ([constraints C15](../00-foundation/constraints.md)) and follow requirement → design → code → test. | M3 |

## 3. Personas
`[Decided]` Confirmed by Khanh, 2026-12-15. Each persona maps to one actor in the SRS. `[Decided]` Staff have one role, so there is one staff persona.

| Persona | Context | Needs | Pain today |
|---|---|---|---|
| Staff member | Works for a merchant of about 1–20 staff and uses its workspace daily. | Keep catalog and stock accurate. See new orders and move them through the lifecycle. Look up a customer's order history and notes when helping them. | Data sits in disconnected tools. Stock drifts from reality. No single place shows what a customer bought before. |
| Customer | Buys from one merchant's storefront as a guest, with no account. | Browse products, fill a cart, place an order with contact details, and choose how to pay. Know the order can be fulfilled. | `[Assumption]` Finds out after ordering that the goods are not available. |
| Platform admin | Operates MerchantHub. | Create, suspend and list workspaces without seeing any workspace's business data. | `[Assumption]` No tooling exists; workspaces would be set up by hand. |

## 4. Journeys
`[Decided]` Confirmed by Khanh, 2026-12-15. Steps name outcomes only. Exact rules belong to the feature specs.

### J1: Platform admin onboards a merchant
`[Decided]` The platform admin is Could (§5). Until it is built, workspaces come from the demo seed.

1. The admin creates a workspace for a new merchant.
2. `[Decided]` Staff accounts come only from the demo seed; there is no staff account management.
3. The admin lists workspaces. No catalog, stock, order or customer data is visible.
4. When needed, the admin suspends the workspace. The effect on its staff and storefront is set in the platform admin spec.

### J2: Staff member sets up the shop
1. Staff add products to the catalog.
2. Staff set the stock quantity of each product.
3. The products appear on the merchant's storefront.
4. Staff adjust stock when goods arrive or are corrected.

### J3: Customer places an order
1. The customer opens the merchant's storefront and browses products.
2. The customer adds products to the cart.
3. The customer checks out as a guest and gives contact details. `[Decided]` A phone number is required.
4. `[Decided]` The customer chooses how to pay: cash on delivery, or online payment through the payment provider's sandbox.
5. The customer places the order. If the quantity asked for is not available, the order is not placed. When several customers buy the last units at the same time, only as many succeed as there is stock.
6. `[Decided]` With online payment, the stock for the order is held while the payment is pending. A confirmed payment lets the order proceed to fulfilment; a failed or abandoned payment releases the stock.
7. The order starts its lifecycle and is linked to a customer record, matched by phone number `[Decided]`.

### J4: Staff member fulfils an order
1. Staff see the new order in the workspace.
2. Staff move it through the lifecycle to fulfilment. Only valid transitions are allowed. `[Decided]` The lifecycle shows whether the order is unpaid (cash on delivery or awaiting payment) or paid; an order awaiting online payment cannot be fulfilled.
3. Order and stock stay consistent at every step. The stock effect of each state is set in the spec.

### J5: Staff member helps a returning customer
1. Staff find the customer record.
2. Staff read the customer's order history.
3. Staff add a note to the customer record.

## 5. Scope
Rows come from §1 and Khanh's scope decisions of 2026-12-15 (`[Decided]`). `[Decided]` Priorities confirmed by Khanh, 2026-12-15; they follow the rule in §6.

| In scope | Priority (§6) |
|---|---|
| Isolated workspace per merchant | `[Decided]` Must |
| Catalog management | `[Decided]` Must |
| Stock management | `[Decided]` Must |
| `[Decided]` Minimal customer-facing storefront hosted by MerchantHub: browse products, cart, place an order | `[Decided]` Must |
| `[Decided]` Guest checkout: customers have no accounts and are identified by the contact details they give at checkout | `[Decided]` Must |
| Orders with a defined lifecycle, placement to fulfilment | `[Decided]` Must |
| No sale beyond available stock, including concurrent purchases | `[Decided]` Must |
| `[Decided]` Payment at checkout: the customer chooses cash on delivery (COD) or online payment through a payment provider's sandbox; stock is held while an online payment is pending. The provider is chosen in the payment-provider ADR | `[Decided]` Must |
| `[Decided]` Order, payment and stock history: who changed what and when, for order states, payments and stock adjustments. Part of the orders, payment and stock rows; no separate audit log or screen | `[Decided]` Must |
| `[Decided]` Customer interactions are staff notes on a customer record | `[Decided]` Should |
| Staff view of a customer's order history | `[Decided]` Should |
| `[Decided]` Platform admin creates, suspends and lists workspaces; no access to any workspace's catalog, stock, orders or customers | `[Decided]` Could |

`[Decided]` Khanh, 2026-12-15: platform admin is Could to fund payment. Workspaces come from the demo seed until then. The rule that the admin manages workspace metadata only stays.

Milestone membership lives in GitHub milestones; sequence lives in `roadmap.md`. Neither exists yet.

**Non-goals** `[Decided]`, Khanh 2026-12-15:
- Order entry by staff. Orders come only from the storefront.
- Customer accounts and customer login.
- Real-time chat between staff and customers.
- AI-assisted marketing.
- Any platform-level access to a workspace's business data.
- Refunds.
- Partial payments.
- Managing staff accounts. Staff accounts come only from the demo seed.

## 6. Priorities
### Product principles
`[Decided]` Ordered. On conflict, the earlier principle wins.

1. **Correctness:** business-critical operations preserve data integrity and business rules.
2. **Isolation:** no workspace can read or change another workspace's data. `[Decided]` The platform admin manages workspace metadata only (§5).
3. **Consistency:** catalog, stock and orders follow explicit business rules.
4. **Traceability:** important business operations are auditable.
5. **Simplicity for small businesses:** no operational complexity they don't need.

### Must, Should and Could
`[Decided]` Rule, confirmed by Khanh, 2026-12-15:
- **Must:** needed for G1 or G2, or on the only path that takes an order from storefront to fulfilment. Without it the core flow or the proof of correctness is missing.
- **Should:** in scope and valuable to a persona, but the core flow and the G1 proofs work without it.
- **Could:** built only if time is left. Cut first when the budget is at risk.
- **Tie-break:** the earlier principle above wins.
- Only Khanh moves a `[Decided]` row to Could.

### Scope fit against C1 and C2
`[Assumption]` The Planner assessed every row, including the frontend, against C1 and C2. Effort figures are not stored in documents (`AGENTS.md` §4); Khanh gets them in chat. They are first guesses with no measured velocity.
- `[Decided]` Khanh, 2026-12-15: the fit is accepted as reported in chat.
- Result: all Must rows fit, with little room left for rework and review.
- Platform admin (Could) does not fit alongside the Must rows. Build it only if time is left.
- `[Decided]` Checkpoint: after the first Must feature is Implemented, compare the actual effort with the guess and redo the check.
- `[Decided]` If the project runs late, move to Could in this order: staff view of order history, then customer notes.

## 7. Metrics
`[Decided]` One metric per goal. Metrics and targets confirmed by Khanh, 2026-12-15 as first values; specs may tighten them.

| # | Metric | Target | How measured |
|---|---|---|---|
| M1 (G1) | Tenant-owned endpoints with a passing isolation test of the kind that fits them: a cross-tenant denial test for each protected endpoint; for each public storefront endpoint, a positive public-access test and a check that no other merchant's or non-public data is exposed. Also a concurrency test in which 20 buyers race for the last unit, and `[Decided]` a payment-race test in which a provider callback arrives twice, or after the stock hold has ended. | 100 % of tenant-owned endpoints covered by their test kind. Exactly 1 buyer succeeds and stock never goes below 0; `[Decided]` a duplicate or late callback never oversells or changes an order twice. All in 10 consecutive runs of `./mvnw test`. | Endpoint list from the OpenAPI document, each endpoint marked protected or public as the specs define, compared with the tests that cite the endpoint's AC; 10 repeated test runs. |
| M2 (G2) | Must requirements with at least one passing test that cites their AC. | 100 %. | Grep of `@DisplayName("AC-…")` over the test sources against the AC list, as in `docs/README.md` §7. |
| M3 (G3) | A person other than the author follows the README on a clean machine, using documented commands only. Three Must requirements are traced requirement → design → code → test. | A working local storefront order in 30 min or less with 0 undocumented steps. All 3 traces have no gap. | One dry run before the deadline; the traces are checked by reading the IDs. |

## Open questions
**Answered** `[Decided]`, Khanh 2026-12-15, recorded in §5 and principle 2:
- Orders come from a minimal storefront only; customer interactions are staff notes, with guest checkout and no customer accounts; AI-assisted marketing is a non-goal; the platform admin manages workspace metadata only.
- Payment: cash on delivery or sandbox online payment, both Must (§5). The platform admin row moved to Could. The payment outcomes in J3, J4 and M1 and the payment glossary terms are approved by Khanh.
- Scope fit (C1, C2): accepted as reported in chat, with the §6 checkpoint and cut order.
- Audit (principle 4): an order, payment and stock history, recorded as a §5 row. No separate audit log or screen.
- Returning guests are identified by phone number. The phone number is required at checkout and normalized, so one customer is one phone number. Email stays optional.
- Staff have one role. There is no owner role.
- Staff accounts come only from the demo seed. Managing staff accounts is a non-goal.
- Suspended workspace behaviour: deferred until the platform admin is built.

**Open, owned by an ADR** `[Decided]`:
- Backend architecture style (preference: modular monolith). Decided in a foundation ADR (`docs/README.md` §9 step 5), not here.
- Payment provider. Decided in the on-demand payment-provider ADR, not here.

**Deferred, owned by the platform admin spec** `[Decided]`:
- Suspended workspace: effect on staff login and storefront. Deferred by Khanh with the platform admin (§5, J1 step 4). Decided in the platform admin spec, only if that Could row is built. No ADR is needed for it.

## Review
| Reviewer | Finding | Resolution |
|---|---|---|
| Codex (cross-review, read-only re-review), 2026-12-16, scope: the uncommitted round 3 Minor fixes only (PRD Open questions split; status.md sync), on top of `8702f38` | Verdict: ready (0 Critical, 0 Important, 0 Minor, 0 Blocked). No concrete remaining findings in the scoped fixes. Docs only, no project verification command; `git diff --check` exited 0 with no output. This is a re-review result, not document approval. | Not needed: no findings. |
| Codex (cross-review), 2026-12-15, round 3, ad163fd..8702f38 | [Minor] docs/01-product/PRD.md:150 — The heading says all remaining questions are owned by an ADR, but the new suspension item at line 153 assigns its behaviour to the platform admin spec, consistent with J1. This gives the same item two document owners and could trigger an unnecessary ADR. Separate ADR-owned questions from the deferred feature-spec question; preserve Khanh's decision to defer suspension behaviour. | Verified: the heading said "owned by an ADR" while the suspension item named the platform admin spec. Fixed: Open questions now has two groups. "Open, owned by an ADR" keeps the architecture style and payment provider. A new "Deferred, owned by the platform admin spec" group holds the suspension question, with its owner and scope unchanged: decided in that spec, only if the Could row is built; no ADR needed. Khanh's decision to defer is not changed. |
| Codex (cross-review), 2026-12-15, round 3, ad163fd..8702f38 | [Minor] docs/07-progress/status.md:25 — Bootstrap progress and Blockers still say remaining PRD proposals/questions await Khanh, and Waiting on Khanh at line 36 says the rest stays `[Proposal]` before recording their confirmation. This contradicts the round 3 decisions and can send the next session back to resolved questions. Sync those entries with the confirmed decisions; distinguish pending document approval from technical questions deferred to ADRs or the platform admin spec. | Verified: Bootstrap progress step 4, Blockers and Waiting on Khanh still described proposals and questions as open, although the PRD records them as `[Decided]` (confirmed 2026-12-15). Fixed in status.md: those entries now say the PRD product decisions are recorded, document approval (PRD, glossary, other Drafts) is what awaits Khanh, and the architecture style, payment provider and suspension behaviour are deferred technical questions with their owners. No product decision changed; no document approved. |
| Codex (cross-review), 2026-12-15, round 3, ad163fd..8702f38 | Verdict: ready after minor fixes (0 Critical, 0 Important, 2 Minor, 0 new Blocked: Khanh). Decision tags match the recorded confirmations; the remaining assumptions stay labelled. Required phone-number matching, one staff role and seed-only accounts are consistent with the journeys, non-goals and glossary; the generic contact-details definition does not contradict using a phone number. No new substantive product inconsistency found. Docs only, no project verification command. | |
| Codex (cross-review), 2026-12-15, round 2, 0bd3cc6..ad163fd | No new findings in this range. M1 distinguishes protected endpoint denial tests from public storefront access/scoping tests; J3 permits fulfilment after payment instead of completing the order. Recorded Khanh decisions address the prior fit/audit and payment blockers, including the checkpoint, cut order, audit scope and payment approvals. Verdict: ready for this revision range (0 Critical, 0 Important, 0 Minor, 0 new Blocked: Khanh). Remaining proposals and Open questions still require their stated decisions; this is not document approval. Docs only, no project verification command. | |
| Codex (cross-review), 2026-12-15, a3859ee..0bd3cc6 | [Important] docs/01-product/PRD.md:131 — M1 requires a cross-tenant denial test for 100% of tenant-owned endpoints, but the Must storefront exposes merchant products to guests without accounts (§5). Tenant ownership alone does not imply that another merchant's visitor must be denied access to public products. The metric conflates public storefront access with protected workspace access and can reward denying the required customer journey. Measure authorized tenant scoping for all tenant-owned endpoints, with denial tests for protected resources and positive public-access tests plus checks against unintended data exposure for storefront endpoints; leave the authorization rules to their owning spec/security documents. | Verified: §5 makes the storefront public to guests, so a denial test on every tenant-owned endpoint would contradict it. Fixed: M1 now asks for a cross-tenant denial test per protected endpoint and, per public storefront endpoint, a positive public-access test plus an exposure check. Which endpoints are protected or public is left to the specs and the security model. |
| Codex (cross-review), 2026-12-15, a3859ee..0bd3cc6 | [Minor] docs/01-product/PRD.md:59 — J3 says confirmed payment “completes the order”, then starts its lifecycle in the next step, while J4 still requires fulfilment. This confuses payment completion with order completion and can lead to inconsistent lifecycle requirements. Describe successful payment as completing the payment or permitting the order to proceed to fulfilment; leave exact states and hold-release rules to the feature spec as §4 promises. | Verified: J3 step 6 said payment "completes the order" before the lifecycle started. Fixed: a confirmed payment now lets the order proceed to fulfilment. Exact states and hold release stay in the spec. |
| Codex (cross-review), 2026-12-15, a3859ee..0bd3cc6 | [Blocked: Khanh] docs/01-product/PRD.md:119 — The C1–C2 fit conclusion is explicitly an unmeasured assumption; its supporting figures were supplied in another chat and are unavailable for this independent review. Audit scope is also excluded while principle 4 requires auditable operations. The earlier missing-sections finding is now addressed by proposals, but budget feasibility cannot yet be verified. Khanh should confirm the intended audit scope and supply or reconfirm the fit basis in chat, covering Must work, review/rework and the intended Should scope, before approval; keep estimates out of repository files. | Resolved by Khanh, 2026-12-15 `[Decided]`: the fit is accepted as reported in chat, with the §6 checkpoint after the first Must feature; if late, order history moves to Could first, then customer notes. Audit (principle 4) is an order, payment and stock history, part of the existing Must rows with no separate log or screen; added to §5, open question removed. No numbers in the repository. |
| Codex (cross-review), 2026-12-15, a3859ee..0bd3cc6 | [Blocked: Khanh] docs/01-product/PRD.md:84 — COD and sandbox online payment as Must, pending-payment stock holds, and platform admin as Could are recorded as Khanh's decisions. The surrounding J3/J4 payment outcomes, M1 callback scenarios, and glossary payment definitions remain proposals. Payments are a human-review area under AGENTS.md §4: Khanh must review these supporting proposals before approval. Preserve constraint C10 for both paths (COD is simulated too; no real money), and keep provider selection in its ADR and detailed payment/hold rules in the feature spec. This agent review does not approve those proposals. | Resolved by Khanh, 2026-12-15 `[Decided]`: Khanh reviewed and approved the payment outcomes in J3, J4 and M1 and the glossary payment terms; they are tagged `[Decided]`. Non-goals added: refunds and partial payments. C10 covers COD as well; provider choice stays in its ADR and hold rules in the spec. |
| Codex (cross-review), 2026-12-15 | [Important] docs/01-product/PRD.md:27 — Personas, journeys, scope priorities, the priority rule and measurable targets remain undefined (§3–§7), and the order-source and interaction questions leave the scope unbounded. These are PRD-owned inputs required by docs/README.md §4–§5 and the PRD template; without them, scope fit against constraints C1–C2 cannot be assessed. Keep this as an incomplete Draft; obtain Khanh's answers, complete these sections and goal-to-metric links, and assess the resulting scope against the deadline and effort budget before approval. | Accepted, not fixable by the Implementer: the missing inputs are Khanh's. The PRD stays an incomplete Draft. Each gap is now an owned item in Open questions, including the C1–C2 scope-fit check. No section was filled by guess. Update 2026-12-15: the Planner proposed §3–§7 and assessed the C1–C2 fit; all `[Proposal]`, awaiting Khanh. The Reviewer must repeat the fit check. |
| Codex (cross-review), 2026-12-15 | [Minor] docs/00-foundation/glossary.md:21 — “All orders one customer has placed” implies customer placement, although PRD Open questions still leaves staff entry versus a customer-facing storefront undecided. This makes the proposed definition less neutral than the glossary promises and could exclude staff-entered orders from the history. Define history as orders associated with a customer and merchant, leaving who enters them to Khanh's scope decision. | Verified: glossary line 21 said "has placed". Fixed: "Order history" now reads as orders associated with a customer and a merchant; who enters them is left open. |
| Codex (cross-review), 2026-12-15 | [Minor] docs/01-product/PRD.md:11 — The development-process reference points to CLAUDE.md, but docs/README.md §5 assigns shared agent behaviour and workflow to AGENTS.md and only Claude-specific settings to CLAUDE.md. Point this reference to AGENTS.md so readers reach the owning document. | Verified: AGENTS.md §7 owns the workflow (`docs/README.md` §5). Fixed: line 11 now links AGENTS.md §7. Khanh's input said CLAUDE.md, which imports AGENTS.md; the owning document is the better target. |
