# Architecture

[English](architecture.md) · **Français**

Édition publique : la conception et ses raisons. Les contrats, la configuration et les notes d'exploitation restent dans le dépôt privé. Le schéma du système est dans le [README](../README.fr.md#architecture).

## 1. L'identité du tenant, de bout en bout

Un tenant est une **organisation** Keycloak. Son UUID est la seule valeur utilisée pour l'isolation ; son alias ne sert qu'à l'affichage.

| Étape | Porteur |
|---|---|
| Keycloak → BFF | jetons OIDC |
| Session du BFF | enregistrement côté serveur dans Redis |
| BFF → services | JWT interne valable 60 secondes, émis par requête |
| Service → PostgreSQL | paramètre de transaction signé, vérifié par les politiques RLS |

Un service ne lit jamais le tenant dans une URL, un corps ou un en-tête personnalisé. Une session appartient à une seule organisation : en changer ferme la session et demande une nouvelle connexion. Le tenant d'une session n'est donc jamais réécrit.

## 2. Isolation des tenants dans PostgreSQL

La Row-Level Security est la dernière ligne de défense : une requête dont le filtre a été oublié ne peut toujours ni lire ni modifier les lignes d'un autre tenant.

- **Rôles séparés.** Les migrations et l'exécution utilisent des rôles différents. Le rôle d'exécution ne possède rien et ne peut pas contourner la RLS ; un service refuse de démarrer si son rôle a trop de droits.
- **Contexte signé.** PostgreSQL laisse tout rôle modifier un paramètre personnalisé. L'identifiant du tenant est donc accompagné d'une signature HMAC, que la fonction utilisée par les politiques vérifie avec une clé illisible pour le rôle d'exécution.
- **Portée limitée à la transaction.** Le contexte équivaut à un `SET LOCAL` : il disparaît au commit ou au rollback et ne fuit pas par le pool de connexions.
- **Refus par défaut.** Sans contexte, toute requête lève une erreur au lieu de renvoyer des lignes.

```sql
ALTER TABLE t ENABLE ROW LEVEL SECURITY;
ALTER TABLE t FORCE ROW LEVEL SECURITY;
CREATE POLICY t_select ON t FOR SELECT TO app_rw
  USING (tenant_id = (SELECT current_tenant()));
-- une politique par commande : INSERT, UPDATE et DELETE suivent le même patron
```

## 3. Authentification et sessions

- Le BFF exécute le flux OIDC Authorization Code avec PKCE. Les jetons restent côté serveur ; le navigateur ne détient qu'un cookie opaque.
- Le TOTP est obligatoire pour les owners et admins de tenant. Keycloak l'impose et le BFF en vérifie à nouveau la preuve.
- Quand un membre est retiré ou change de rôle, ses sessions sont révoquées par un événement.
- Le navigateur n'appelle les services que par la passerelle du BFF, qui applique une liste blanche de services et d'en-têtes et exige un en-tête CSRF sur les écritures.

## 4. Autorisation

| | RBAC (Keycloak) | ReBAC (OpenFGA) |
|---|---|---|
| Porte sur | les actions au niveau du tenant : inviter, gérer la facturation | chaque workspace, projet, tâche et document |
| Source | `owner`, `admin`, `member`, `guest` | tuples de relations |

**Un rôle de tenant ne donne jamais accès à une ressource.** Un admin ne voit un workspace que si une relation le lui accorde. Les tests du modèle verrouillent cette règle.

Tous les contrôles passent par un package partagé. Les identifiants d'objets sont bornés au tenant de la requête : un contrôle ne peut pas viser un autre tenant. Seule une autorisation explicite donne accès ; si OpenFGA est lent ou injoignable, la réponse est `503`, jamais une permission par défaut.

## 5. Événements et audit

- **Outbox transactionnelle.** Un événement est écrit dans la même transaction que le changement métier, puis relayé vers Kafka. Un rollback ne publie rien ; une panne du broker ne fait que retarder la livraison.
- **Livraison au moins une fois.** Chaque événement porte un UUID v7 qui sert à la déduplication.
- **Aucun texte sensible.** Les événements portent des identifiants, pas de titres, de noms de fichiers ni de secrets.
- **Audit append-only.** Le rôle d'exécution ne peut qu'insérer et lire. Des triggers au niveau instruction refusent `UPDATE`, `DELETE` et `TRUNCATE`, même au rôle de migration.

## 6. Écritures réparties sur plusieurs systèmes

Aucune transaction ne couvre à la fois Keycloak, OpenFGA et PostgreSQL. Le service identity exécute ces écritures sous forme de **sagas** : chaque étape est journalisée avant son exécution, un échec compense les étapes en ordre inverse, et une tâche de reprise traite les sagas inachevées. Les compensations sont idempotentes et ne suppriment jamais une ressource que la saga n'a pas créée.

## 7. Services

| Service | Responsabilité | Décision notable |
|---|---|---|
| identity | tenants, membres, rôles, impersonation | seul appelant de l'API Admin Keycloak |
| projects | workspaces, projets, tâches, sprints | une limite d'en-cours avertit sans bloquer ; changer de méthode ne supprime rien |
| collaboration | commentaires, mentions, notifications | les notifications découlent des événements |
| files | documents sur S3 | le contenu des fichiers ne passe jamais par le BFF |
| search | recherche plein texte | PostgreSQL full-text, sans moteur supplémentaire |
| billing | plans, abonnements, quotas | seul un webhook Stripe signé change un plan |
| audit | journal d'audit | consomme tous les événements du catalogue |

Chaque service possède sa base, ses migrations et son Dockerfile. Aucun n'importe le code d'un autre. Un socle commun fournit l'authentification, les logs, les identifiants de requête, le format d'erreur et les healthchecks.

### Documents

Le navigateur dépose directement dans le stockage, avec une requête présignée de courte durée qui impose la clé, le type et la taille exacte. À la fin du dépôt, le service copie l'objet vers sa clé définitive, vérifie la taille et le SHA-256 sur la copie, et seulement alors rend le document disponible. L'URL de dépôt ne peut donc jamais remplacer un contenu vérifié.

### Recherche

Un événement dit seulement quelle ressource a changé ; le service de recherche relit le texte actuel chez son propriétaire. Des événements rejoués ou désordonnés donnent le même index. Les droits ne sont pas stockés dans l'index : chaque candidat est contrôlé au moment de la recherche, avant le comptage et la pagination. Un accès retiré disparaît dès la recherche suivante.

### Facturation

Le retour du navigateur depuis Stripe ne prouve rien. Le plan ne change qu'après un webhook dont la signature est vérifiée sur le corps brut, appliqué une seule fois, dans une seule transaction. Le tenant est retrouvé en base, jamais lu dans le webhook.

### Impersonation par le support

Un agent du support muni d'un second facteur peut agir au nom d'un utilisateur pendant 15 minutes au plus. Une bannière reste visible, l'utilisateur est notifié, les suppressions et les actions sensibles sont refusées, et chaque événement désigne l'agent comme auteur. Cette attribution est faite dans le socle commun : aucun service ne peut l'oublier.

## 8. Garde-fous de qualité

- Chaque service doit avoir un test cross-tenant actif ; la CI échoue si l'un manque ou est désactivé.
- Les tests d'intégration tournent contre de vrais conteneurs PostgreSQL, Redis, Keycloak, OpenFGA, Kafka et MinIO.
- Une règle de lint interdit l'usage direct du SDK OpenFGA et de l'API Admin Keycloak hors de leur propriétaire.
- Le modèle d'autorisation a ses propres tests.
