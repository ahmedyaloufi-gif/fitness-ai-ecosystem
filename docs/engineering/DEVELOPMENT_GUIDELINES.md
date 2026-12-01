# Development Guidelines

> **Status:** These rules apply from the first line of application code. No application code exists yet.

Source: [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §1, §4–8, §10, §12–13.

## Golden rule

Inspect before changing files. Work on **one milestone at a time**. Require tests, a summary of changed files and any remaining risks. Review the diff before accepting changes. Do not try to build the whole ecosystem in one step.

## Engineering rules

- First inspect the repository and report what exists before editing.
- Ask questions only when a missing decision blocks safe implementation; otherwise state a reasonable assumption.
- Propose a short plan before substantial changes.
- Implement one small, coherent milestone at a time.
- Keep UI, domain logic, API and persistence concerns separated.
- Validate all API inputs and enforce authorization on the server.
- Never put secrets in source code or commit real `.env` files.
- Do not claim a feature works unless it is implemented and tested.
- Add tests for important business logic and API behavior.
- Run relevant tests, type checks and lint checks after changes.
- Do not delete or overwrite existing work without explaining why and getting approval.
- Avoid unnecessary dependencies and premature microservices.
- Make accessibility, loading, empty, error and offline/poor-network states part of the UI.
- Treat health-related and body-composition data as sensitive. Use data minimization and explicit permissions.
- AI must not diagnose, prescribe medical treatment or present uncertain estimates as facts.
- Do not show simulated AI results, fake food recognition, fake coach profiles, fake bookings or fabricated analytics as if they were real.
- Use only licensed exercise images and videos; do not scrape copyrighted media.
- Document food data source attribution and licensing requirements.

## Workflow for every feature

1. Create a Git branch for the milestone (for example, `feature/workout-logging`).
2. Give the AI coding assistant the relevant playbook prompt and ask it to inspect the current implementation first.
3. Review its proposed plan. Correct assumptions before implementation.
4. Implement only the agreed scope.
5. Run tests, type checks and linting; inspect the output yourself.
6. Review the Git diff. Look for unrelated changes, secrets, fake data and unsafe shortcuts.
7. Run the app on a simulator or physical device and manually test the full user journey.
8. Commit only when the milestone works. Use a descriptive commit message.
9. Update [PROJECT_CONTEXT.md](../PROJECT_CONTEXT.md) and the [README](../../README.md) with decisions and known limitations.

Before every push to this public repository, review the staged files for secrets and personal data (see [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md)).

## Task completion report

When a task is finished, report:

1. What changed.
2. Which files changed.
3. Commands run and whether they passed.
4. Known limitations and risks.
5. The exact next recommended task.

## Testing requirements

- **Unit tests** for domain logic (e.g. nutrition arithmetic, serving conversions, daily totals, set logging, workout completion, onboarding validation, search/filter logic).
- **API integration tests** for schema validation, core behavior and ownership/authorization.
- **A small set of mobile flow tests** for key user journeys.
- **Aggregation tests** for progress data covering missing data, duplicate timestamps and date-boundary cases.
- Type checking, linting and relevant tests must pass before a milestone is committed.

## Data and domain conventions

- Metric units internally; kg is the default load unit, designed for future unit preferences.
- Store timestamps consistently; display local time.
- Validate positive/non-negative values appropriately.
- Handle interrupted sessions and network errors safely; prevent accidental duplicate submissions.
- Derive personal records and analytics from saved data — never invent them or fill missing days.
- Distinguish verified database values, user-entered values, estimates and calculated summaries.

## Localization checklist

- Move user-facing strings into localization resources.
- Support English and Arabic text direction.
- Test RTL layout for navigation, forms, icons, charts and number/unit presentation.
- Use locale-aware date and number formatting.
- Keep stored units and dates canonical; localize only their presentation.
- Identify and fix any screen that breaks in Arabic.
- Do not machine-translate medical or safety-critical wording without review.

## Definition of done

- The user story works end-to-end on a real simulator or device.
- Data is persisted and can be retrieved after restarting the app.
- The server validates inputs and enforces user ownership.
- Loading, empty, error and retry states are handled.
- Important business logic has automated tests.
- Type checking, linting and relevant tests pass.
- No secrets or real user data are committed.
- The UI is usable with accessibility and localization basics.
- Known limitations are documented; no mock feature is represented as production functionality.

## Reusable feature prompt template

```text
Feature: [NAME]

User problem:
[What user problem does this solve?]

User story:
As a [type of user], I want to [action], so that [benefit].

Acceptance criteria:
1. [Observable behavior]
2. [Validation and edge cases]
3. [Loading, empty and error states]
4. [Permissions and data ownership]
5. [Accessibility/localization]

Constraints:
- Reuse existing architecture and components.
- Do not add unrelated features.
- Do not introduce new dependencies without explaining why.
- Do not use fake data outside an explicitly labelled development fixture.
- Add or update tests.

First inspect the existing implementation and propose a plan. Wait for approval before broad changes. After implementation, run checks and summarize files changed, test results and remaining limitations.
```

The milestone-specific prompts (Prompts 1–11) are in the [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §6.
