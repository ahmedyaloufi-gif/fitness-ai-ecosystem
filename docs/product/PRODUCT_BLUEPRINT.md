# Product Blueprint — Fitness Ecosystem

Product concept, feature architecture, user experience, business model and roadmap.

**Version 1.0** · 30 November 2026 (Public Repository Edition, updated 1 December 2026)
Source: [PRODUCT_BLUEPRINT.pdf](../source/PRODUCT_BLUEPRINT.pdf). The PDF is authoritative; this Markdown edition exists for readability and linking.

> **Status:** This blueprint describes the planned product. Nothing in it has been implemented yet.

---

## 1. Executive summary

The proposed product is an all-in-one fitness ecosystem for iOS and Android. It brings workout tracking, nutrition logging, AI assistance, progress analytics, social features and access to qualified human coaches into one connected application. The first market is Saudi Arabia, with international expansion as a later goal.

> **Product promise**
> Help a person move from a fitness goal to a practical plan, track what they actually do, understand their progress, and get the right level of help—from AI or a human professional—without juggling multiple apps.

## 2. Vision, audience and problem

### Vision

Become a trusted daily platform for managing an individual's fitness journey, from beginner fundamentals to advanced training and professional coaching.

### Target users

- Beginners who need guidance on training, food, consistency and what to do next.
- Intermediate gym users who want organized logs, better progress analysis and personalized recommendations.
- Advanced users and athletes who want detailed performance tracking and expert support.
- Fitness professionals who want to find clients and deliver coaching through the platform.

### Problems being addressed

- Fitness information and tracking are fragmented across multiple applications.
- Beginners often do not know how to turn a goal into a realistic training and nutrition routine.
- Generic AI advice does not account for a person's actual logged workouts, food intake and progress.
- Finding, evaluating and hiring a suitable trainer or nutrition professional can be difficult.
- Users may struggle to understand whether their habits are moving them toward their goals.

## 3. Product principles

- **Connected experience:** training, nutrition, body measurements and progress should inform one another.
- **Personalized intelligence:** AI recommendations should use the user's authorized data and clearly distinguish estimates from measured facts.
- **Human expertise:** AI supports—not replaces—qualified professionals, particularly for medical or clinical needs.
- **Beginner-friendly, advanced-capable:** simple entry points with deeper controls and analytics available when needed.
- **Trust and control:** privacy, consent, data accuracy and user control are foundational.

## 4. Product structure: eight modules

| # | Module | Scope |
|---|--------|-------|
| 01 | Identity and fitness profile | Account, personal details, goals, experience level, schedule, equipment, dietary preferences, body measurements and progress photos. |
| 02 | Training system | Exercise library, demonstrations, workout builder, routines, sets/reps/load logging, rest timer, personal records and training analytics. |
| 03 | Nutrition system | Food database, photo-assisted food logging, calories and macros, meal suggestions, water tracking, recipes and nutrition history. |
| 04 | AI fitness intelligence | Context-aware assistant for training, nutrition, progress interpretation, planning and explanations. |
| 05 | Progress and analytics | Weight, body composition, measurements, strength, consistency, nutrition adherence, trends and a chronological fitness timeline. |
| 06 | Social and community | Profiles, follow relationships, sharing, comments, group challenges, achievements and optional fitness battles. |
| 07 | Professional marketplace | Discovery and booking for in-person trainers, online coaches and nutrition professionals. |
| 08 | Platform and monetization | Authentication, permissions, subscriptions, payments, notifications, moderation, support and administration. |

## 5. Onboarding and first-use journey

The onboarding flow should gather enough information to create a useful starting experience without forcing a beginner to know every body-composition measurement.

1. Create an account using email, phone, Apple or Google sign-in.
2. Collect basic information: age, sex where needed for calculations, height and current weight.
3. Offer optional body-composition fields: body-fat percentage, muscle mass, measurements or an InBody scan.
4. Ask the user's primary goal: fat loss, muscle gain, recomposition, strength, general fitness or athletic performance.
5. Ask experience level: beginner, intermediate or advanced.
6. Collect training preferences: days per week, session length, available equipment and training location.
7. Collect nutrition preferences, allergies, restrictions and relevant food preferences.
8. Ask about general activity and lifestyle factors that affect planning.
9. Generate an initial plan: estimated energy target, macro guidance and a suggested training structure.
10. Open a personalized dashboard with clear next actions.

> **Onboarding rule**
> If body-fat or muscle-mass data is unavailable, the app must still work. Mark unknown values as unknown rather than inventing them. Explain that calorie and food-photo estimates are approximate and allow users to correct them.

## 6. Feature requirements by module

### 6.1 Training system

| Area | Initial capabilities | Later / advanced capabilities |
|------|----------------------|-------------------------------|
| Exercise library | Search, muscle groups, equipment, instructions, images/video, difficulty | Exercise alternatives, form education, richer movement metadata |
| Workout builder | Create, edit and save routines; add exercises and set targets | AI-assisted program creation and adaptive progression |
| Workout logging | Sets, reps, weight, duration, rest timer, notes | Supersets, circuits, RPE/RIR, advanced periodization |
| Performance | History and personal records | Volume trends, muscle-group frequency, strength estimates |

### 6.2 Nutrition system

| Area | Capabilities |
|------|--------------|
| Food logging | Search foods, select serving sizes, manually enter nutrition and save meals |
| Photo-assisted logging | Identify likely foods and estimate portions/macros; require user confirmation or correction |
| Daily targets | Calories, protein, carbohydrates and fats, with progress against targets |
| Meal planning | Suggested meals based on preferences and remaining targets |
| Hydration | Simple water intake logging |
| Localization | Saudi and Middle Eastern dishes, common ingredients, local serving sizes and Arabic/English food names |

Food-photo estimates are inherently uncertain. The interface should show that an estimate is an estimate, ask users to confirm portions and ingredients, and avoid false precision.

### 6.3 AI fitness intelligence

- **Fitness advisor:** explain exercises, training concepts and beginner questions.
- **Nutrition advisor:** explain calorie and macro targets and review logged intake.
- **Training analyst:** summarize logged training and identify patterns.
- **Progress analyst:** interpret trends while acknowledging missing or noisy data.
- **Personal planner:** help organize training and meal routines around the user's schedule.

Implementation principle: use one assistant experience with permissioned access to specialized tools and user data, rather than five disconnected chatbots. The AI should cite or summarize the app data it used, ask for missing information when needed, and never present an uncertain inference as a diagnosis.

### 6.4 Progress and analytics

- **Body:** weight, body-fat estimate, muscle-mass estimate and measurements.
- **Strength:** personal records, load/repetition history and exercise progression.
- **Nutrition:** calorie and macro trends and logging consistency.
- **Activity:** workouts completed, frequency and optional steps/wearable data.
- **Fitness Timeline:** dated milestones, progress photos, records, achievements and goal changes.

### 6.5 Social and community

- Customizable public/private profiles and follow relationships.
- Optional sharing of workouts, records and achievements.
- Challenges and group challenges with defined start/end dates and rules.
- Fitness Battles: consistency, steps, completed sessions or improvement in a selected lift.
- Avoid competitions that reward unsafe weight-loss rates, extreme restriction or training through injury.

### 6.6 Professional marketplace

| Category | User experience | Professional capabilities |
|----------|-----------------|---------------------------|
| In-person personal trainer | Search by city, gym, specialization, price, availability and reviews | Profile, qualifications, availability, services, bookings and client management |
| Online coach | Compare packages, subscribe, communicate and share selected progress | Remote programs, check-ins, messaging and progress review |
| Nutrition professional | Discover professionals, book consultations or purchase ongoing support | Qualifications, scope of service, meal-planning support and client communication |

Professional profiles should include identity, biography, qualifications, certifications, experience, specializations, languages, pricing, availability and reviews. Distinguish appropriately qualified dietitians from general nutrition coaches, and define permitted service scope.

Users should explicitly choose what information a coach can access. Permissions should be limited by role and purpose, visible to the user, and revocable.

## 7. Navigation concept

| Main destination | Purpose |
|------------------|---------|
| Home | Daily overview, targets, next actions, reminders and AI highlights |
| Training | Exercise library, routines, active workout and history |
| Nutrition | Food logging, photo scanner, meals, calories and macros |
| Community | Profiles, follows, challenges and battles |
| Coaching | Trainer and nutrition professional discovery, bookings and services |

Profile, settings, subscription, privacy controls and detailed analytics can be reached from the home/profile area. Navigation should be validated with usability testing rather than treated as final.

## 8. Subscription and revenue model

See [BUSINESS_MODEL.md](BUSINESS_MODEL.md).

## 9. Technical direction

See [TECH_STACK.md](../engineering/TECH_STACK.md) and [ARCHITECTURE.md](../engineering/ARCHITECTURE.md).

> **Architecture recommendation**
> Start with a modular monolith: one backend deployment with clearly separated modules (auth, profile, training, nutrition, AI, analytics, social, marketplace, payments and notifications). Avoid premature microservices.

## 10. Saudi-first considerations

- Arabic and English localization, including right-to-left layout testing.
- SAR currency, metric units, Asia/Riyadh time handling and Saudi city discovery.
- A useful local food database covering common Saudi and Middle Eastern meals.
- Review Saudi PDPL obligations and any relevant health-data requirements before collecting or processing personal data.
- Use data minimization, clear consent, access controls, encryption, retention/deletion policies and transparent privacy notices.
- Assess cross-border data transfers, cloud hosting and vendor contracts with qualified Saudi legal/privacy advice.
- Verify professional identity and qualifications and define what services each professional category may provide.
- Review consumer protection, marketplace terms, cancellations, refunds, payment and app-store requirements.

This section is a product-planning checklist, not legal advice. Obtain current legal and regulatory advice before launch.

## 11–13. Roadmap, success metrics and risks

See [PRODUCT_ROADMAP.md](PRODUCT_ROADMAP.md).

## 14. Decisions still open

The following choices have not yet been confirmed and should remain open until design and user research:

- Visual identity: dark premium, clean minimal, sporty bold or user-selectable light/dark themes.
- AI placement: dedicated assistant, contextual AI throughout the app, or both.
- Food logging emphasis: photo-first, database-first or balanced hybrid.
- Marketplace model: open verified marketplace, invite-only launch or selected partner gyms/coaches.
- Final product name, branding, subscription prices and launch timeline.

## 15. Recommended immediate next steps

1. Choose a temporary product name and create a PUBLIC GitHub repository named `fitness-ai-ecosystem`.
   Public repository checklist: publish only reviewed product and development documentation; never commit API keys, passwords, tokens, real `.env` files, signing credentials, personal data, private customer information or production database details. Keep `.env.example` limited to placeholder variable names.
2. Write and approve the first-release scope; do not build every future module.
3. Interview 8–15 target users in Saudi Arabia, including beginners and regular gym users.
4. Create user flows and low-fidelity screen designs for onboarding, home, training and nutrition.
5. Build the first mobile app shell and backend foundation.
6. Implement profile, exercise library and workout logging end-to-end.
7. Add basic nutrition logging and progress history.
8. Test with real users, fix friction and measure retention before adding complex AI or marketplace systems.

## Appendix — One-sentence product definition

An AI-powered, Saudi-first fitness ecosystem for iOS and Android that connects training, nutrition, progress tracking, community and qualified professional coaching in one personalized platform.
