# Architecture and Product Decisions

Lightweight decision log. **Accepted** decisions come directly from the source documents and are recorded, not implemented. **Open** decisions must be resolved by the owner before the affected area is built.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf).

To record a new decision, add an entry with the next number, its status, context, decision and consequences, and update [PROJECT_CONTEXT.md](../PROJECT_CONTEXT.md).

---

## Accepted

### ADR-001 — Modular monolith backend

- **Status:** Accepted (1 December 2026) — not yet implemented
- **Context:** Ten functional areas (auth, profile, training, nutrition, AI, analytics, social, marketplace, payments, notifications) with a small team and an unvalidated product.
- **Decision:** One backend deployment with clearly separated modules. No microservices.
- **Consequences:** Simpler deployment and development. Module boundaries must be kept clean so extraction stays possible if a proven need appears.

### ADR-002 — React Native + Expo + TypeScript for mobile

- **Status:** Accepted (preferred direction) — not yet implemented
- **Context:** iOS and Android are both required.
- **Decision:** One shared codebase with React Native, Expo and TypeScript.
- **Consequences:** Native integrations (health data, camera, payments) must be validated early. Confirm versions with current official documentation at setup.

### ADR-003 — Node.js + TypeScript backend with PostgreSQL

- **Status:** Accepted (preferred direction) — not yet implemented
- **Context:** Relational data across users, workouts, food logs, coaches and transactions.
- **Decision:** Node.js + TypeScript API; PostgreSQL with migrations and a typed query layer/ORM.
- **Consequences:** Framework and ORM still to be chosen (ADR-101, ADR-103).

### ADR-004 — Schema validation at API boundaries

- **Status:** Accepted — not yet implemented
- **Decision:** Validate all API inputs with Zod or an equivalent validator; enforce authorization on the server.

### ADR-005 — Canonical units and time

- **Status:** Accepted — not yet implemented
- **Decision:** Store metric units (kg default) and canonical timestamps; localize presentation only. First market time zone: Asia/Riyadh.

### ADR-006 — Deterministic calculations, AI for interpretation

- **Status:** Accepted — applies from Stage 2
- **Decision:** Calorie/macro arithmetic and rules use tested deterministic code. AI is used for interpretation and assistance, through one permissioned assistant experience.

### ADR-007 — Narrow first release; no faked features

- **Status:** Accepted
- **Decision:** The first release covers only the foundation (see [FEATURES.md](../product/FEATURES.md)). AI, food-photo recognition, social, battles, marketplace, payments, wearables and coach dashboards are deferred and must not be simulated as real.

### ADR-008 — Public repository, no license yet

- **Status:** Accepted
- **Decision:** The repository is public so external GitHub-connected tools can access it. No license is selected; all rights reserved by default until the owner decides.

---

## Open — technical

| ID | Decision | Options | Needed before |
|----|----------|---------|---------------|
| ADR-101 | Backend framework | Fastify or NestJS | Backend foundation (Playbook Prompt 4) |
| ADR-102 | Mobile navigation library | Expo Router or React Navigation | App shell (Playbook Prompt 2) |
| ADR-103 | ORM / query layer and migration tool | To be evaluated | Backend foundation |
| ADR-104 | Authentication provider and flow | To be evaluated (email, phone, Apple, Google sign-in are the target methods) | Backend foundation — use a clearly marked placeholder until chosen |
| ADR-105 | Repository layout | Simple structure first vs. `apps/` + `packages/` workspaces from the start | App shell |
| ADR-106 | Localization library | To be evaluated | App shell / onboarding |
| ADR-107 | Testing tools | To be evaluated | App shell |
| ADR-108 | Food data source and licensing | Development dataset vs. approved nutrition data source | Nutrition logging (Playbook Prompt 8) |
| ADR-109 | Hosting and data residency | To be evaluated with Saudi legal/privacy advice | Before any production deployment |

## Open — product

| ID | Decision | Options |
|----|----------|---------|
| ADR-201 | Visual identity | Dark premium, clean minimal, sporty bold, or user-selectable light/dark themes |
| ADR-202 | AI placement | Dedicated assistant, contextual AI throughout the app, or both |
| ADR-203 | Food logging emphasis | Photo-first, database-first or balanced hybrid |
| ADR-204 | Marketplace model | Open verified marketplace, invite-only launch, or selected partner gyms/coaches |
| ADR-205 | Final product name and branding | Undecided — "Fitness Ecosystem" is the working name |
| ADR-206 | Subscription prices | After cost modelling and user research |
| ADR-207 | Launch timeline | Undecided |
| ADR-208 | Repository license | Undecided — owner's decision |
