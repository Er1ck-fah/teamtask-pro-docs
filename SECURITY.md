# Security policy

## Reporting a vulnerability

**Do not open a public issue for a vulnerability.**

1. Open a private report: **Security** tab of this repository → **Report a vulnerability**.
2. Describe the affected component and version, the steps to reproduce and the impact you expect, in particular any cross-tenant access.
3. Do not access, change or keep data that is not yours.

Reports about tenant isolation, authentication, authorization or the audit log are handled first.

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Security design in brief

- **Sessions:** kept server-side in Redis and encrypted; the browser only holds an opaque `HttpOnly`, `Secure`, `SameSite=Lax` cookie. Sessions can be revoked on the server.
- **Authentication:** OIDC Authorization Code + PKCE, handled only by the BFF. TOTP is mandatory for tenant owners and admins.
- **Tenant isolation:** PostgreSQL Row-Level Security on every business table, driven by a signed tenant context.
- **Authorization:** relationship-based checks with OpenFGA on each resource; a tenant role never implies access to a resource. Errors deny access.
- **Files:** short-lived presigned URLs, server-generated keys, size and checksum verified after upload.
- **Audit:** append-only log, protected by database grants and triggers.

More context in the [architecture](docs/architecture.md).

## Français

N'ouvrez pas d'issue publique pour une vulnérabilité. Utilisez l'onglet **Security** de ce dépôt → **Report a vulnerability** : le signalement reste privé. Indiquez le composant et la version concernés, les étapes de reproduction et l'impact attendu, en particulier tout accès entre tenants. N'accédez pas à des données qui ne sont pas les vôtres. Seules les versions 1.0.x sont prises en charge.

## Deutsch

Bitte kein öffentliches Issue für eine Schwachstelle öffnen. Nutzen Sie den Tab **Security** dieses Repositorys → **Report a vulnerability**: Die Meldung bleibt vertraulich. Nennen Sie die betroffene Komponente und Version, die Schritte zur Reproduktion und die erwartete Auswirkung, insbesondere jeden mandantenübergreifenden Zugriff. Greifen Sie nicht auf fremde Daten zu. Unterstützt werden nur die Versionen 1.0.x.
