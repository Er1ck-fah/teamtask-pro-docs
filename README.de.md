<div align="center">

# TeamTask Pro

**Mandantenfähiges B2B-SaaS für Projektmanagement – gebaut um strikte Mandantentrennung und feingranulare Autorisierung.**

[English](README.md) · [Français](README.fr.md) · **Deutsch**

![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20RLS-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-26-4D4D4D?logo=keycloak)
![OpenFGA](https://img.shields.io/badge/OpenFGA-ReBAC-0F766E)
![Kafka](https://img.shields.io/badge/Kafka-events-231F20?logo=apachekafka)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey)

<img src="docs/screenshots/task-detail.png" alt="Detailbereich einer Aufgabe" width="900">

</div>

> [!NOTE]
> Öffentliches Dokumentations-Repository. Der Quellcode von TeamTask Pro ist privat.

## Inhalt

- [Warum dieses Projekt](#warum-dieses-projekt)
- [Funktionen](#funktionen)
- [Screenshots](#screenshots)
- [Architektur](#architektur)
- [Sicherheitsmodell](#sicherheitsmodell)
- [Tech-Stack](#tech-stack)
- [Teststrategie](#teststrategie)
- [Aufbau des Repositorys](#aufbau-des-repositorys)
- [Dokumentation](#dokumentation)
- [Projektstatus und bekannte Grenzen](#projektstatus-und-bekannte-grenzen)
- [Lizenz](#lizenz)

## Warum dieses Projekt

TeamTask Pro ist ein Werkzeug für kollaboratives Arbeitsmanagement (Workspaces, Projekte, Aufgaben,
Dokumente, Kommentare) im Stil von Asana oder Notion. Der Funktionsumfang ist bewusst vertraut;
der Aufwand steckt in der Technik. Das Projekt ist eine Referenzimplementierung für die Probleme,
die B2B-SaaS schwierig machen:

| Problem | Antwort in TeamTask Pro |
|---|---|
| Ein Fehler in einer Abfrage darf niemals Daten eines anderen Kunden preisgeben | PostgreSQL **Row-Level Security** auf jeder Fachtabelle, gesteuert durch einen **signierten** Mandantenkontext; die Anwendungsrolle ist `NOBYPASSRLS` |
| Eine Mandantenrolle ist keine Berechtigung auf eine Ressource | **RBAC** (Keycloak-Rollen) für Aktionen auf Mandantenebene, **ReBAC** (OpenFGA) für jede Ressourcenprüfung. Ein `admin` erhält keinen impliziten Zugriff auf einen Workspace |
| Tokens im Browser sind eine Angriffsfläche | **BFF-Muster**: Authorization Code + PKCE serverseitig, Tokens in Redis, im Browser nur ein opakes `HttpOnly`-Cookie. Ein Test durchsucht HTML, Browser-Speicher und jede Antwort nach JWTs |
| Verteilte Schreibvorgänge verlieren Events | **Transactional Outbox** pro Service, Kafka mit idempotentem Producer, At-least-once-Zustellung, Deduplizierung über UUID v7 |
| Prüfer brauchen ein Protokoll, das niemand umschreiben kann | **Append-only-Audit**-Service: nur `INSERT`/`SELECT`-Rechte, dazu Trigger auf Anweisungsebene, die `UPDATE`, `DELETE` und `TRUNCATE` ablehnen |
| Regressionen bei der Isolation bleiben unbemerkt | **Mandantenübergreifende Tests** in jedem Service, erzwungen durch einen CI-Guard, der fehlschlägt, wenn einer fehlt oder übersprungen wird |

## Funktionen

**Arbeitsmanagement**
- Workspaces und Projekte mit Freigabe pro Ressource (`owner`, `editor`, `viewer`)
- Drei Methoden pro Projekt: **Kanban** (WIP-Limits), **Scrum** (Backlog, Sprints, Velocity) und **Design Thinking** (Board nach Phasen)
- Board-, Listen- (Sortierung, Sammelaktionen), Kalender- und Dokumentansicht; Drag & Drop per Maus, Touch und Tastatur
- Detailbereich einer Aufgabe mit Kommentaren, Erwähnungen, Fälligkeit und Zuständigen; Rückgängig über Hinweise; Bearbeitung direkt im Titel
- Startseite „Meine Arbeit“ und Workspace-Dashboard (Fortschritt, überfällige Aufgaben, Auslastung pro Person)
- Globale Suche und Befehlspalette (`Ctrl+K`), Ergebnisse gefiltert nach Mandant **und** Berechtigung; Benachrichtigungszentrale
- Dokumente auf S3-kompatiblem Speicher über vorsignierte URLs, mit Kontingenten je Tarif

**Organisation und Administration**
- Mehrere Organisationen pro Benutzer, Auswahl der Organisation bei der Anmeldung
- Verpflichtende **TOTP-MFA** für Owner und Admins eines Mandanten
- Mitgliederverwaltung, Rollenwechsel und Einsicht in das Audit-Protokoll
- Abonnements über Stripe, Kontingente werden von den Services durchgesetzt
- Kontrollierte **Impersonation** für den Support: zeitlich begrenzt, sichtbares Banner, sensible Aktionen gesperrt, jede Aktion im Namen des Agenten protokolliert

**Bedienung**
- Oberfläche auf Englisch und Französisch; Einstellungen für Zeitzone, Uhrzeitformat und ersten Wochentag
- Helles und dunkles Design, responsives Layout bis zur Smartphone-Größe, Tastenkürzel (`?`)

## Screenshots

> Aufgenommen von der Browser-End-to-End-Suite mit Demodaten während der Entwicklung, mit französischer Oberfläche.
> Die Oberfläche wurde seitdem überarbeitet (Seitenleiste, Aufgabenkarten, Listen- und Kalenderansicht, Mobil-Layout).

| | |
|---|---|
| ![Meine Arbeit](docs/screenshots/my-work.png) **Meine Arbeit** | ![Kanban – WIP-Limit überschritten](docs/screenshots/kanban-wip-limit.png) **Kanban – WIP-Limit überschritten** |
| ![Scrum – laufender Sprint und Burndown](docs/screenshots/scrum-sprint.png) **Scrum – laufender Sprint und Burndown** | ![Scrum – Velocity](docs/screenshots/scrum-velocity.png) **Scrum – Velocity** |
| ![Design Thinking – eine Spalte pro Phase](docs/screenshots/design-thinking.png) **Design Thinking – eine Spalte pro Phase** | ![Globale Suche – berechtigungsabhängig](docs/screenshots/search.png) **Globale Suche – berechtigungsabhängig** |
| ![Benachrichtigungszentrale](docs/screenshots/notifications.png) **Benachrichtigungszentrale** | ![Audit-Protokoll – nur Owner, MFA erforderlich](docs/screenshots/audit-log.png) **Audit-Protokoll – nur Owner, MFA erforderlich** |
| ![Wechsel der Organisation](docs/screenshots/organisation-switcher.png) **Wechsel der Organisation** | ![Dunkles Design](docs/screenshots/dark-theme.png) **Dunkles Design** |

## Architektur

```mermaid
flowchart LR
    Browser["Browser<br/>(nur opakes HttpOnly-Cookie)"]

    subgraph Edge["apps/web — Next.js"]
        UI["React-Oberfläche<br/>(App Router)"]
        BFF["BFF<br/>OIDC + PKCE, Sessions,<br/>API-Gateway, CSRF"]
    end

    subgraph Services["NestJS-Services"]
        Identity["identity"]
        Projects["projects"]
        Collab["collaboration"]
        Files["files"]
        Search["search"]
        Billing["billing"]
        Audit["audit"]
    end

    Keycloak[("Keycloak<br/>OIDC, Organizations")]
    Redis[("Redis<br/>Sessions, BullMQ")]
    FGA[("OpenFGA<br/>ReBAC")]
    PG[("PostgreSQL 16<br/>eine DB pro Service, RLS")]
    Kafka{{"Kafka<br/>Domain-Events"}}
    S3[("MinIO / S3")]
    Stripe["Stripe"]

    Browser --> UI --> BFF
    BFF <--> Keycloak
    BFF <--> Redis
    BFF -- "interner JWT (60 s)" --> Services
    Identity -- "Admin-API (einziger Aufrufer)" --> Keycloak
    Services -- "Checks / Tupel<br/>(packages/authz)" --> FGA
    Services --> PG
    Projects & Collab & Files & Identity -- "Outbox" --> Kafka
    Kafka --> Search & Audit & Collab
    Files --> S3
    Billing <--> Stripe
```

**Zentrale Entscheidungen** (mehr dazu in [docs/architecture.md](docs/architecture.md), auf Englisch):

- **Eine einzige Identität des Mandanten, durchgängig.** Der Mandant ist eine Keycloak-*Organization*. Das BFF liest ihre UUID aus dem Token, speichert sie in der serverseitigen Session und gibt sie in einem kurzlebigen internen JWT (60 s, HS256) weiter. Kein Service liest den Mandanten aus einer URL, einem Body oder einem eigenen Header.
- **Defense in Depth für die Isolation.** Der Request-Kontext (`AsyncLocalStorage`) öffnet jede Transaktion mit einer signierten `app.tenant_id`; die RLS-Policies prüfen die Signatur – selbst rohes SQL ohne Filter liefert nichts aus einem anderen Mandanten.
- **Autorisierung über ein einziges Paket.** `packages/authz` kapselt OpenFGA (Guard `@RequireRelation(...)`, mandantengebundene Objekt-IDs, Timeouts, bei Fehlern standardmäßig Ablehnung → `503`). Eine Lint-Regel verbietet den Import des OpenFGA-SDK an anderer Stelle.
- **Autonome Services.** Jeder Service besitzt seine Datenbank, Migrationen und sein Dockerfile; keiner importiert Code eines anderen. Kommuniziert wird über OpenAPI-Verträge oder versionierte Events.
- **Gemeinsames Service-Fundament.** `packages/service-kit` liefert Bootstrap, strukturiertes Logging (pino), Request-IDs, das einheitliche Fehlerformat `{ code, message, details? }` und Health-Checks.

## Sicherheitsmodell

| Thema | Maßnahme | Geprüft durch |
|---|---|---|
| Session | Serverseitige Session in Redis, opakes Cookie `HttpOnly; Secure; SameSite=Lax`, serverseitiger Widerruf | Integrationstests `no-token-leak`, `session-revocation`; Token-Suche im Browser (E2E) |
| Authentifizierung | OIDC Authorization Code + PKCE ausschließlich im BFF; TOTP-MFA verpflichtend für `owner`/`admin` | Integrationstests `auth-flow`, `multi-org-mfa` gegen ein echtes Keycloak |
| Mandantentrennung | RLS auf jeder Fachtabelle, signierter Mandantenkontext, Laufzeitrolle `NOBYPASSRLS` | Ein mandantenübergreifender Test pro Service (CI-Guard), RLS-Referenztests |
| Autorisierung | OpenFGA-Check an jedem fachlichen Endpoint; keine Berechtigung wird von einer Mandantenrolle geerbt | Tests des OpenFGA-Modells, `403`-Tests pro Ressource |
| Audit | Anmeldung, fehlgeschlagene Anmeldung, Rollenwechsel, Löschung, Impersonation und Tarifwechsel als Events; Append-only-Speicherung | Trigger auch gegen die Migrationsrolle getestet |
| Lieferkette | `npm audit`-Schranke mit datierten Ausnahmen; fest versionierte Werkzeuge | CI-Job `dependency-audit` |
| Web | OWASP-ZAP-Baseline-Scan mit authentifizierter Session; CSRF-Header bei schreibenden Anfragen | CI-Job `zap` |

Schwachstellen melden: siehe [SECURITY.md](SECURITY.md#deutsch).

## Tech-Stack

| Schicht | Technologie |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| BFF | Next.js Route Handlers und Server Actions, Redis-Sessions, BullMQ |
| Services | NestJS 11 auf Node.js 22, Prisma 6 |
| Daten | PostgreSQL 16 mit Row-Level Security, eine Datenbank pro Service |
| Identität | Keycloak 26 (OIDC, ein Realm mit Organizations) |
| Autorisierung | OpenFGA (beziehungsbasierte Zugriffskontrolle) |
| Messaging | Kafka (KRaft), Transactional Outbox |
| Speicher | S3-kompatibel (MinIO in der Entwicklung) |
| Abrechnung | Stripe (stripe-mock in der Entwicklung) |
| Tests | Vitest, Testcontainers, Playwright, k6, OWASP ZAP |
| Auslieferung | Docker Compose (Entwicklung), GitHub Actions |

## Teststrategie

Über **2.000 Testfälle** in 220 Testdateien. Jede Aufgabe wird mit ihren Tests ausgeliefert; eine Aufgabe ohne Tests gilt als unvollständig.

| Ebene | Werkzeuge | Umfang |
|---|---|---|
| Unit | Vitest, Testing Library | Fachlogik, React-Komponenten |
| Integration | Vitest + Testcontainers | Jeder Service gegen echte PostgreSQL-, Redis-, OpenFGA-, Kafka-, Keycloak- und MinIO-Instanzen |
| Autorisierungsmodell | OpenFGA CLI | Invarianten von `infra/openfga/model.fga` |
| End-to-End | Playwright | Produktions-Build der Web-App, echtes Keycloak (inkl. MFA) und echte Services |
| Last | k6 | Anmeldung und BFF-Verkehr, Zähler für mandantenübergreifende Lecks |
| Sicherheit | OWASP ZAP | Baseline-Scan mit authentifizierter Session |

**CI-Pipeline**: Workflow-Lint (actionlint) →
Typecheck, Lint und Unit-Tests → mandantenübergreifender Guard → Tests des OpenFGA-Modells →
Integrationsmatrix (ein Job pro Workspace, gecachte Container-Images) → Browser-E2E →
`npm audit`-Schranke → ZAP-Scan.

## Aufbau des Repositorys

Aufbau des privaten Quellcode-Repositorys:

```
apps/
  web/            Next.js-Frontend + BFF
  identity/       Mandanten, Mitglieder, Rollen, Impersonation (einziger Aufrufer der Keycloak-Admin-API)
  projects/       Workspaces, Projekte, Aufgaben, Sprints
  collaboration/  Kommentare, Benachrichtigungen
  files/          Dokumente auf S3
  search/         berechtigungsabhängige Volltextsuche
  billing/        Tarife, Stripe-Abonnements, Kontingente
  audit/          Append-only-Audit-Protokoll
packages/
  authz/          OpenFGA-Client und Guards (einziger Zugang zu OpenFGA)
  common/         Logger, Fehler, gemeinsame Hilfsfunktionen
  contracts/      aus OpenAPI generierte Typen
  db/             Prisma-Helfer, RLS-SQL-Muster
  events/         Event-Hülle und -Katalog, Kafka-Client, Outbox
  service-kit/    Fundament der NestJS-Services
  ci-tools/       CI-Guards (mandantenübergreifende Tests, Audit-Ausnahmen)
infra/            docker-compose, Keycloak-Realm, OpenFGA-Modell
docs/             Architektur, API- und Event-Verträge, Screenshots
tasks/            eine Spezifikation pro ausgelieferter Aufgabe
```

## Dokumentation

| Dokument | Deutsch | English | Français |
|---|---|---|---|
| Überblick (diese Datei) | [README.de](README.de.md) | [README](README.md) | [README.fr](README.fr.md) |
| Architektur | — | [architecture](docs/architecture.md) | [architecture.fr](docs/architecture.fr.md) |
| Sicherheitsrichtlinie | [Kurzfassung](SECURITY.md#deutsch) | [SECURITY](SECURITY.md) | [Kurzfassung](SECURITY.md#français) |
| Versionshistorie | — | [CHANGELOG](CHANGELOG.md) | — |

API- und Event-Verträge, Entwicklerhandbuch und Aufgabenspezifikationen bleiben im privaten Repository.

## Projektstatus und bekannte Grenzen

Der oben beschriebene Umfang ist vollständig umgesetzt und durch die CI abgedeckt. Die wichtigsten bekannten Grenzen:

- **Infrastruktur noch nicht produktionsreif gehärtet**: Das Repository zielt auf eine Docker-Compose-Umgebung; es gibt keine Kubernetes-Manifeste, kein Terraform und keine Konfiguration für Managed Services.
- **Lastprofil**: Im lokalen Profil liegt die p95-Latenz des BFF (≈ 430 ms) über dem für den k6-Lauf gesetzten Ziel von 300 ms; bei rund 7.000 Anfragen gab es keine 5xx-Fehler und keine mandantenübergreifenden Lecks.
- **Unveränderlichkeit des Audits** gilt gegenüber Anwendungs- und Migrationsrolle, nicht gegenüber einem Datenbank-Superuser; ein externer WORM-Export liegt außerhalb des Umfangs.
- **Suchindex** wird über Events befüllt: Daten, die vor dem Start des Such-Service entstanden sind, erfordern einmalig `reindex`.
- Die Oberfläche gibt es auf Englisch und Französisch; Deutsch wird nur für die Dokumentation angeboten.

## Lizenz

Copyright © 2026 Er1ck-fah. Alle Rechte vorbehalten – siehe [LICENSE](LICENSE) (auf Englisch). Diese Dokumentation darf gelesen und verlinkt werden; jede Weiterverwendung erfordert eine schriftliche Genehmigung. Die Software selbst ist nicht Teil dieses Repositorys.
