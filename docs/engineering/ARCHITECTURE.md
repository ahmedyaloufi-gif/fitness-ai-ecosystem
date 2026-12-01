# Architecture

> **Status:** Planned architecture. No application code, services or infrastructure exist yet. Nothing described here has been implemented.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) §6.3, §7, §9 and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §3, §9.

## Architectural style: modular monolith

Start with **one backend deployment** with clearly separated modules. Avoid premature microservices.

| Module | Responsibility | First release? |
|--------|----------------|----------------|
| auth | Authentication, sessions, permissions | Yes (provider undecided) |
| profile | Account details, fitness profile, goals, body measurements | Yes |
| training | Exercise catalogue, workout templates, sessions, sets | Yes |
| nutrition | Food items, food log entries, daily totals | Yes (manual/database-based only) |
| analytics | Progress aggregation from saved data | Yes (basic) |
| ai | Assistant, food-photo recognition | No — deferred |
| social | Profiles, follows, sharing, challenges, battles | No — deferred |
| marketplace | Professionals, discovery, booking, reviews | No — deferred |
| payments | Subscriptions, transactions | No — deferred |
| notifications | Reminders and alerts | No — later |

Module boundaries should keep **UI, domain logic, API and persistence concerns separated**, so a module could be extracted later if there is a proven need.

## Planned repository layout

The playbook suggests the following monorepo layout. **None of these application folders exist yet.** Begin with a simpler structure and introduce workspaces only when there is a clear benefit (see [open decision](../decisions/ARCHITECTURE_DECISIONS.md)).

```text
fitness-ai-ecosystem/
├── apps/
│   ├── mobile/        # Expo / React Native app        (planned)
│   └── api/           # Node.js API                    (planned)
├── packages/
│   └── shared/        # Shared types and validation schemas (planned)
├── docs/
│   ├── product/       # PRD, decisions, user flows
│   └── engineering/   # Architecture and API notes
├── .env.example
├── README.md
└── package.json       # (planned — not created)
```

## Mobile app

- One shared iOS/Android codebase (React Native + Expo + TypeScript); validate native integrations early.
- Five main destinations: **Home, Training, Nutrition, Community, Coaching**, plus a profile/settings entry point.
- Reusable components and a consistent theme/token structure.
- Loading, empty, error, retry and offline/poor-network states are part of every screen.
- Accessibility and Arabic/English localization (including RTL) from the start.
- If the API is not ready, use a clearly isolated and labelled **mock repository** — never mixed with production services.

## Backend API

- Node.js + TypeScript; Fastify or NestJS (undecided).
- REST endpoints for first-release workflows (to be specified in the domain model and API contract milestone).
- Validate all inputs at the API boundary (Zod or equivalent).
- Enforce ownership/authorization on every user-specific record, on the server.
- Health-check endpoint and consistent error responses.
- Environment-variable validation at startup.

## Data

- PostgreSQL with migrations and a typed query layer/ORM.
- **Metric units** stored internally (kg default for load); unit preferences affect presentation only.
- Timestamps stored consistently and canonically; displayed in local time (Asia/Riyadh for the first market).
- Run migrations and tests only against a clearly identified **local development database**. Never connect to production from development tooling.

### First-release domain concepts (to be designed in Playbook Prompt 3)

User, FitnessProfile, FitnessGoal, Exercise, ExerciseEquipment, WorkoutTemplate, WorkoutTemplateExercise, WorkoutSession, WorkoutSet, FoodItem, FoodLogEntry, BodyMeasurement.

For each: purpose and fields, ID strategy and timestamps, required vs optional fields, relationships and delete behavior, validation rules and units, and privacy classification.

## Later-stage infrastructure

| Layer | Starting point | Notes |
|-------|----------------|-------|
| Caching / jobs | Redis and a background-job system, when needed | Notifications, image processing, scheduled tasks |
| File storage | Private object storage | Food photos, profile images, progress photos, coach documents |
| AI | LLM API, vision-capable model, deterministic calculation services | AI for interpretation; tested code for arithmetic and rules |
| Integrations | Apple Health, Health Connect, payment providers, nutrition data sources | Only after permissions, provider terms and platform behavior are understood |

## AI architecture principles (later phase)

- **One assistant experience** with permissioned access to specialized tools and user data, not five disconnected chatbots.
- The assistant cites or summarizes the app data it used and asks for missing information.
- Calorie/macro arithmetic is done by **deterministic, tested code**, never by the LLM.
- Food-photo recognition returns candidate foods, estimated portion ranges, confidence/uncertainty and questions for the user; the user confirms before anything is saved.
- Each nutrition value stores its source: verified database, user-entered, label-derived or AI-estimated.
- AI data access is permissioned, purpose-limited and auditable.
