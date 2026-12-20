---
name: cross-review
description: Use in MerchantHub when asked to independently review work another agent handed off (a code diff, branch, spec, plan or ADR), or when assigned the Reviewer role. Read-only on the work; enters findings in the owning document's Review section only when the assignment explicitly authorizes it, otherwise reports them.
---

# Cross-review

An independent review by an agent that did not write, correct or direct the work in substance; otherwise stop. Protocol: `docs/06-engineering/agent-collaboration.md`.

## Steps
1. **Load only what the review needs:** `AGENTS.md`, `docs/07-progress/status.md` (Owner, review base, scope), the documents it links (spec, plan, ADRs), and `docs/README.md` for docs reviews. Read the latest handoff only if `status.md` links one for this task. It is history; `status.md` wins on any conflict.
2. **Fix the range.** An explicit range from the Project Owner wins. Otherwise use the review base in `status.md` through `HEAD`, plus any uncommitted diff it names. A handoff's range counts only if `status.md` points to it and its base is current. If there is no base, use `develop...HEAD` only when `git log develop..HEAD` shows just this task's commits; otherwise ask the Project Owner. Review that range only.
3. **Check, in order:**
   - Correctness against each AC or requirement in scope; traceability (`docs/README.md` §7).
   - Scope: anything outside the plan or task.
   - Tests: meaningful, cite AC IDs, run with `./mvnw test` when code changed. Record the result; if you cannot run them, say so.
   - Human-review areas in `AGENTS.md` §4 (auth, tenant isolation, tokens, migrations, payments): flag any change for the Project Owner.
   - Secrets, hard-coded environment values, weakened safety checks.
   - Conventions: only the ones that exist in `docs/` or ADRs. Never invent one.
   - Docs: statuses, IDs, gates, links, and docs sync per `docs/README.md`.
4. **Record the findings.** Only with explicit authorization, enter them as rows in the Review table of the owning document (`| Reviewer | Finding | Resolution |`). Reviewer: `<tool> (Reviewer, cross-review), <date>`. Finding: `[Critical|Important|Minor] path:line — problem; why it matters; suggested fix`. A gap only the Project Owner can close (a missing decision or input) is tagged `[Blocked: Project Owner]` instead of a severity. Leave Resolution empty for the implementer. Without that authorization, or if the document has no Review section, report them in chat, edit nothing and say so.
5. **Verdict in chat:** "ready", "ready after minor fixes" or "not ready", with the count per severity. `[Blocked: Project Owner]` items are counted separately and do not make the verdict "not ready" on their own.

Follow `AGENTS.md` §10 when attributing work and quoting evidence.

## Never
- Edit code, tests or the reviewed text, or a Review section you are not authorized to edit.
- Fix findings yourself, commit, or push.
- Report a finding you have not checked against the file.
