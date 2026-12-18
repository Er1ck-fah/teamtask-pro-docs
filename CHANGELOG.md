# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## 1.0.1 — 2026-12-18

Documentation and repository policy only: no change to the application, the services or the contracts.

## 1.0.0 — 2026-12-18

First release: the full multi-tenant platform, seven backend services and the web application.

### Platform and security

- Local environment with Docker Compose: PostgreSQL 16, Redis 7, Keycloak 26, OpenFGA, Kafka (KRaft), MinIO, stripe-mock, Mailpit; idempotent bootstrap and health-check scripts.
- BFF authentication: OIDC Authorization Code + PKCE, server-side sessions in Redis, opaque `HttpOnly` cookie, server-side revocation; no token ever reaches the browser.
- Tenant isolation with PostgreSQL Row-Level Security and a signed tenant context; dedicated `app_migrator`, `app_rw` and `app_relay` roles.
- Fine-grained authorization with OpenFGA through `packages/authz` (guard, tenant-scoped identifiers, fail-closed), with model tests.
- Organisation selection for multi-organisation users and mandatory TOTP MFA for owners and admins.
- BFF gateway to the backend services with short-lived internal JWTs and CSRF protection.
- Supervised support impersonation: time-boxed, visible banner, sensitive actions refused, fully audited.
- Hardening: Content Security Policy, OWASP ZAP baseline scan on an authenticated session, k6 load profile, `npm audit` gate with dated exceptions.

### Services

- **identity**: tenants, memberships and roles; sole caller of the Keycloak Admin API; Keycloak → OpenFGA → outbox sagas.
- **projects**: workspaces, projects and tasks; Kanban WIP limits; Scrum sprints, backlog and estimates; Design Thinking phases.
- **collaboration**: comments, mentions and notifications.
- **files**: documents on S3-compatible storage with presigned uploads and downloads.
- **search**: full-text search filtered by tenant and by permission, fed by events, with a reindex command.
- **billing**: plans, Stripe subscriptions and webhooks, quotas enforced by the other services.
- **audit**: event contract, transactional outbox, append-only audit log protected by grants and triggers.

### Web application

- Workspaces, projects, board, task detail panel, project documents and members.
- Board filters, drag and drop with mouse, touch and keyboard, undo from the toast, quick add, inline title editing.
- List view with sorting and bulk actions; calendar view; workspace dashboard.
- Scrum view with sprints, backlog, burndown and velocity; Design Thinking phase board.
- "My work" home page with groups and a due-date calendar; global search and command palette; notification centre.
- Settings: profile, members and roles, billing, audit log.
- English and French interface, localized dates, time zone, hour cycle and first day of week preferences.
- Dark theme, sidebar with favourites and recents, keyboard shortcuts, getting-started checklist with an example project, illustrated empty states, help and "what's new" panel, mobile layout.

### Quality

- More than 2,000 test cases: unit (Vitest), integration (Testcontainers), OpenFGA model, browser end to end (Playwright), load (k6) and security (ZAP).
- CI on GitHub Actions with a guard that requires an active cross-tenant test in every service.

### Known limits

See [Project status and known limits](README.md#project-status-and-known-limits).
