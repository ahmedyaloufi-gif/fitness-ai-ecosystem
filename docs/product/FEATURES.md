# Features

Feature inventory by module, tagged with the release stage in which each is planned.

> **Status:** No feature listed here is implemented. Stage tags describe *when* a feature is planned, not that it exists.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) §4–7 and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §2.

## Legend

| Tag | Meaning |
|-----|---------|
| **First release** | In scope for Stage 1 — Fitness foundation |
| **Later** | Not in the first-release scope; the source documents do not assign a specific stage unless one is noted |
| **Deferred** | Explicitly excluded from the first release; must not be faked |

## First-release scope at a glance

| Include now | Stub or defer | Do not fake |
|-------------|---------------|-------------|
| Mobile app shell, onboarding/profile, goals, exercise catalogue, workout builder/logging, basic nutrition logging, weight/progress history, bilingual-ready structure | AI assistant, food-photo recognition, social feed, battles, marketplace, payments, wearable integrations and coach dashboards | Simulated AI results, fake food recognition, fake coach profiles, fake bookings or fabricated analytics presented as real |

The first milestone should be a working foundation and one complete end-to-end user journey, not a large collection of unfinished screens.

---

## 01 — Identity and fitness profile

| Feature | Stage |
|---------|-------|
| Account creation | First release (auth provider undecided — see [decisions](../decisions/ARCHITECTURE_DECISIONS.md)) |
| Basic details: age/date-of-birth approach, sex where needed for calculations, height, current weight | First release |
| Primary goal: fat loss, muscle gain, recomposition, strength, general fitness, athletic performance | First release |
| Experience level: beginner, intermediate, advanced | First release |
| Training preferences: days per week, session length, equipment, training location | First release |
| Optional body composition: body-fat %, muscle mass, measurements, InBody scan | First release (optional fields; unknown values stay unknown) |
| Nutrition preferences, allergies and restrictions | Later |
| Progress photos | Later |
| Generated initial plan (energy target, macro guidance, training structure) | Later |

### Onboarding journey (target design)

1. Create an account (email, phone, Apple or Google sign-in).
2. Basic information.
3. Optional body-composition fields.
4. Primary goal.
5. Experience level.
6. Training preferences.
7. Nutrition preferences, allergies, restrictions.
8. Activity and lifestyle factors.
9. Initial plan.
10. Personalized dashboard with clear next actions.

**Rule:** If body-fat or muscle-mass data is unavailable, the app must still work. Mark unknown values as unknown rather than inventing them.

## 02 — Training system

| Feature | Stage |
|---------|-------|
| Exercise catalogue: search and filter by name, muscle group and equipment | First release |
| Exercise detail: instructions, equipment, difficulty, primary/secondary muscles | First release |
| Workout builder: create, edit and save templates; add and reorder exercises; set targets | First release |
| Workout logging: sets, reps, load (kg default), duration, rest timer, notes | First release |
| Workout history and session summary | First release |
| Personal records derived from saved sessions | First release |
| Exercise alternatives, form education, richer movement metadata | Later |
| Supersets, circuits, RPE/RIR, advanced periodization | Later |
| Volume trends, muscle-group frequency, strength estimates | Later |
| AI-assisted program creation and adaptive progression | Later (Stage 2) |

## 03 — Nutrition system

| Feature | Stage |
|---------|-------|
| Food search from a clearly labelled development dataset or approved data source | First release |
| Serving size and unit selection | First release |
| Log food to a meal and date; edit and delete entries | First release |
| Calories, protein, carbohydrates and fats with daily totals | First release |
| Source labelling: verified database, user-entered, estimate | First release |
| Daily targets with progress | Later |
| Hydration (water intake) logging | Later |
| Meal planning and suggestions | Later |
| Recipes | Later |
| Saudi and Middle Eastern dishes, local serving sizes, Arabic/English food names | Later (local food database) |
| Photo-assisted food logging with uncertainty display and user confirmation | Deferred → Stage 2 |

## 04 — AI fitness intelligence

All AI features are **Deferred** (Stage 2). Planned as one assistant experience with permissioned access to specialized tools:

- Fitness advisor
- Nutrition advisor
- Training analyst
- Progress analyst
- Personal planner

The AI must cite or summarize the app data it used, ask for missing information, and never present an uncertain inference as a diagnosis. See [SECURITY_AND_PRIVACY.md](../engineering/SECURITY_AND_PRIVACY.md#ai-and-food-photo-rules-later-phase).

## 05 — Progress and analytics

| Feature | Stage |
|---------|-------|
| Weight history over time | First release |
| Workout frequency and completed sessions | First release |
| Logged nutrition totals for selected days | First release |
| Optional body measurements when entered | First release |
| Body-fat and muscle-mass estimates, strength progression, nutrition adherence trends | Later |
| Optional steps / wearable activity data | Deferred → Stage 5 |
| Fitness Timeline (milestones, photos, records, achievements, goal changes) | Later |

**Rule:** Use only saved user data. Do not fill missing days with invented values.

## 06 — Social and community

All **Deferred** (Stage 3): public/private profiles, follows, optional sharing, comments, challenges and group challenges, achievements, Fitness Battles. Moderation and privacy controls are required. Competitions must not reward unsafe weight-loss rates, extreme restriction or training through injury.

## 07 — Professional marketplace

All **Deferred** (Stage 4): discovery and booking for in-person trainers, online coaches and nutrition professionals; professional onboarding, identity and qualification verification, reviews, payments and client permissions. Users choose what a coach can access; permissions are role- and purpose-limited, visible and revocable.

## 08 — Platform and monetization

| Feature | Stage |
|---------|-------|
| Authentication and server-side authorization | First release (provider undecided) |
| Arabic/English localization structure with RTL support | First release |
| Subscriptions and payments | Deferred |
| Notifications | Later |
| Moderation, support and administration | Later |

## Navigation concept

Five main destinations: **Home, Training, Nutrition, Community, Coaching**, plus a profile/settings entry point. In the first release, Community and Coaching exist only as placeholder destinations — no real social or marketplace functionality. Navigation must be validated with usability testing.
