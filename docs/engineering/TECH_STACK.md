# Technology Stack

> **Status:** Proposed. Nothing has been installed. Confirm versions and compatibility with current official documentation when the project is created; avoid copying old commands from random tutorials.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) §9 and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §3–4, §14.

## First release

| Area | Proposed choice | Status | Notes |
|------|-----------------|--------|-------|
| Mobile | React Native + Expo + TypeScript | Proposed | One shared iOS/Android codebase |
| Navigation | Expo Router **or** React Navigation | **Undecided** | Choose one and use it consistently |
| Backend runtime | Node.js (supported LTS) + TypeScript | Proposed | |
| Backend framework | Fastify **or** NestJS | **Undecided** | Choose one before implementation; NestJS is more opinionated |
| Database | PostgreSQL | Proposed | Relational data for users, workouts, food logs, coaches and transactions |
| Migrations / data access | Migrations + typed query layer or ORM | **Undecided** (tool) | |
| Validation | Zod or equivalent | Proposed | At API boundaries; shareable schemas |
| Testing | Unit (domain logic), API integration, small set of mobile flow tests | Proposed (tools undecided) | |
| Tooling | Git, linting, formatting, environment-variable validation, CI | Proposed | |
| Localization | Arabic and English with RTL | Required | Library undecided |

## Later stages

| Area | Starting point |
|------|----------------|
| Caching / jobs | Redis and a background-job system, when needed |
| File storage | Private object storage |
| AI | LLM API plus vision-capable model and deterministic calculation services |
| Integrations | Apple Health, Health Connect, payment providers, nutrition data sources |

## Prerequisites for development (when it starts)

- Git
- Supported Node.js LTS (`node --version`, `npm --version`)
- Current supported Expo development tooling, following the official Expo setup instructions

## Dependency rules

- Avoid unnecessary dependencies; explain why before introducing a new one.
- Check current compatibility before installing.
- Review dependency health and known vulnerabilities with available tools.

## Official documentation

- Expo — https://docs.expo.dev/
- React Native — https://reactnative.dev/docs/getting-started
- TypeScript — https://www.typescriptlang.org/docs/
- Node.js — https://nodejs.org/en/docs
- PostgreSQL — https://www.postgresql.org/docs/
- Git — https://git-scm.com/doc
- Codex — https://openai.com/codex/
