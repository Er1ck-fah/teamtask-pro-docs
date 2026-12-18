<div align="center">

# TeamTask Pro

**Multi-tenant B2B project management SaaS, built around strict tenant isolation and fine-grained authorization.**

**English** · [Français](README.fr.md) · [Deutsch](README.de.md)

![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20RLS-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-26-4D4D4D?logo=keycloak)
![OpenFGA](https://img.shields.io/badge/OpenFGA-ReBAC-0F766E)
![Kafka](https://img.shields.io/badge/Kafka-events-231F20?logo=apachekafka)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey)

<img src="docs/screenshots/task-detail.png" alt="Task detail panel" width="900">

</div>

> [!NOTE]
> Public documentation repository. The source code of TeamTask Pro is private.

## Contents

- [Why this project](#why-this-project)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Security model](#security-model)
- [Tech stack](#tech-stack)
- [Testing strategy](#testing-strategy)
- [Repository layout](#repository-layout)
- [Documentation](#documentation)
- [Project status and known limits](#project-status-and-known-limits)
- [License](#license)

## Why this project

TeamTask Pro is a collaborative work-management product (workspaces, projects, tasks, documents,
comments) in the spirit of Asana or Notion. The product surface is deliberately familiar; the
engineering is where the effort went. It is a reference implementation of the problems that make
B2B SaaS hard:

| Problem | Answer in TeamTask Pro |
|---|---|
| A bug in one query must never leak another customer's data | PostgreSQL **Row-Level Security** on every tenant table, driven by a **signed** tenant context; the application role has `NOBYPASSRLS` |
| Tenant roles are not resource permissions | **RBAC** (Keycloak roles) for tenant-level actions, **ReBAC** (OpenFGA) for every resource check. An `admin` gets no implicit access to a workspace |
| Tokens in the browser are an attack surface | **BFF pattern**: Authorization Code + PKCE handled server-side, tokens in Redis, an opaque `HttpOnly` cookie in the browser. A test scans HTML, storage and every response for JWTs |
| Distributed writes lose events | **Transactional outbox** per service, Kafka with an idempotent producer, at-least-once delivery, UUID v7 de-duplication |
| Auditors need a log nobody can rewrite | **Append-only audit** service: `INSERT`/`SELECT` grants only, plus statement-level triggers that reject `UPDATE`, `DELETE` and `TRUNCATE` |
| Isolation regressions are silent | **Cross-tenant tests** in every service, enforced by a CI guard that fails if one is missing or skipped |

## Features

**Work management**
- Workspaces and projects with per-resource sharing (`owner`, `editor`, `viewer`)
- Three methodologies per project: **Kanban** (WIP limits), **Scrum** (backlog, sprints, velocity) and **Design Thinking** (phase board)
- Board, list (sorting and bulk actions), calendar and documents views; drag and drop with mouse, touch and keyboard
- Task detail panel with comments, mentions, due dates and assignees; undo from toasts; inline editing
- "My work" home page and workspace dashboard (progress, overdue tasks, workload per member)
- Global search and command palette (`Ctrl+K`), results filtered by tenant **and** by permission; notification centre
- Documents on S3-compatible storage through presigned URLs, with per-plan quotas

**Organisation and administration**
- Multiple organisations per user, with an organisation picker at sign-in
- Mandatory **TOTP MFA** for tenant owners and admins
- Member management, role changes and an audit log viewer
- Subscription plans through Stripe, quotas enforced by the services
- Supervised **impersonation** for support agents: time-boxed, banner shown, sensitive actions refused, every action audited under the agent's name

**Experience**
- English and French interface, time zone, hour cycle and first day of week preferences
- Light and dark themes, responsive layout down to phone size, keyboard shortcuts (`?`)

## Screenshots

> Captured by the browser end-to-end suite on demo data, with the French interface, during development.
> The interface has been refined since (sidebar, task cards, list and calendar views, mobile layout).

| | |
|---|---|
| ![My work](docs/screenshots/my-work.png) **My work** | ![Kanban — WIP limit exceeded](docs/screenshots/kanban-wip-limit.png) **Kanban — WIP limit exceeded** |
| ![Scrum — active sprint and burndown](docs/screenshots/scrum-sprint.png) **Scrum — active sprint and burndown** | ![Scrum — velocity](docs/screenshots/scrum-velocity.png) **Scrum — velocity** |
| ![Design Thinking — one column per phase](docs/screenshots/design-thinking.png) **Design Thinking — one column per phase** | ![Global search — permission-aware](docs/screenshots/search.png) **Global search — permission-aware** |
| ![Notification centre](docs/screenshots/notifications.png) **Notification centre** | ![Audit log — owner only, MFA required](docs/screenshots/audit-log.png) **Audit log — owner only, MFA required** |
| ![Organisation switcher](docs/screenshots/organisation-switcher.png) **Organisation switcher** | ![Dark theme](docs/screenshots/dark-theme.png) **Dark theme** |

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>(opaque HttpOnly cookie only)"]

    subgraph Edge["apps/web — Next.js"]
        UI["React UI<br/>(App Router)"]
        BFF["BFF<br/>OIDC + PKCE, sessions,<br/>API gateway, CSRF"]
    end

    subgraph Services["NestJS services"]
        Identity["identity"]
        Projects["projects"]
        Collab["collaboration"]
        Files["files"]
        Search["search"]
        Billing["billing"]
        Audit["audit"]
    end

    Keycloak[("Keycloak<br/>OIDC, Organizations")]
    Redis[("Redis<br/>sessions, BullMQ")]
    FGA[("OpenFGA<br/>ReBAC")]
    PG[("PostgreSQL 16<br/>one DB per service, RLS")]
    Kafka{{"Kafka<br/>domain events"}}
    S3[("MinIO / S3")]
    Stripe["Stripe"]

    Browser --> UI --> BFF
    BFF <--> Keycloak
    BFF <--> Redis
    BFF -- "internal JWT (60 s)" --> Services
    Identity -- "Admin API (sole caller)" --> Keycloak
    Services -- "check / write tuples<br/>(packages/authz)" --> FGA
    Services --> PG
    Projects & Collab & Files & Identity -- "outbox" --> Kafka
    Kafka --> Search & Audit & Collab
    Files --> S3
    Billing <--> Stripe
```

**Key decisions** (more in [docs/architecture.md](docs/architecture.md)):

- **One identity of the tenant, end to end.** The tenant is a Keycloak *Organization*. The BFF extracts its UUID from the token, stores it in the server-side session and forwards it in a short-lived (60 s, HS256) internal JWT. Services never read a tenant from a URL, body or custom header.
- **Defence in depth for isolation.** The request context (`AsyncLocalStorage`) opens every transaction with a signed `app.tenant_id`; RLS policies verify the signature, so even raw SQL with a missing filter returns nothing from another tenant.
- **Authorization through a single package.** `packages/authz` wraps OpenFGA (`@RequireRelation(...)` guard, tenant-scoped object IDs, timeouts, fail-closed on errors → `503`). A lint rule forbids importing the OpenFGA SDK anywhere else.
- **Autonomous services.** Each service owns its database, migrations and Dockerfile; no service imports another's code. Communication goes through OpenAPI contracts or versioned events.
- **Shared service foundation.** `packages/service-kit` provides bootstrap, structured logging (pino), request IDs, the normalised error format `{ code, message, details? }` and health checks.

## Security model

| Concern | Control | Verified by |
|---|---|---|
| Session | Server-side session in Redis, opaque `HttpOnly; Secure; SameSite=Lax` cookie, server-side revocation | `no-token-leak`, `session-revocation` integration tests; browser e2e token scan |
| Authentication | OIDC Authorization Code + PKCE in the BFF only; TOTP MFA required for `owner`/`admin` | `auth-flow`, `multi-org-mfa` integration tests against a real Keycloak |
| Tenant isolation | RLS on every business table, signed tenant context, `NOBYPASSRLS` runtime role | Cross-tenant test per service (CI guard), RLS reference tests |
| Authorization | OpenFGA check on every business endpoint; no permission inherited from a tenant role | OpenFGA model tests, `403` tests per resource |
| Audit | Login, failed login, role change, deletion, impersonation and plan change published as events; append-only storage | Triggers tested even against the migrator role |
| Supply chain | `npm audit` gate with dated exceptions; pinned CLI versions | `dependency-audit` CI job |
| Web | OWASP ZAP baseline scan on an authenticated session; CSRF header on mutations | `zap` CI job |

How to report a vulnerability: [SECURITY.md](SECURITY.md).

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| BFF | Next.js route handlers and server actions, Redis sessions, BullMQ |
| Services | NestJS 11 on Node.js 22, Prisma 6 |
| Data | PostgreSQL 16 with Row-Level Security, one database per service |
| Identity | Keycloak 26 (OIDC, single realm with Organizations) |
| Authorization | OpenFGA (relationship-based access control) |
| Messaging | Kafka (KRaft), transactional outbox |
| Storage | S3-compatible (MinIO in development) |
| Billing | Stripe (stripe-mock in development) |
| Tests | Vitest, Testcontainers, Playwright, k6, OWASP ZAP |
| Delivery | Docker Compose (dev), GitHub Actions |

## Testing strategy

More than **2,000 test cases** across 220 test files. Every task ships with its tests; a task without them is considered incomplete.

| Level | Tooling | Scope |
|---|---|---|
| Unit | Vitest, Testing Library | Domain logic, React components |
| Integration | Vitest + Testcontainers | Each service against real PostgreSQL, Redis, OpenFGA, Kafka, Keycloak, MinIO |
| Authorization model | OpenFGA CLI | Invariants of `infra/openfga/model.fga` |
| End to end | Playwright | Production build of the web app, real Keycloak (MFA included) and real services |
| Load | k6 | Sign-in and BFF traffic, cross-tenant leak counter |
| Security | OWASP ZAP | Baseline scan on an authenticated session |

**CI pipeline**: workflow lint (actionlint) →
typecheck, lint and unit tests → cross-tenant guard → OpenFGA model tests → integration matrix
(one job per workspace, cached container images) → browser e2e → `npm audit` gate → ZAP scan.

## Repository layout

Layout of the private source repository:

```
apps/
  web/            Next.js frontend + BFF
  identity/       tenants, members, roles, impersonation (sole Keycloak Admin API caller)
  projects/       workspaces, projects, tasks, sprints
  collaboration/  comments, notifications
  files/          documents on S3
  search/         permission-aware full-text search
  billing/        plans, Stripe subscriptions, quotas
  audit/          append-only audit log
packages/
  authz/          OpenFGA client and guards (only entry point to OpenFGA)
  common/         logger, errors, shared utilities
  contracts/      types generated from OpenAPI
  db/             Prisma helpers, RLS SQL patterns
  events/         event envelope, catalogue, Kafka client, outbox
  service-kit/    NestJS service foundation
  ci-tools/       CI guards (cross-tenant tests, audit exceptions)
infra/            docker-compose, Keycloak realm, OpenFGA model
docs/             architecture, API and event contracts, screenshots
tasks/            one specification per delivered task
```

## Documentation

| Document | English | Français | Deutsch |
|---|---|---|---|
| Overview (this file) | [README](README.md) | [README.fr](README.fr.md) | [README.de](README.de.md) |
| Architecture | [architecture](docs/architecture.md) | [architecture.fr](docs/architecture.fr.md) | — |
| Security policy | [SECURITY](SECURITY.md) | [summary](SECURITY.md#français) | [summary](SECURITY.md#deutsch) |
| Changelog | [CHANGELOG](CHANGELOG.md) | — | — |

The API and event contracts, the developer guide and the task specifications stay in the private repository.

## Project status and known limits

Feature-complete for the scope described above and covered by CI. The most relevant known limits:

- **Not yet production-hardened infrastructure**: the repository targets a Docker Compose environment; there are no Kubernetes manifests, Terraform or managed-service configuration.
- **Load profile**: on the local profile, the BFF p95 latency (≈ 430 ms) is above the 300 ms target set for the k6 run; there were no 5xx errors and no cross-tenant leaks across ~7,000 requests.
- **Audit immutability** holds against the application and migration roles, not against a database superuser; an external WORM export is out of scope.
- **Search index** is fed by events: data created before the search service started needs a one-off `reindex`.
- The interface is available in English and French; German is offered for the documentation only.

## License

Copyright © 2026 Er1ck-fah. All rights reserved — see [LICENSE](LICENSE). This documentation may be read and linked to; reuse requires written permission. The software itself is not part of this repository.
