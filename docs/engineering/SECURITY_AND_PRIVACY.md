# Security and Privacy

> **Status:** Requirements and principles. No system exists yet that processes user data.
>
> This is an engineering checklist, **not legal advice**. Obtain current Saudi legal and privacy review before launch.

Sources: [Product Blueprint](../source/PRODUCT_BLUEPRINT.pdf) §3, §6.6, §10, §13, §15 and [Codex Development Playbook](../source/CODEX_DEVELOPMENT_PLAYBOOK.pdf) §4–5, §9–10, §12.

## Public repository rules

This repository is **public** so it can be selected by an external GitHub-connected application. Before every push, review the staged files.

**Never commit:**

- API keys, passwords or access tokens
- Real `.env` files (only `.env.example` with placeholder values)
- Signing credentials (keystores, certificates, provisioning profiles)
- Personal data or private customer information
- Production database URLs or credentials
- Confidential operational or commercial information

Also keep API keys, database passwords, signing credentials and user data **out of prompts** given to AI coding assistants.

Public visibility does not make the project open source. **No license has been selected**; licensing stays undecided until the owner decides.

## Sensitive data

- Treat body measurements, progress photos and health-related logs as **sensitive**.
- Collect the minimum information needed and explain the purpose at collection time.
- Use a privacy-conscious approach to age/date of birth; collect sex only where needed for calculations.
- Optional fields stay optional; unknown values are stored as unknown, never invented.

## Application security requirements

- User authentication, server-side authorization and per-user (tenant) data isolation.
- Validate all API inputs; consistent error responses that do not leak internals.
- Encryption in transit and at rest; restrict production access.
- Never log passwords, tokens, food photos or sensitive profile values unnecessarily.
- Role-based permissions and audit trails for access to sensitive data.
- Run development migrations and tests only against a local development database. Never connect to production from development.
- Never seed fake production users or real personal data; development fixtures must be clearly labelled.

## User control

- Clear privacy notices, consent/permission controls and data-rights workflows.
- Defined retention, export and deletion behavior.
- Coach access (later): users explicitly choose what a coach can see; permissions are limited by role and purpose, visible to the user and revocable.

## AI and food-photo rules (later phase)

- Use deterministic, tested code for calorie/macro arithmetic; do not rely on an LLM for final arithmetic.
- Food image recognition returns candidate foods, estimated portion ranges, confidence/uncertainty and questions for the user.
- Require user confirmation before saving a photo-derived food log.
- Store the source of each nutrition value: verified database, user-entered, label-derived or AI-estimated.
- AI must not diagnose conditions, prescribe treatment or recommend extreme diets, and must not present uncertain estimates as facts.
- AI data access is permissioned, purpose-limited and auditable.
- Do not send identifiable or sensitive user data to third-party AI providers without an appropriate legal basis, disclosures and safeguards.
- Mitigate unsafe or overconfident advice with guardrails, clear scope, expert-reviewed content and escalation to qualified professionals.

## Community safety (later phase)

- Moderation and privacy controls are required before social features launch.
- Do not run competitions that reward unsafe weight-loss rates, extreme restriction or training through injury.

## Saudi launch checklist

- Review Saudi PDPL obligations and any relevant health-data requirements before collecting or processing personal data.
- Use data minimization, clear consent, access controls, encryption, retention/deletion policies and transparent privacy notices.
- Assess cross-border data transfers, cloud hosting and vendor contracts with qualified Saudi legal/privacy advice.
- Verify professional identity and qualifications and define what services each professional category may provide (distinguish qualified dietitians from general nutrition coaches).
- Review consumer protection, marketplace terms, cancellations, refunds, payment and app-store requirements.
- Establish complaint and refund processes for marketplace services.
