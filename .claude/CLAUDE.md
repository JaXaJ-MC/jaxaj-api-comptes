# jaxaj-api-comptes : consignes pour reprendre le projet

Lis d'abord `README.md` (principes, API, paramétrage). Ce fichier ajoute ce qu'il faut savoir pour modifier le code sans refaire les erreurs déjà faites.

## Place dans l'ensemble

Brique d'authentification de l'outil de gestion du club JaXaJ MC (organisation GitHub `JaXaJ-MC`, dossiers frères dans `/Users/ymi/Projects/jaxaj/`) : `jaxaj-api-membres` (annuaire, schémas `annuaire` et `adhesion`), `jaxaj-api-evenements`, `jaxaj-api-caisse`, `jaxaj-web-gestion` (interface React), `jaxaj-infra` (privé : installation et déploiement du serveur). Les applis sont indépendantes mais s'appuient les unes sur les autres : ici, un compte dépend d'une fiche de l'annuaire. Toute décision doit garder la porte ouverte à l'interconnexion des applis.

## Architecture

- Symfony 7.4, PHP 8.4, Doctrine ORM, PostgreSQL. Schéma SQL écrit à la main dans `sql/01_schema.sql` et `02_reference.sql` : Doctrine lit les tables, il ne les crée pas. `migrations/` (Doctrine) est vide ; les évolutions d'une base existante iraient dans `sql/migrations/*.sql` (appliquées une fois chacune au déploiement, tracées dans `compte.migration_comptes`, et **rejouables** : la CI les rejoue sur une base neuve). Ce dossier n'existe pas encore.
- Tables du schéma `compte` : `expediteur` (une adresse d'envoi par association, la clé nomme aussi le transport Mailer), `compte` (un par personne de l'annuaire, e-mail `citext` unique, `mot_de_passe` vide tant que l'invitation n'est pas acceptée, `actif`, `expediteur`), `jeton` (invitation et réinitialisation, « sélecteur.vérificateur » : seule l'empreinte du vérificateur est stockée), `attribution` (droits datés `application`/`role`/`perimetre`/`periode`, contrainte d'exclusion contre les chevauchements), `jeton_renouvellement` (Gesdinet, haché), vue `droit_en_vigueur`.
- Code : `Controller/ApiController.php` (API JSON), `Controller/MotDePasseController.php` (pages ouvertes depuis les e-mails, gabarits Twig `templates/compte`), `Service/Invitations.php` (inviter, mot de passe oublié, envoi), `Service/Expediteurs.php`, `Service/Jetons.php`, `Entity/{Compte,Jeton,JetonRenouvellement}`, `Repository/CompteRepository.php` (dont `attribuer`, qui ferme et ouvre les droits), `EventListener/ContenuDuJeton.php` (contenu du JWT : compte, personne, droits), `EventListener/DerniereConnexion.php`, `Security/VerificateurCompte.php` (refuse comptes désactivés ou non activés), `Command/InviterCommand.php` (`compte:inviter`), `Exception/EnvoiImpossible.php`.
- Sécurité : LexikJWT (RS256, 15 min) + Gesdinet (renouvellement 30 jours, usage unique, cookie `HttpOnly`/`SameSite=Strict`/`Secure`, chemin `COOKIE_CHEMIN`), limitation de connexion 5 par 15 minutes. `ROLE_ADMIN` vient du droit `comptes:admin`.
- Le JWT est le contrat avec les autres applis : ne retire ni ne renomme `username`, `compte`, `personne`, `droits` sans prévenir et adapter chaque appli.

## Conventions

- Tout en français : noms de tables, colonnes, classes, méthodes, messages, commentaires, commits. Identifiants sans accents (`mot_de_passe`, `expediteur`), textes affichés avec tous les accents.
- Prose (README, commentaires de code, messages de commit) : **un paragraphe sur une seule ligne**, jamais coupé à une largeur de colonne (règle globale de l'utilisateur) ; une ligne par élément de liste. Le code garde les conventions PHP/PSR.
- Commentaires utiles seulement : le « pourquoi », comme dans le code existant.

## Décisions prises avec l'utilisateur (et options écartées)

- **Appli maison en Symfony plutôt que Keycloak** (option B) : écartée l'option d'un fournisseur d'identité externe, trop lourd pour le besoin.
- **JWT signés RS256, vérifiés par les autres applis avec la clé publique**, sans appel à l'appli comptes. Durée 15 minutes ; le renouvellement passe par un cookie `HttpOnly`. Le JWT n'est jamais mis dans le stockage du navigateur (l'interface le garde en mémoire). Cela impose la **même origine** pour l'interface et les API, d'où les préfixes nginx `/comptes`, `/membres/api`, `/evenements/api`, `/caisse/api`.
- **Un compte par personne de l'annuaire**, invitation par e-mail, jamais de mot de passe choisi par un administrateur.
- **Droits `application:role[:perimetre]`**, datés, le périmètre étant une organisation de l'annuaire. Pas de registre des rôles ici : chaque appli définit les siens (la liste proposée à l'écran est dans `jaxaj-web-gestion/src/composants/BlocCompte.tsx` : pense à l'y ajouter quand une appli crée un rôle).
- **Une adresse d'envoi Gmail par association** (mère par défaut, Béarn, Euskadi, Productions), avec mot de passe d'application. Les e-mails de réinitialisation repartent de la même adresse que l'invitation. Pas de service d'e-mailing tiers.
- **Pas de révocation immédiate** des jetons : accepté (15 minutes).
- Une personne désactivée garde son compte et son historique ; pas de suppression de compte.

## Pièges rencontrés

- **Transport nul silencieux.** Sans `MAILER_DSN_<CLE>`, le transport vaut `null://null` et « envoie » sans rien faire. D'où `Expediteurs::configure()` et l'exception `EnvoiImpossible` : 422 `adresse_non_configuree` (rien créé) ou 502 `envoi_echoue` (compte créé, message non parti, la réponse porte le compte pour renvoyer l'invitation). Ne supprime pas ces garde-fous.
- **Fichier de mot de passe mal nommé** : l'étape 60 de `jaxaj-infra` lit `~/installation/secrets/mailer-dsn-<cle>` ; une faute (`mailer-dns-mere`) laisse l'adresse « non configurée ». L'étape signale maintenant les fichiers `mailer-*` ignorés.
- **Gmail** : l'envoi exige un mot de passe d'application (validation en deux étapes obligatoire) ; un 535 veut dire mot de passe refusé ou révoqué, voir `Invitations::cause()`.
- **Mot de passe oublié** : ne jamais dire si l'adresse a un compte ; l'échec d'envoi va au journal seulement.
- **Tests d'envoi** : `.env.test` configure `mere` et `bearn` sans réseau (`failover(null://null)`, considérés comme configurés grâce au préfixe `failover`), laisse `euskadi` sans transport et met `productions` en panne (`smtp://127.0.0.1:1`).
- **Mot de passe local** : pour le compte de test local, mettre un hash bcrypt (`password_hash`, coût 13) dans `compte.compte.mot_de_passe`.
- Le cookie de renouvellement est limité à `COOKIE_CHEMIN` : en production il doit valoir `/comptes/api/connexion`, sinon le renouvellement échoue en silence.

## Travailler ici

Commandes :

```sh
php bin/phpunit                                   # après bin/preparer-tests (PGHOST/PGPORT/PGUSER)
php bin/console compte:inviter … --droit=…        # créer un compte
```

Environnement local de l'utilisateur : Postgres.app sur le port 54329 (binaires dans `/Applications/Postgres.app/Contents/Versions/15/bin`, hors du PATH), base `jaxaj_dev`, rôle `test`. API sur `php -S 127.0.0.1:8000 -t public` avec `APP_ENV=dev` et `DATABASE_URL=postgresql://test@127.0.0.1:54329/jaxaj_dev?serverVersion=15&charset=utf8`. Interface : `jaxaj-web-gestion` avec **Node 24** (`export PATH=~/.nvm/versions/node/v24.22.3/bin:$PATH`, le Node par défaut est 16), `npx vite` sur http://localhost:5173. Compte de test local : `essai@jaxaj.local` (droits comptes, membres, événements, caisse : administrateur) ; son mot de passe est connu de l'utilisateur, à lui redonner à chaque ouverture d'une page locale.

Règles de travail avec l'utilisateur :

- **Demander avant de pousser.** Ordre habituel quand plusieurs dépôts changent : membres, étape serveur éventuelle, puis le reste (comptes avant l'interface).
- Commits terminés par `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`, identité git `MaXo2`.
- **Aucun secret dans le dépôt** : mots de passe, clés, DSN, `.env.local` (ignoré). Dépôt public : pas de données personnelles non plus.
- Je n'ai **pas de sudo** sur le serveur de production et pas de lecture de `/home/jaxaj` : l'utilisateur lance les commandes `sudo` ; une correction de données passe par un script SQL à essai à blanc, déposé dans `~/` du compte `maxo`.
- Les réponses à l'utilisateur sont en français, avec les accents.

## État et pistes

En ligne et à jour : invitation, activation, connexion, renouvellement en cookie, déconnexion, mot de passe oublié, droits modifiables et datés, désactivation, rattachement à une autre fiche, quatre expéditeurs (mère, Béarn, Euskadi configurés ; Productions sans mot de passe d'application déposé), erreurs d'envoi explicites, déploiement automatique.

Pistes non faites : registre ou schéma des rôles par application (aujourd'hui dupliqué dans l'interface), révocation immédiate si le besoin apparaît, journal des connexions et des modifications de droits, suppression ou anonymisation d'un compte, double authentification.
