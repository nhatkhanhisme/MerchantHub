# Constraints

| Field | Value |
|---|---|
| Status | Approved |
| Owner | Khanh |
| Approved | 2026-12-14 |
| Updated | 2026-12-14 |

Limits Khanh imposes on the project. Each one binds the PRD and every ADR.

## Constraints
| # | Constraint | Reason | Source |
|---|---|---|---|
| C1 | The project is finished by 2027-02-14. | Fixed delivery deadline. | Khanh, 2026-12-14 |
| C2 | Total effort is about 240 hours (about 4 h/day for 2 months). The PRD scope fits this budget. | Time Khanh can give. | Khanh, 2026-12-14 |
| C3 | Khanh is the only developer, reviewer and approver. | Solo project. | Khanh, 2026-12-14 |
| C4 | Spend is 0 by default; use free tiers first. A paid service needs Khanh's explicit approval and a monthly cap before first use. | No budget. | Khanh, 2026-12-14 |
| C5 | No hosting or uptime requirement. A public demo is optional. | Nothing depends on the project being online. | Khanh, 2026-12-14 |
| C6 | Docker is required for local development and tests. | The test suite starts PostgreSQL through Testcontainers. | Khanh, 2026-12-14 |
| C7 | Tooling is GitHub, the Superpowers harness, the built-in `/code-review`, Context7 and Firecrawl, as set in [AGENTS.md §7](../../AGENTS.md) and [CLAUDE.md](../../CLAUDE.md). No tool is forbidden. | Harness already chosen. | Khanh, 2026-12-14 |
| C8 | The backend is Java 21, Spring Boot 4.x, Maven as one module in `server/`, and PostgreSQL. No ADR changes these. | Technology fixed up front. The repo has Spring Boot 4.0.7. | Khanh, 2026-12-14 |
| C9 | The project holds demo data only. No real customer or merchant data. | Learning project; no data-protection duty to carry. | Khanh, 2026-12-14 |
| C10 | Payments use a sandbox only. No real money moves. | Learning project; avoids financial and legal risk. | Khanh, 2026-12-14 |
| C11 | The README carries a disclaimer: a learning project that simulates a production-grade SaaS, not production-ready. | Readers must not mistake it for a product. | Khanh, 2026-12-14 |
| C12 | AI features follow C4 (free tier first; paid use only with approval and a cap), send no customer personal data to any AI provider, and have hard usage caps. | Cost and privacy. | Khanh, 2026-12-14 |
| C13 | The repo is public. Secrets and environment-specific values come from environment variables and are never committed; safe non-secret defaults may be committed. | A public repo exposes anything committed. | Khanh, 2026-12-14 |
| C14 | The project simulates a multi-tenant SaaS and is not production-ready ([AGENTS.md §1](../../AGENTS.md)). | University portfolio project. | Khanh, 2026-12-14 |
| C15 | A stranger can run the project locally with Docker plus the toolchains listed in the README (JDK 21; the frontend toolchain is chosen by its ADR), using documented commands only. | Portfolio reviewers must be able to try it. | Khanh, 2026-12-14 |

## Open questions
These are preferences, not constraints. Each goes to an ADR.
- Frontend stack — suggested option to evaluate: Next.js + TypeScript + Tailwind + shadcn/ui on the Vercel free tier, with React + Vite for the dashboard only as a fallback. Decided in the frontend stack ADR.
- AI provider: decided in an ADR, within C12.

## Out of scope for this file
NFRs (`docs/02-requirements/SRS.md`), technology choices (ADRs), product scope (`docs/01-product/PRD.md`).
