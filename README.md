# Comptes JaXaJ MC

Brique d'authentification commune à toutes les applications du club JaXaJ MC : elle sait qui se connecte et ce qu'il a le droit de faire. Un compte est toujours celui d'une personne de l'annuaire (`jaxaj-api-membres`). L'appli délivre des jetons signés (JWT) que les autres applications vérifient avec la clé publique, sans jamais rappeler l'appli comptes.

Symfony 7.4 LTS, PHP 8.4, PostgreSQL (schéma `compte`, à côté du schéma `annuaire`). En production : `https://jaxaj.maxo2.eu/comptes/`.

## Dans l'ensemble JaXaJ

L'outil de gestion du club est fait de plusieurs applications qui se servent mutuellement de source de données, derrière une même adresse (`jaxaj.maxo2.eu`) :

- `jaxaj-api-comptes` (ce dépôt) : les comptes, les mots de passe, les jetons et les droits ;
- `jaxaj-api-membres` : l'annuaire (personnes, clubs, associations), les adhésions et les cotisations, dont dépend ce dépôt (un compte pointe vers une fiche de l'annuaire) ;
- `jaxaj-api-evenements` : le calendrier des événements ;
- `jaxaj-api-caisse` : l'ouverture et la fermeture des caisses, les notes à crédit ;
- `jaxaj-web-gestion` : l'interface web (React) qui parle à toutes les API, y compris celle-ci ;
- `jaxaj-calendrier` : le service qui dessine l'image du calendrier ;
- `jaxaj-infra` : le serveur (nginx, PostgreSQL, installation et déploiement), dépôt privé.

## Principes

- **Un compte = une personne de l'annuaire.** Pas de compte sans fiche, pas deux comptes pour une fiche. L'e-mail de connexion est propre au compte (il peut différer de celui de la fiche).
- **Authentification centrale, droits portés par le jeton.** Le JWT contient les droits en vigueur ; chaque application les lit et décide de ce qu'ils signifient. Elles ne partagent ni base de comptes ni mot de passe.
- **Aucun mot de passe choisi par un administrateur.** On invite : la personne reçoit un lien à usage unique et choisit elle-même son mot de passe.
- **Droits datés.** Un droit s'écrit `application:role` ou `application:role:perimetre` (le périmètre est l'identifiant d'une association de l'annuaire, par exemple un chapitre). Il a une période de validité : le modifier garde l'historique.
- **Rien de secret dans la base ni dans git.** Les mots de passe sont hachés, les liens envoyés par e-mail ne sont stockés que sous forme d'empreinte, les mots de passe d'application Gmail ne vivent que dans la configuration du serveur.

## Ce que l'appli ne fait pas

- Pas d'écran à elle : les pages de l'API sont consommées par `jaxaj-web-gestion`, seules les pages ouvertes depuis un e-mail existent (activation, mot de passe oublié, nouveau mot de passe).
- Pas de connexion par un tiers (Google, etc.), pas de double authentification.
- Pas de gestion des droits propre à une application : elle stocke et transmet `application:role[:perimetre]` sans en connaître le sens. Le sens est défini par chaque application (voir `jaxaj-api-membres/docs/droits.md`, le README de `jaxaj-api-caisse`, etc.).
- Pas de révocation immédiate : un droit retiré, ou un compte désactivé, reste effectif jusqu'à l'expiration du jeton déjà délivré, 15 minutes au plus.
- Pas de liste de diffusion ni d'e-mails autres que l'invitation et la réinitialisation du mot de passe.

## Utilisation

### Parcours d'une personne

1. **Transformer en compte.** Un administrateur des comptes (`comptes:admin`) crée le compte depuis la fiche de la personne dans `jaxaj-web-gestion` (bouton « Transformer en compte »), en choisissant l'adresse e-mail, les droits et l'adresse d'envoi. Un e-mail part avec un lien valable 7 jours.
2. **Activation.** La personne ouvre `/compte/activer/<lien>` et choisit son mot de passe (12 caractères au moins). Le lien ne sert qu'une fois.
3. **Connexion.** `POST /api/connexion` renvoie un JWT valable 15 minutes. Un jeton de renouvellement (30 jours, à usage unique) arrive dans un cookie `HttpOnly`, `SameSite=Strict`, limité au chemin de connexion : le JavaScript de la page n'y a pas accès. Tant qu'il est valable, l'interface obtient un nouveau JWT sans redemander le mot de passe.
4. **Mot de passe oublié.** `/compte/mot-de-passe-oublie` envoie un lien valable deux heures, sans jamais révéler si l'adresse a un compte.
5. **Déconnexion.** `POST /api/connexion/deconnexion` invalide le jeton de renouvellement et efface le cookie.

### Gérer un compte (administrateur)

Dans `jaxaj-web-gestion`, sur la fiche d'une personne, le bloc « Compte de connexion » permet de :

- **modifier les droits** : les droits retirés sont fermés à la veille, les nouveaux ouverts aujourd'hui ; le changement s'applique au plus tard à l'expiration du jeton en cours (15 minutes) ;
- **désactiver** le compte (plus de connexion) ou le réactiver ;
- **renvoyer l'invitation**, éventuellement à une autre adresse e-mail et depuis une autre adresse d'envoi (un nouveau lien annule l'ancien) ;

Quand deux fiches de l'annuaire sont fusionnées (écran des doublons de `jaxaj-web-gestion`), le compte de la fiche absorbée est rattaché à la fiche conservée (`PATCH /api/comptes/{id}` avec `personne`), sauf si cette fiche a déjà un compte.

Le tout premier administrateur se crée en ligne de commande (voir « Installation »).

### Les droits

| Droit | Sens |
|---|---|
| `comptes:admin` | gérer les comptes et voir les adresses d'envoi (cette appli) |
| `membres:admin`, `membres:gestion[:asso]`, `membres:inscription[:asso]`, `membres:historique[:asso]`, `membres:tresorerie[:asso]`, `membres:accueil[:asso]` | annuaire, adhésions, cotisations ; voir `jaxaj-api-membres/docs/droits.md` |
| `evenements:admin` | saisie des événements et des calendriers |
| `caisse:tenir[:chapitre]`, `caisse:admin[:chapitre]` | tenir la caisse d'un chapitre, ou l'administrer |

La liste proposée dans l'écran « Modifier les droits » est dans `jaxaj-web-gestion` (`src/composants/BlocCompte.tsx`) : cette appli accepte n'importe quel `application:role` (minuscules, chiffres, `_`) et n'a pas de registre des rôles.

## Schémas

### Invitation, activation et mot de passe oublié

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrateur (comptes:admin)
    participant UI as jaxaj-web-gestion
    participant API as Appli comptes
    participant BD as Base (schéma compte)
    participant Mail as Gmail de l'association
    actor Pers as Personne invitée

    Admin->>UI: Fiche, « Transformer en compte »
    UI->>API: POST /api/comptes (personne, e-mail, droits, expéditeur)
    API->>API: Adresse d'envoi configurée ? (sinon 422)
    API->>BD: Compte sans mot de passe, droits datés
    API->>BD: Jeton d'invitation (empreinte du vérificateur seule, 7 jours)
    API->>Mail: E-mail avec le lien /compte/activer/sélecteur.vérificateur
    Mail-->>Pers: Lien d'activation
    Pers->>API: GET /compte/activer/lien
    API-->>Pers: Formulaire (12 caractères au moins)
    Pers->>API: POST du mot de passe choisi
    API->>BD: Mot de passe haché, jeton consommé

    Note over Pers,API: Mot de passe oublié
    Pers->>API: POST /compte/mot-de-passe-oublie (e-mail)
    API-->>Pers: Même message que le compte existe ou non
    API->>Mail: Lien /compte/reinitialiser/lien (2 heures)
    Pers->>API: POST du nouveau mot de passe
    API->>BD: Mot de passe remplacé, jeton consommé
```

Un lien expiré, déjà utilisé ou invalide donne une page « Lien expiré » (HTTP 410). Un nouveau lien invalide les précédents du même usage. Si Gmail refuse l'envoi, le compte est déjà créé et l'API répond 502 : on renvoie l'invitation.

### Connexion, JWT de 15 minutes et renouvellement

```mermaid
sequenceDiagram
    autonumber
    actor Pers as Personne
    participant UI as jaxaj-web-gestion (navigateur)
    participant API as Appli comptes
    participant App as Autre application (membres, caisse…)

    Pers->>UI: E-mail et mot de passe
    UI->>API: POST /api/connexion
    API-->>UI: JWT de 15 minutes (gardé en mémoire)
    API-->>UI: Cookie de renouvellement (HttpOnly, SameSite=Strict, 30 jours)

    loop Tant que le JWT est valable
        UI->>App: Requête avec Authorization Bearer JWT
        App->>App: Vérifie la signature (clé publique), lit les droits
        App-->>UI: Réponse
    end

    Note over UI,API: JWT expirant dans moins d'une minute, ou réponse 401
    UI->>API: POST /api/connexion/renouveler (cookie joint)
    API->>API: Jeton de renouvellement consommé (usage unique)
    API-->>UI: Nouveau JWT et nouveau cookie

    Pers->>UI: Déconnexion
    UI->>API: POST /api/connexion/deconnexion
    API-->>UI: Jeton de renouvellement invalidé
```

Les applications ne rappellent jamais l'appli comptes : elles vérifient la signature. Un droit retiré ou un compte désactivé reste donc effectif jusqu'à l'expiration du JWT en cours, 15 minutes au plus.

### Schéma de la base

```mermaid
erDiagram
    PERSONNE_ANNUAIRE ||--o| COMPTE : "au plus un compte"
    ORGANISATION_ANNUAIRE ||--o{ ATTRIBUTION : "périmètre facultatif"
    ORGANISATION_ANNUAIRE ||--o{ EXPEDITEUR : "association"
    EXPEDITEUR ||--o{ COMPTE : "adresse d'envoi"
    COMPTE ||--o{ ATTRIBUTION : "droits datés"
    COMPTE ||--o{ JETON : "liens par e-mail"
    COMPTE ||..o{ JETON_RENOUVELLEMENT : "même e-mail, sans clé étrangère"

    COMPTE {
        uuid id
        uuid personne_id "unique"
        citext email "unique"
        text mot_de_passe "empreinte, vide avant activation"
        boolean actif
        timestamptz invite_le
        timestamptz active_le
        timestamptz derniere_connexion
        text expediteur
    }
    ATTRIBUTION {
        uuid id
        text application
        text role
        uuid perimetre "organisation, facultatif"
        daterange periode "sans chevauchement"
    }
    JETON {
        uuid id
        text usage "invitation ou reinitialisation"
        text selecteur "unique"
        text verificateur_hash
        timestamptz expire_le
        timestamptz utilise_le
    }
    JETON_RENOUVELLEMENT {
        bigint id
        text refresh_token "unique, empreinte"
        text username "e-mail du compte"
        timestamp valid "échéance"
    }
    EXPEDITEUR {
        text cle
        uuid association_id
        citext adresse
        text nom
        boolean par_defaut
    }
```

La vue `compte.droit_en_vigueur` donne les droits dont la période contient aujourd'hui, sous la forme `application:role[:perimetre]` : c'est ce qui entre dans le JWT.

## Contrat : ce que contient le JWT

```json
{
  "username": "jean@example.org",
  "compte": "uuid du compte",
  "personne": "uuid de la personne dans l'annuaire",
  "droits": ["membres:admin", "membres:accueil:<uuid de l'association>"],
  "roles": ["ROLE_USER"],
  "iat": 1795000000,
  "exp": 1795000900
}
```

Une application vérifie le jeton avec la clé publique (`config/jwt/public.pem`, RS256), sans appel réseau, puis lit `droits`. Un droit expiré disparaît du jeton suivant.

## API

| Méthode | Chemin | Accès | Rôle |
|---|---|---|---|
| POST | `/api/connexion` | public | `{"email", "mot_de_passe"}` → `{"token"}` et cookie de renouvellement ; 5 essais par quart d'heure |
| POST | `/api/connexion/renouveler` | public | avec le cookie → nouveau JWT et nouveau cookie |
| POST | `/api/connexion/deconnexion` | public | invalide le jeton de renouvellement et efface le cookie |
| GET | `/api/moi` | connecté | le compte et ses droits |
| GET | `/api/comptes` | `comptes:admin` | tous les comptes ; `?personne=<uuid>` : le compte d'une personne, s'il existe |
| GET | `/api/expediteurs` | `comptes:admin` | les adresses d'envoi possibles, avec `configure` (vrai si le serveur a leur mot de passe d'application) |
| POST | `/api/comptes` | `comptes:admin` | `{"personne": uuid, "email", "droits": [...], "expediteur": "bearn"}` : crée le compte et envoie l'invitation (ou la renvoie) |
| PATCH | `/api/comptes/{id}` | `comptes:admin` | `{"droits": [...]}`, `{"actif": false}` ou `{"personne": uuid}` |

Erreurs notables de `POST /api/comptes` : 409 (la personne a déjà un compte actif, ou l'adresse e-mail est prise), 422 `adresse_non_configuree` (rien n'est créé), 502 `envoi_echoue` (le compte est créé mais le message n'est pas parti : la réponse le décrit, on renvoie l'invitation).

## Paramétrage

### Variables d'environnement

À mettre dans `.env.local` (jamais versionné) ou dans l'environnement du serveur :

| Variable | Rôle |
|---|---|
| `DATABASE_URL` | connexion PostgreSQL (rôle `comptes` en production, qui possède le schéma `compte`) |
| `JWT_PASSPHRASE` | phrase de passe de la clé privée |
| `JWT_SECRET_KEY`, `JWT_PUBLIC_KEY` | chemins des clés (par défaut `config/jwt/private.pem` et `public.pem`) |
| `URL_PUBLIQUE` | adresse publique de l'appli, pour construire les liens des e-mails (`https://jaxaj.maxo2.eu/comptes`) |
| `COOKIE_CHEMIN` | chemin public de la connexion, auquel le cookie de renouvellement est limité (`/comptes/api/connexion` derrière le préfixe `/comptes`) |
| `COOKIE_SECURISE` | `1` en HTTPS (valeur par défaut), `0` en HTTP local |
| `MAILER_DSN_<CLE>` | un transport par adresse d'envoi : `MERE`, `BEARN`, `EUSKADI`, `PRODUCTIONS` |
| `CORS_ALLOW_ORIGIN` | origines autorisées (localhost par défaut) |

Valeurs figées dans la configuration : JWT valable 15 minutes (`config/packages/lexik_jwt_authentication.yaml`), jeton de renouvellement 30 jours à usage unique et stocké haché (`gesdinet_jwt_refresh_token.yaml`), 5 essais de connexion par 15 minutes (`security.yaml`), lien d'invitation 7 jours et de réinitialisation 2 heures (`src/Service/Invitations.php`), mot de passe de 12 caractères au moins.

Le cookie impose que l'interface et l'appli comptes soient servies sous la même origine (par exemple `https://jaxaj.maxo2.eu/` et `https://jaxaj.maxo2.eu/comptes/`).

### Adresses d'envoi : une par association

Les e-mails partent de l'adresse Gmail de l'association choisie à la création du compte : la mère (`mere`, par défaut), un chapitre (`bearn`, `euskadi`) ou Productions (`productions`). Le compte garde cette adresse, et les e-mails suivants (mot de passe oublié) en partent aussi.

- La table `compte.expediteur` (remplie par `sql/02_reference.sql`) donne pour chaque association une clé, l'adresse et le nom affiché ; l'un d'eux est l'expéditeur par défaut.
- À chaque clé correspond un transport dans `config/packages/mailer.yaml`, dont le DSN est la variable `MAILER_DSN_<CLE>`, par exemple `gmail+smtp://adresse%40gmail.com:MOTDEPASSEAPPLICATION@default`. Le mot de passe d'application Google ne va jamais en base ni dans git.
- Sur le serveur, ces valeurs ne se saisissent pas à la main : on dépose le DSN complet dans `~/installation/secrets/mailer-dsn-<cle>` (clés `mere`, `bearn`, `euskadi`, `productions`) et on relance l'étape 60 de `jaxaj-infra` (`sudo bash ~/installation/installer.sh 60`) ; le fichier est effacé après usage. Un fichier mal nommé est ignoré, et l'étape le signale.
- Mot de passe d'application Google : sur le compte Gmail, activer la validation en deux étapes, puis le créer sur https://myaccount.google.com/apppasswords. Si le compte est lié à un domaine ou à une organisation, cette option peut être absente.

**Une adresse sans mot de passe n'envoie rien, et l'appli le dit.** Sans `MAILER_DSN_<CLE>`, le transport est nul et avalerait le message en silence : l'appli le détecte (`configure` faux dans `/api/expediteurs`), refuse d'inviter depuis cette adresse (422, rien n'est créé), et si Gmail refuse l'envoi (mot de passe révoqué, serveur injoignable) le compte est créé et la réponse est une erreur 502 qui nomme l'adresse et la cause. On renvoie alors l'invitation, en changeant si besoin l'adresse d'envoi. Le mot de passe oublié ne dit rien à l'utilisateur (ce serait révéler qu'un compte existe) : l'échec est écrit dans le journal.

Ajouter un expéditeur : une ligne dans `compte.expediteur`, un transport du même nom dans `mailer.yaml`, sa variable `MAILER_DSN_<CLE>` (et son nom accepté par l'étape 60 de `jaxaj-infra`). Une clé sans transport fait échouer l'envoi plutôt que de partir d'une autre adresse.

## Installation et développement

```sh
composer install
# schémas : jaxaj-api-membres/sql/01_schema.sql et 02_reference.sql, puis sql/01_schema.sql et sql/02_reference.sql
php bin/console lexik:jwt:generate-keypair   # clés dans config/jwt, jamais versionnées
```

Premier administrateur (la commande affiche aussi le lien d'activation, utile tant que l'envoi d'e-mails n'est pas configuré) :

```sh
php bin/console compte:inviter moi@example.org --nom=Nom --prenom=Prénom --droit=comptes:admin --droit=membres:admin
```

Lancer en local (avec une base qui contient l'annuaire) :

```sh
APP_ENV=dev DATABASE_URL="postgresql://…@127.0.0.1:5432/jaxaj?serverVersion=17&charset=utf8" php -S 127.0.0.1:8000 -t public
```

L'interface de développement (`jaxaj-web-gestion`, `npx vite`) relaie `/comptes` vers le port 8000.

## Tests

```sh
PGHOST=127.0.0.1 PGPORT=5432 PGUSER=postgres bin/preparer-tests   # clés de test et base jaxaj_test (annuaire de ../jaxaj-api-membres, puis ce schéma)
php bin/phpunit
```

`tests/ParcoursCompteTest.php` couvre le parcours complet (invitation, activation, connexion, renouvellement), les droits des administrateurs, le mot de passe oublié, le choix de l'expéditeur et l'échec d'envoi. Chaque test est annulé à la fin : la base de test reste vide.

## Déploiement

Une poussée sur `main` lance les tests sur GitHub (`.github/workflows/verification-deploiement.yml`), puis, s'ils passent, `jaxaj-deployer comptes` sur la Dédibox : mise à jour du code, `composer install`, migrations de `sql/migrations/` (suivies dans `compte.migration_comptes`), rechargement de PHP-FPM, retour arrière automatique en cas d'échec. La mise en place du serveur, de nginx et des secrets est décrite dans `jaxaj-infra`.
