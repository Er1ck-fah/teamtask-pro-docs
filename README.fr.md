<div align="center">

# TeamTask Pro

**SaaS B2B multi-tenant de gestion de projet, conçu autour d'une isolation stricte des tenants et d'une autorisation fine.**

[English](README.md) · **Français** · [Deutsch](README.de.md)

![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20RLS-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-26-4D4D4D?logo=keycloak)
![OpenFGA](https://img.shields.io/badge/OpenFGA-ReBAC-0F766E)
![Kafka](https://img.shields.io/badge/Kafka-events-231F20?logo=apachekafka)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey)

<img src="docs/screenshots/task-detail.png" alt="Volet de détail d’une tâche" width="900">

</div>

> [!NOTE]
> Dépôt public de documentation. Le code source de TeamTask Pro est privé.

## Sommaire

- [Pourquoi ce projet](#pourquoi-ce-projet)
- [Fonctionnalités](#fonctionnalités)
- [Captures d'écran](#captures-décran)
- [Architecture](#architecture)
- [Modèle de sécurité](#modèle-de-sécurité)
- [Stack technique](#stack-technique)
- [Stratégie de test](#stratégie-de-test)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Documentation](#documentation)
- [État du projet et limites connues](#état-du-projet-et-limites-connues)
- [Licence](#licence)

## Pourquoi ce projet

TeamTask Pro est un outil de gestion du travail collaboratif (workspaces, projets, tâches,
documents, commentaires) dans l'esprit d'Asana ou de Notion. Le périmètre fonctionnel est
volontairement familier : l'effort porte sur l'ingénierie. C'est une implémentation de référence
des problèmes qui rendent un SaaS B2B difficile :

| Problème | Réponse de TeamTask Pro |
|---|---|
| Un bug dans une requête ne doit jamais exposer les données d'un autre client | **Row-Level Security** PostgreSQL sur chaque table métier, pilotée par un contexte tenant **signé** ; le rôle applicatif est `NOBYPASSRLS` |
| Un rôle de tenant n'est pas une permission sur une ressource | **RBAC** (rôles Keycloak) pour les actions au niveau du tenant, **ReBAC** (OpenFGA) pour chaque ressource. Un `admin` n'a aucun accès implicite à un workspace |
| Des jetons dans le navigateur sont une surface d'attaque | **Patron BFF** : Authorization Code + PKCE côté serveur, jetons dans Redis, cookie opaque `HttpOnly` côté navigateur. Un test cherche des JWT dans le HTML, les stockages et chaque réponse |
| Les écritures distribuées perdent des événements | **Outbox transactionnelle** par service, Kafka avec producteur idempotent, livraison au moins une fois, déduplication par UUID v7 |
| Les auditeurs veulent un journal que personne ne peut réécrire | Service d'**audit append-only** : droits `INSERT`/`SELECT` seulement, et triggers au niveau instruction qui refusent `UPDATE`, `DELETE` et `TRUNCATE` |
| Les régressions d'isolation passent inaperçues | **Tests cross-tenant** dans chaque service, imposés par une garde CI qui échoue si l'un manque ou est désactivé |

## Fonctionnalités

**Gestion du travail**
- Workspaces et projets avec partage par ressource (`owner`, `editor`, `viewer`)
- Trois méthodes par projet : **Kanban** (limites d'en-cours), **Scrum** (backlog, sprints, vélocité) et **Design Thinking** (tableau par phase)
- Vues tableau, liste (tri et actions groupées), calendrier et documents ; glisser-déposer à la souris, au toucher et au clavier
- Volet de détail d'une tâche : commentaires, mentions, échéance, assigné ; annulation depuis les notifications ; édition en place
- Page d'accueil « Mon travail » et tableau de bord du workspace (avancement, retards, charge par personne)
- Recherche globale et palette de commandes (`Ctrl+K`), résultats filtrés par tenant **et** par droits ; centre de notifications
- Documents sur stockage compatible S3 par URL présignées, avec quotas par plan

**Organisation et administration**
- Plusieurs organisations par utilisateur, choix de l'organisation à la connexion
- **MFA TOTP** obligatoire pour les owners et admins de tenant
- Gestion des membres, changement de rôle et consultation du journal d'audit
- Abonnements via Stripe, quotas appliqués par les services
- **Impersonation** encadrée pour le support : durée limitée, bannière affichée, actions sensibles refusées, chaque action auditée au nom de l'agent

**Expérience**
- Interface en anglais et en français ; préférences de fuseau horaire, format horaire et premier jour de la semaine
- Thèmes clair et sombre, affichage adapté jusqu'au téléphone, raccourcis clavier (`?`)

## Captures d'écran

> Capturées par la suite bout-en-bout navigateur sur des données de démonstration, pendant le développement.
> L'interface a été affinée depuis (barre latérale, cartes de tâche, vues liste et calendrier, affichage mobile).

| | |
|---|---|
| ![Mon travail](docs/screenshots/my-work.png) **Mon travail** | ![Kanban — limite d’en-cours dépassée](docs/screenshots/kanban-wip-limit.png) **Kanban — limite d’en-cours dépassée** |
| ![Scrum — sprint en cours et courbe d’avancement](docs/screenshots/scrum-sprint.png) **Scrum — sprint en cours et courbe d’avancement** | ![Scrum — vélocité](docs/screenshots/scrum-velocity.png) **Scrum — vélocité** |
| ![Design Thinking — une colonne par phase](docs/screenshots/design-thinking.png) **Design Thinking — une colonne par phase** | ![Recherche globale — filtrée par droits](docs/screenshots/search.png) **Recherche globale — filtrée par droits** |
| ![Centre de notifications](docs/screenshots/notifications.png) **Centre de notifications** | ![Journal d’audit — propriétaire seulement, MFA exigée](docs/screenshots/audit-log.png) **Journal d’audit — propriétaire seulement, MFA exigée** |
| ![Changement d’organisation](docs/screenshots/organisation-switcher.png) **Changement d’organisation** | ![Thème sombre](docs/screenshots/dark-theme.png) **Thème sombre** |

## Architecture

```mermaid
flowchart LR
    Browser["Navigateur<br/>(cookie HttpOnly opaque seulement)"]

    subgraph Edge["apps/web — Next.js"]
        UI["Interface React<br/>(App Router)"]
        BFF["BFF<br/>OIDC + PKCE, sessions,<br/>passerelle d'API, CSRF"]
    end

    subgraph Services["Services NestJS"]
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
    PG[("PostgreSQL 16<br/>une base par service, RLS")]
    Kafka{{"Kafka<br/>événements métier"}}
    S3[("MinIO / S3")]
    Stripe["Stripe"]

    Browser --> UI --> BFF
    BFF <--> Keycloak
    BFF <--> Redis
    BFF -- "JWT interne (60 s)" --> Services
    Identity -- "API Admin (seul appelant)" --> Keycloak
    Services -- "checks / tuples<br/>(packages/authz)" --> FGA
    Services --> PG
    Projects & Collab & Files & Identity -- "outbox" --> Kafka
    Kafka --> Search & Audit & Collab
    Files --> S3
    Billing <--> Stripe
```

**Décisions clés** (détails dans [docs/architecture.fr.md](docs/architecture.fr.md)) :

- **Une seule identité du tenant, de bout en bout.** Le tenant est une *Organization* Keycloak. Le BFF extrait son UUID du jeton, le garde dans la session côté serveur et le transmet dans un JWT interne de courte durée (60 s, HS256). Un service ne lit jamais le tenant dans une URL, un corps ou un en-tête personnalisé.
- **Défense en profondeur pour l'isolation.** Le contexte de requête (`AsyncLocalStorage`) ouvre chaque transaction avec un `app.tenant_id` signé ; les politiques RLS vérifient la signature : même du SQL brut sans filtre ne renvoie rien d'un autre tenant.
- **Autorisation par un package unique.** `packages/authz` encapsule OpenFGA (guard `@RequireRelation(...)`, identifiants d'objets bornés au tenant, délais, refus par défaut en cas d'erreur → `503`). Une règle de lint interdit d'importer le SDK OpenFGA ailleurs.
- **Services autonomes.** Chaque service possède sa base, ses migrations et son Dockerfile ; aucun n'importe le code d'un autre. La communication passe par des contrats OpenAPI ou des événements versionnés.
- **Socle commun des services.** `packages/service-kit` fournit le démarrage, les logs structurés (pino), les identifiants de requête, le format d'erreur normalisé `{ code, message, details? }` et les healthchecks.

## Modèle de sécurité

| Sujet | Contrôle | Vérifié par |
|---|---|---|
| Session | Session côté serveur dans Redis, cookie opaque `HttpOnly; Secure; SameSite=Lax`, révocation côté serveur | Tests d'intégration `no-token-leak`, `session-revocation` ; recherche de jetons dans le navigateur (e2e) |
| Authentification | OIDC Authorization Code + PKCE dans le BFF seulement ; MFA TOTP obligatoire pour `owner`/`admin` | Tests d'intégration `auth-flow`, `multi-org-mfa` sur un vrai Keycloak |
| Isolation des tenants | RLS sur chaque table métier, contexte tenant signé, rôle d'exécution `NOBYPASSRLS` | Un test cross-tenant par service (garde CI), tests de référence RLS |
| Autorisation | Check OpenFGA sur chaque endpoint métier ; aucune permission héritée d'un rôle de tenant | Tests du modèle OpenFGA, tests `403` par ressource |
| Audit | Connexion, échec de connexion, changement de rôle, suppression, impersonation et changement de plan publiés en événements ; stockage append-only | Triggers testés y compris contre le rôle de migration |
| Chaîne d'approvisionnement | Barrière `npm audit` avec exceptions datées ; versions d'outils épinglées | Job CI `dependency-audit` |
| Web | Scan OWASP ZAP baseline sur une session authentifiée ; en-tête CSRF sur les écritures | Job CI `zap` |

Signaler une vulnérabilité : voir [SECURITY.md](SECURITY.md#français).

## Stack technique

| Couche | Technologie |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| BFF | Route handlers et server actions Next.js, sessions Redis, BullMQ |
| Services | NestJS 11 sur Node.js 22, Prisma 6 |
| Données | PostgreSQL 16 avec Row-Level Security, une base par service |
| Identité | Keycloak 26 (OIDC, un realm avec Organizations) |
| Autorisation | OpenFGA (contrôle d'accès par relations) |
| Messagerie | Kafka (KRaft), outbox transactionnelle |
| Stockage | Compatible S3 (MinIO en développement) |
| Facturation | Stripe (stripe-mock en développement) |
| Tests | Vitest, Testcontainers, Playwright, k6, OWASP ZAP |
| Livraison | Docker Compose (dev), GitHub Actions |

## Stratégie de test

Plus de **2 000 cas de test** répartis dans 220 fichiers. Chaque tâche est livrée avec ses tests ; une tâche sans tests est considérée incomplète.

| Niveau | Outils | Portée |
|---|---|---|
| Unitaire | Vitest, Testing Library | Logique métier, composants React |
| Intégration | Vitest + Testcontainers | Chaque service contre de vrais PostgreSQL, Redis, OpenFGA, Kafka, Keycloak, MinIO |
| Modèle d'autorisation | CLI OpenFGA | Invariants de `infra/openfga/model.fga` |
| Bout en bout | Playwright | Build de production de l'application web, vrai Keycloak (MFA comprise) et vrais services |
| Charge | k6 | Connexion et trafic du BFF, compteur de fuites entre tenants |
| Sécurité | OWASP ZAP | Scan baseline sur une session authentifiée |

**Pipeline CI** : lint des workflows (actionlint) →
typecheck, lint et tests unitaires → garde cross-tenant → tests du modèle OpenFGA → matrice
d'intégration (un job par workspace, images de conteneurs en cache) → e2e navigateur → barrière
`npm audit` → scan ZAP.

## Organisation du dépôt

Arborescence du dépôt source privé :

```
apps/
  web/            frontend Next.js + BFF
  identity/       tenants, membres, rôles, impersonation (seul appelant de l'API Admin Keycloak)
  projects/       workspaces, projets, tâches, sprints
  collaboration/  commentaires, notifications
  files/          documents sur S3
  search/         recherche plein texte filtrée par droits
  billing/        plans, abonnements Stripe, quotas
  audit/          journal d'audit append-only
packages/
  authz/          client OpenFGA et guards (seul point d'accès à OpenFGA)
  common/         logger, erreurs, utilitaires partagés
  contracts/      types générés depuis OpenAPI
  db/             helpers Prisma, patrons SQL RLS
  events/         enveloppe et catalogue d'événements, client Kafka, outbox
  service-kit/    socle des services NestJS
  ci-tools/       gardes CI (tests cross-tenant, exceptions d'audit)
infra/            docker-compose, realm Keycloak, modèle OpenFGA
docs/             architecture, contrats d'API et d'événements, captures
tasks/            une spécification par tâche livrée
```

## Documentation

| Document | Français | English | Deutsch |
|---|---|---|---|
| Présentation (ce fichier) | [README.fr](README.fr.md) | [README](README.md) | [README.de](README.de.md) |
| Architecture | [architecture.fr](docs/architecture.fr.md) | [architecture](docs/architecture.md) | — |
| Politique de sécurité | [résumé](SECURITY.md#français) | [SECURITY](SECURITY.md) | [résumé](SECURITY.md#deutsch) |
| Historique des versions | — | [CHANGELOG](CHANGELOG.md) | — |

Les contrats d'API et d'événements, le guide de développement et les spécifications de tâches restent dans le dépôt privé.

## État du projet et limites connues

Le périmètre décrit ci-dessus est complet et couvert par la CI. Principales limites connues :

- **Infrastructure pas encore durcie pour la production** : le dépôt cible un environnement Docker Compose ; pas de manifestes Kubernetes, de Terraform ni de configuration de services managés.
- **Profil de charge** : sur le profil local, le p95 du BFF (≈ 430 ms) dépasse l'objectif de 300 ms fixé pour le run k6 ; aucune erreur 5xx ni fuite entre tenants sur environ 7 000 requêtes.
- **Immuabilité de l'audit** garantie face aux rôles applicatif et de migration, pas face à un superutilisateur PostgreSQL ; un export externe WORM est hors périmètre.
- **Index de recherche** alimenté par les événements : les données antérieures au démarrage du service de recherche demandent un `reindex` ponctuel.
- L'interface existe en anglais et en français ; l'allemand n'est proposé que pour la documentation.

## Licence

Copyright © 2026 Er1ck-fah. Tous droits réservés — voir [LICENSE](LICENSE) (en anglais). Cette documentation peut être lue et citée par un lien ; toute réutilisation demande une autorisation écrite. Le logiciel lui-même ne fait pas partie de ce dépôt.
