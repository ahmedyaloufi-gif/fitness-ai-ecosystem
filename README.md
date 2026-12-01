# Fitness Ecosystem

> An AI-powered fitness ecosystem combining personalized training, nutrition intelligence, performance analytics, social fitness, and professional coaching.

**Working name:** Fitness Ecosystem. The final commercial brand name has not been decided.

> [!IMPORTANT]
> **Early-stage project.** This repository currently contains **product and engineering documentation only**. No mobile application, backend, database, or AI functionality has been built yet. Every feature described below is **planned**, not implemented.

---

## Contents

- [Vision and mission](#vision-and-mission)
- [Problem being solved](#problem-being-solved)
- [Product overview](#product-overview)
- [Eight core ecosystem modules](#eight-core-ecosystem-modules)
- [Target audience](#target-audience)
- [First-release scope](#first-release-scope)
- [Future capabilities](#future-capabilities)
- [Technical direction](#technical-direction)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Current development status](#current-development-status)
- [Development roadmap](#development-roadmap)
- [Security and privacy principles](#security-and-privacy-principles)
- [Documentation index](#documentation-index)
- [Licensing](#licensing)

---

## Vision and mission

**Vision.** Become a trusted daily platform for managing an individual's fitness journey, from beginner fundamentals to advanced training and professional coaching.

**Mission (product promise).** Help a person move from a fitness goal to a practical plan, track what they actually do, understand their progress, and get the right level of help — from AI or a human professional — without juggling multiple apps.

**One-sentence definition.** An AI-powered, Saudi-first fitness ecosystem for iOS and Android that connects training, nutrition, progress tracking, community and qualified professional coaching in one personalized platform.

## Problem being solved

- Fitness information and tracking are fragmented across multiple applications.
- Beginners often do not know how to turn a goal into a realistic training and nutrition routine.
- Generic AI advice does not account for a person's actual logged workouts, food intake and progress.
- Finding, evaluating and hiring a suitable trainer or nutrition professional can be difficult.
- Users may struggle to understand whether their habits are moving them toward their goals.

## Product overview

A planned all-in-one fitness application for **iOS and Android** that brings workout tracking, nutrition logging, AI assistance, progress analytics, social features and access to qualified human coaches into one connected experience. The first market is **Saudi Arabia**, with international expansion as a later goal.

Product principles:

- **Connected experience** — training, nutrition, body measurements and progress inform one another.
- **Personalized intelligence** — AI uses the user's authorized data and clearly distinguishes estimates from measured facts.
- **Human expertise** — AI supports, and does not replace, qualified professionals, particularly for medical or clinical needs.
- **Beginner-friendly, advanced-capable** — simple entry points with deeper controls available when needed.
- **Trust and control** — privacy, consent, data accuracy and user control are foundational.

## Eight core ecosystem modules

| # | Module | Scope (planned) |
|---|--------|-----------------|
| 01 | Identity and fitness profile | Account, personal details, goals, experience level, schedule, equipment, dietary preferences, body measurements and progress photos |
| 02 | Training system | Exercise library, demonstrations, workout builder, routines, sets/reps/load logging, rest timer, personal records and training analytics |
| 03 | Nutrition system | Food database, photo-assisted food logging, calories and macros, meal suggestions, water tracking, recipes and nutrition history |
| 04 | AI fitness intelligence | Context-aware assistant for training, nutrition, progress interpretation, planning and explanations |
| 05 | Progress and analytics | Weight, body composition, measurements, strength, consistency, nutrition adherence, trends and a chronological fitness timeline |
| 06 | Social and community | Profiles, follow relationships, sharing, comments, group challenges, achievements and optional fitness battles |
| 07 | Professional marketplace | Discovery and booking for in-person trainers, online coaches and nutrition professionals |
| 08 | Platform and monetization | Authentication, permissions, subscriptions, payments, notifications, moderation, support and administration |

Details: [docs/product/FEATURES.md](docs/product/FEATURES.md).

## Target audience

- **Beginners** who need guidance on training, food, consistency and what to do next.
- **Intermediate gym users** who want organized logs, better progress analysis and personalized recommendations.
- **Advanced users and athletes** who want detailed performance tracking and expert support.
- **Fitness professionals** who want to find clients and deliver coaching through the platform.

## First-release scope

The first release is deliberately narrow. It will focus on:

1. Mobile app foundation.
2. Navigation and reusable design system.
3. Account setup and fitness profile.
4. Fitness goals and onboarding.
5. Exercise catalogue.
6. Workout creation and logging.
7. Basic manual/database-based nutrition logging.
8. Weight and progress history.
9. Arabic and English localization readiness (including right-to-left planning).

**Deferred** (not part of the first release): production AI assistant, food-photo recognition, social feeds, fitness battles, marketplace transactions, payments, wearable integrations and professional/coach dashboards.

**Do not fake:** simulated AI results, fake food recognition, fake coach profiles, fake bookings or fabricated analytics must never be presented as real.

## Future capabilities

Planned for later stages, after the first release is validated with users:

- Food-photo-assisted logging with visible uncertainty and user confirmation.
- A single, permissioned AI assistant (fitness advisor, nutrition advisor, training analyst, progress analyst, personal planner).
- Personalized plans and deeper analytics.
- Community: profiles, follows, sharing, challenges and fitness battles, with moderation and privacy controls.
- Professional marketplace: onboarding, verification, discovery, booking, payments, reviews and client permissions.
- Integrations: wearables, Apple Health, Health Connect, smart scales and gym partnerships.
- International localization.

## Technical direction

- **Modular monolith** backend: one deployment with clearly separated modules (auth, profile, training, nutrition, AI, analytics, social, marketplace, payments, notifications). No premature microservices.
- Use AI for interpretation and assistance; use **deterministic, tested code** for arithmetic and rules (e.g. calories and macros).
- **Metric units** and canonical timestamps internally; localize only presentation.
- Validate all API inputs and enforce authorization on the server.

Details: [docs/engineering/ARCHITECTURE.md](docs/engineering/ARCHITECTURE.md).

## Technology stack

**Proposed** — nothing has been installed yet. Versions must be confirmed against current official documentation when the project is created.

| Layer | Proposed choice | Status |
|-------|-----------------|--------|
| Mobile | React Native + Expo + TypeScript | Proposed |
| Navigation | Expo Router **or** React Navigation | Undecided |
| Backend | Node.js + TypeScript + Fastify **or** NestJS | Framework undecided |
| Database | PostgreSQL with migrations and a typed query layer/ORM | Proposed (ORM undecided) |
| Validation | Zod (or equivalent) at API boundaries | Proposed |
| Testing | Unit, API integration and mobile-flow tests | Proposed |
| Caching / jobs | Redis and a background-job system, when needed | Later |
| File storage | Private object storage | Later |
| AI | LLM API, vision-capable model and deterministic calculation services | Later stage |

Details: [docs/engineering/TECH_STACK.md](docs/engineering/TECH_STACK.md).

## Repository structure

```text
fitness-ai-ecosystem/
├── README.md
├── .gitignore
├── .env.example                  # placeholder variable names only
├── docs/
│   ├── PROJECT_CONTEXT.md        # master context for AI coding assistants
│   ├── source/                   # original, unmodified source documents
│   │   ├── PRODUCT_BLUEPRINT.pdf
│   │   └── CODEX_DEVELOPMENT_PLAYBOOK.pdf
│   ├── product/
│   │   ├── PRODUCT_BLUEPRINT.md
│   │   ├── FEATURES.md
│   │   ├── PRODUCT_ROADMAP.md
│   │   └── BUSINESS_MODEL.md
│   ├── engineering/
│   │   ├── ARCHITECTURE.md
│   │   ├── TECH_STACK.md
│   │   ├── SECURITY_AND_PRIVACY.md
│   │   └── DEVELOPMENT_GUIDELINES.md
│   └── decisions/
│       └── ARCHITECTURE_DECISIONS.md
└── assets/
    └── README.md
```

The planned application layout (`apps/mobile`, `apps/api`, `packages/shared`) is described in [ARCHITECTURE.md](docs/engineering/ARCHITECTURE.md) and **has not been created yet**.

## Current development status

| Item | Status |
|------|--------|
| Product blueprint and development playbook | Documented |
| Repository foundation and documentation | Done (this repository) |
| Stage 0 — Discovery and validation | Not started |
| Mobile app shell | Not started |
| Backend and database | Not started |
| Any user-facing feature | Not started |

There are no releases, users or production deployments.

## Development roadmap

| Stage | Focus | Deliverables / exit condition |
|-------|-------|-------------------------------|
| 0 — Discovery and validation | Confirm users, workflows and scope | User interviews, competitor review, clickable prototype, prioritized requirements and success metrics |
| 1 — Fitness foundation | Useful core application | Accounts, profile, goals, exercise library, workout logging, basic nutrition, weight/progress tracking and bilingual foundation |
| 2 — AI and personalization | Useful intelligence | Food-photo workflow, AI assistant, personalized plans and analytics; quality and safety evaluation completed |
| 3 — Community | Retention and social use | Profiles, follows, sharing, challenges, moderation and privacy controls |
| 4 — Marketplace | Professional services | Professional onboarding, verification, discovery, booking, payments, reviews and client permissions |
| 5 — Expansion | Integrations and scale | Wearables, smart scales, gym partnerships, deeper analytics and international localization |

Stages are sequential: validate Stage 1 with a small Saudi pilot group before expanding. Details: [docs/product/PRODUCT_ROADMAP.md](docs/product/PRODUCT_ROADMAP.md).

## Security and privacy principles

- Treat body measurements, progress photos and health-related logs as **sensitive data**.
- Data minimization, clear consent, explicit and revocable permissions.
- Server-side authorization and per-user data isolation.
- Encryption in transit and at rest; restricted production access.
- Never log passwords, tokens, food photos or sensitive profile values unnecessarily.
- AI must not diagnose, prescribe medical treatment or present uncertain estimates as facts.
- Review Saudi PDPL and health-data obligations with qualified counsel before launch.
- **This repository is public:** never commit API keys, passwords, tokens, real `.env` files, signing credentials, personal data or production database details.

Details: [docs/engineering/SECURITY_AND_PRIVACY.md](docs/engineering/SECURITY_AND_PRIVACY.md).

## Documentation index

| Document | Purpose |
|----------|---------|
| [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) | Master context prompt for AI coding assistants |
| [PRODUCT_BLUEPRINT.md](docs/product/PRODUCT_BLUEPRINT.md) | Full product blueprint (Markdown edition) |
| [FEATURES.md](docs/product/FEATURES.md) | Features by module, with release stage |
| [PRODUCT_ROADMAP.md](docs/product/PRODUCT_ROADMAP.md) | Stages, working sessions, metrics and risks |
| [BUSINESS_MODEL.md](docs/product/BUSINESS_MODEL.md) | Revenue concepts |
| [ARCHITECTURE.md](docs/engineering/ARCHITECTURE.md) | Planned system architecture |
| [TECH_STACK.md](docs/engineering/TECH_STACK.md) | Proposed technologies |
| [SECURITY_AND_PRIVACY.md](docs/engineering/SECURITY_AND_PRIVACY.md) | Security, privacy and public-repo rules |
| [DEVELOPMENT_GUIDELINES.md](docs/engineering/DEVELOPMENT_GUIDELINES.md) | Engineering rules, workflow and definition of done |
| [ARCHITECTURE_DECISIONS.md](docs/decisions/ARCHITECTURE_DECISIONS.md) | Accepted and open decisions |
| [Source PDFs](docs/source/) | Original authoritative documents |

## Licensing

**No license has been selected.** This repository is publicly visible, but public visibility does not make it open source. Until the owner chooses a license, all rights are reserved by default.
