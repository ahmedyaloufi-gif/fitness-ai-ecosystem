# Product Roadmap

> **Status:** Stage 0 has not started. This repository is the documentation foundation that precedes it.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) §11–13, §15 and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §11, §13.

## Delivery stages

| Stage | Focus | Deliverables / exit condition |
|-------|-------|-------------------------------|
| 0 — Discovery and validation | Confirm users, workflows and scope | User interviews, competitor review, clickable prototype, prioritized requirements and success metrics |
| 1 — Fitness foundation | Useful core application | Accounts, profile, goals, exercise library, workout logging, basic nutrition, weight/progress tracking and bilingual foundation |
| 2 — AI and personalization | Useful intelligence | Food-photo workflow, AI assistant, personalized plans and analytics; quality and safety evaluation completed |
| 3 — Community | Retention and social use | Profiles, follows, sharing, challenges, moderation and privacy controls |
| 4 — Marketplace | Professional services | Professional onboarding, verification, discovery, booking, payments, reviews and client permissions |
| 5 — Expansion | Integrations and scale | Wearables, smart scales, gym partnerships, deeper analytics and international localization |

Do not start all stages at once. Validate Stage 1 with a small Saudi pilot group, observe usage and fix the fundamentals before expanding.

## Immediate next steps

1. ~~Create a PUBLIC GitHub repository named `fitness-ai-ecosystem`.~~ (this repository)
2. Write and approve the first-release scope; do not build every future module.
3. Interview 8–15 target users in Saudi Arabia, including beginners and regular gym users.
4. Create user flows and low-fidelity screen designs for onboarding, home, training and nutrition.
5. Build the first mobile app shell and backend foundation.
6. Implement profile, exercise library and workout logging end-to-end.
7. Add basic nutrition logging and progress history.
8. Test with real users, fix friction and measure retention before adding complex AI or marketplace systems.

## First concrete engineering milestone

> A clean Expo app that launches on both iOS and Android, has the five main navigation destinations, and has a documented project structure. Do not start with AI food scanning or the marketplace.

## Stage 1 working sessions

These are work sessions, **not a promised timeline**. Actual duration depends on experience, scope, testing and platform setup.

| Session | Goal | Output | Playbook prompt |
|---------|------|--------|-----------------|
| 1 | Inspect machine, tools and repository | Environment report and project plan | Prompt 1 |
| 2 | Create app shell | App launches on simulator/device | Prompt 2 |
| 3 | Navigation and design tokens | Five main destinations and reusable UI foundation | Prompt 2 |
| 4 | Domain model and API contract | Approved entities and endpoint specification | Prompt 3 |
| 5 | Backend/database foundation | Local API and initial migrations | Prompt 4 |
| 6 | Onboarding/profile | User can create/edit a fitness profile | Prompt 5 |
| 7 | Exercise catalogue | Searchable exercise library | Prompt 6 |
| 8 | Workout builder | User can create a workout template | Prompt 7 |
| 9 | Workout logger | User can record and finish a session | Prompt 7 |
| 10 | Workout history | Saved sessions are viewable and editable as scoped | Prompt 7 |
| 11 | Nutrition logging | User can log food and see daily macros | Prompt 8 |
| 12 | Progress dashboard | Charts/summaries use real saved data | Prompt 9 |
| 13 | Arabic/English readiness | RTL and localization checks | Prompt 10 |
| 14 | Pilot testing and fixes | Test report, prioritized bug list and release decision | Prompt 11 |

The full prompts are in the [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §6.

## Success metrics

No metrics have been measured yet. These define what will be tracked once there are users.

| Metric | Why it matters |
|--------|----------------|
| Activation | Share of new users who complete onboarding and log a first workout or meal |
| Weekly active users | Whether the product becomes part of a routine |
| Workout logging frequency | Whether the training system is useful |
| Nutrition logging frequency | Whether nutrition tracking is practical and understandable |
| 30-day retention | Whether users continue to receive value |
| Free-to-paid conversion | Whether premium features justify payment |
| Coach inquiry-to-booking conversion | Whether marketplace discovery leads to real services |
| User-reported trust and accuracy | Whether users understand and trust estimates and recommendations |

## Key risks and mitigations

| Risk | Mitigation |
|------|------------|
| Scope becomes too large | Ship a narrow, useful first release; defer social and marketplace complexity |
| Food-photo estimates are inaccurate | Show uncertainty, ask for portion confirmation and allow corrections |
| AI gives unsafe or overconfident advice | Guardrails, clear scope, expert-reviewed content and escalation to qualified professionals |
| Sensitive data is exposed | Data minimization, encryption, role-based permissions, audit trails and privacy review |
| Marketplace quality varies | Verify professionals, moderate reviews, clear service terms and complaint handling |
| Users abandon complex onboarding | Progressive onboarding, optional fields and useful default behavior |
