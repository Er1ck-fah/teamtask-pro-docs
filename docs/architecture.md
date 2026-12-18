# Architecture

**English** · [Français](architecture.fr.md)

Public edition: the design and the reasons behind it. Contracts, configuration and operational notes stay in the private repository. The system diagram is in the [README](../README.md#architecture).

## 1. Tenant identity, end to end

A tenant is a Keycloak **organization**. Its UUID is the only value used for isolation; its alias is for display only.

| Step | Carrier |
|---|---|
| Keycloak → BFF | OIDC tokens |
| BFF session | server-side record in Redis |
| BFF → services | internal JWT, valid for 60 seconds, issued per request |
| Service → PostgreSQL | signed transaction setting, checked by the RLS policies |

A service never reads the tenant from a URL, a body or a custom header. One session belongs to one organization: switching ends the session and signs the user in again, so the tenant of a session is never rewritten.

## 2. Tenant isolation in PostgreSQL

Row-Level Security is the last line of defence: a query with a forgotten filter still cannot read or change another tenant's rows.

- **Separate roles.** Migrations and runtime use different roles. The runtime role owns nothing and cannot bypass RLS; a service refuses to start if its role is too powerful.
- **Signed context.** PostgreSQL lets any role change a custom setting, so the tenant identifier travels with an HMAC signature. The function used by the policies checks it with a key the runtime role cannot read.
- **Transaction scope.** The context is set with `SET LOCAL` semantics. It disappears at commit or rollback and cannot leak through the connection pool.
- **Fail closed.** Without a context, every query raises an error instead of returning rows.

```sql
ALTER TABLE t ENABLE ROW LEVEL SECURITY;
ALTER TABLE t FORCE ROW LEVEL SECURITY;
CREATE POLICY t_select ON t FOR SELECT TO app_rw
  USING (tenant_id = (SELECT current_tenant()));
-- one policy per command: INSERT, UPDATE and DELETE follow the same pattern
```

## 3. Authentication and sessions

- The BFF runs the OIDC Authorization Code flow with PKCE. Tokens stay on the server; the browser holds an opaque cookie.
- TOTP is mandatory for tenant owners and admins. Keycloak enforces it and the BFF checks the proof again.
- When a member is removed or changes role, their sessions are revoked through an event.
- The browser calls services only through the BFF gateway, which uses an allowlist of services and headers and requires a CSRF header on writes.

## 4. Authorization

| | RBAC (Keycloak) | ReBAC (OpenFGA) |
|---|---|---|
| Covers | tenant-level actions: invite, manage billing | each workspace, project, task and document |
| Source | `owner`, `admin`, `member`, `guest` | relationship tuples |

**A tenant role never gives access to a resource.** An admin sees a workspace only if a relationship says so. Model tests lock this rule.

Every check goes through one shared package. Object identifiers are scoped to the tenant of the request, so a check cannot target another tenant. Only an explicit "allowed" grants access; if OpenFGA is slow or unreachable, the answer is `503`, never a default permission.

## 5. Events and audit

- **Transactional outbox.** An event is written in the same transaction as the business change, then relayed to Kafka. A rollback publishes nothing; a broker outage only delays delivery.
- **At-least-once delivery.** Each event has a UUID v7 used for de-duplication.
- **No sensitive text.** Events carry identifiers, not titles, file names or secrets.
- **Append-only audit.** The runtime role can only insert and read. Statement-level triggers reject `UPDATE`, `DELETE` and `TRUNCATE`, even from the migration role.

## 6. Writes across several systems

No transaction covers Keycloak, OpenFGA and PostgreSQL together. The identity service runs such writes as **sagas**: each step is journaled before it runs, a failure compensates the steps in reverse order, and a recovery job resumes unfinished sagas. Compensations are idempotent and never delete a resource the saga did not create.

## 7. Services

| Service | Responsibility | Notable decision |
|---|---|---|
| identity | tenants, members, roles, impersonation | the only caller of the Keycloak Admin API |
| projects | workspaces, projects, tasks, sprints | a WIP limit warns, it never blocks; changing method deletes nothing |
| collaboration | comments, mentions, notifications | notifications are derived from events |
| files | documents on S3 | file content never goes through the BFF |
| search | full-text search | PostgreSQL full-text, no extra search engine |
| billing | plans, subscriptions, quotas | only a signed Stripe webhook changes a plan |
| audit | audit log | consumes every event of the catalogue |

Each service owns its database, migrations and Dockerfile. None imports another's code. A shared foundation provides authentication, logging, request identifiers, error format and health checks.

### Files

The browser uploads directly to storage with a short-lived presigned request that fixes the key, type and exact size. On completion, the service copies the object to its final key, verifies size and SHA-256 on the copy, and only then makes the document available. The upload URL can therefore never replace verified content.

### Search

An event only says which resource changed; the search service reads the current text again from its owner. Replayed or out-of-order events give the same index. Permissions are not stored in the index: each candidate is checked at query time, before counting and pagination, so a revoked access disappears from the next search.

### Billing

The browser's return from Stripe proves nothing. The plan changes only after a webhook whose signature is verified on the raw body, applied once, in one transaction. The tenant is found in the database, never read from the webhook.

### Support impersonation

A support agent with a second factor can act for a user for 15 minutes at most. A banner stays visible, the user is notified, deletions and sensitive actions are refused, and every event names the agent as its author. This attribution is done in the shared foundation, so no service can forget it.

## 8. Quality gates

- Every service must have an active cross-tenant test; CI fails if one is missing or skipped.
- Integration tests run against real PostgreSQL, Redis, Keycloak, OpenFGA, Kafka and MinIO containers.
- A lint rule forbids direct use of the OpenFGA SDK and of the Keycloak Admin API outside their owner.
- The authorization model has its own tests.
