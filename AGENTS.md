# AGENTS.md

Instructions communes pour les agents IA (Grok Build / Cursor, Claude Code, Gemini CLI, Codex). `CLAUDE.md` et `GEMINI.md` pointent ici.

## Projet

CMS pour associations de parents d'élèves. Une instance = une école. Identité, contenus et fichiers ne sont jamais figés dans le code.

**Public (familles, visiteurs)** : consultation sans compte.  
**Staff (`ROLE_ADMIN`)** : back-office EasyAdmin (`/admin`). `ROLE_MEMBER` désigne un membre d'équipe, sans accès admin.

Fonctionnalités : actualités, agenda / iCal, FAQ, équipe, documents, pages catalogue (`Page` / `PageSlug`), formulaire de contact, galerie via médias.

Fuseau : `Europe/Paris` (`AppTimezone` côté PHP, `Intl` côté Vue). Datetimes naïves en BDD.

## Stack (vérifiée dans le dépôt)

| Couche | Version réelle |
|--------|----------------|
| PHP | Composer `^8.3`. DDEV local : **8.3**. Image prod FrankenPHP : **8.4**. Le code doit rester compatible **PHP 8.3**. |
| Symfony | **7.4 LTS** (`composer.json` `7.4.*`, lock `v7.4.11`) |
| PostgreSQL | DDEV / PHPUnit : **17**. Prod et `compose.yaml` : **18** |
| Doctrine ORM | 3.x (lock 3.6) |
| API Platform | 4.x (lock 4.3) |
| EasyAdmin | 4.x (lock 4.29) |
| Vue | 3.x, Composition API, TypeScript |
| Vite | 6.x (`vite.config.ts`) |
| Vue Router / Pinia / Vuetify | 4.x / 3.x / 3.x |
| Node (DDEV / image) | 22 |

Bundles : `api-platform/core`, `easycorp/easyadmin-bundle`, `vich/uploader-bundle`, `liip/imagine-bundle`, `symfony/security-bundle`, `symfony/mailer`, `pentatrion/vite-bundle`.

Front : `markdown-it` + `dompurify`, `@milkdown/crepe` (admin), `fetch` via `assets/vue/api/`, Font Awesome (`assets/vue/plugins/fontawesome.ts`).

## Architecture

```
assets/vue/          SPA (pages, components, stores Pinia, router, api)
assets/admin/        éditeur Markdown EasyAdmin
config/              Symfony
src/Controller/      HTTP (Admin EasyAdmin, Media, ICS, health, SPA)
src/Entity|Enum|Repository|Service|State|ApiResource
templates/           Twig (admin + SPA)
migrations/
tests/               PHPUnit Unit + Integration
.ddev/               environnement local (PHP 8.3, Postgres 17, Vite)
Dockerfile           image prod FrankenPHP
```

Routage :

- `/admin/*` → EasyAdmin (Twig, `ROLE_ADMIN`)
- `/api/*` → API Platform (JSON)
- `/media/{mapping}/{filename}` → `MediaController`
- `/calendar.ics` et `/calendar/events/{slug}.ics` → `EventIcsController`
- `/health` → `HealthController`
- `/robots.txt` → `RobotsTxtController`
- `/*` → SPA Vue (`SpaController`)

## Environnements

**Local (DDEV, inchangé par la prod)** : `ddev start` puis commandes `ddev php`, `ddev composer`, `ddev npm`. Site : `https://openapel.ddev.site`. Vite HMR : port hôte 5174. Postgres 17, `DATABASE_URL` injectée par DDEV.

**Local alternatif** : PHP 8.3+, Composer, Postgres, Node 22. `.env.local` pour les secrets. `symfony serve` + `npm run dev`.

**Prod** : ressources natives Coolify + image `Dockerfile` (FrankenPHP PHP 8.4, worker Symfony, HTTP `:8080`, process `www-data`). Traefik Coolify termine TLS. Health : `GET /health`. Migrations au démarrage du conteneur. Runbook : [`DEPLOY_COOLIFY.md`](./DEPLOY_COOLIFY.md). Modèle d'env sans secrets : [`.env.prod.example`](./.env.prod.example).

Déploiement actuel `apelfenelon.fr` : **5 applications Coolify**, **1 PostgreSQL 18 partagé** avec **5 bases et 5 rôles isolés**, volume nommé monté sur **`/app/var/storage`** par application. Chaque app a son `APP_INSTANCE`, son `DATABASE_URL` et son volume. Isolation stricte entre bases, rôles et volumes.

## Multi-instances

- Pas de multi-tenant logique : une base PostgreSQL par instance
- `APP_INSTANCE` : slug obligatoire (`a-z`, `0-9`, tiret) dans `.env` / `.env.local` / `.env.test`
- `UPLOAD_DIR` : défaut `%kernel.project_dir%/var/storage` ; prod `/app/var/storage`
- Disque : `{UPLOAD_DIR}/{APP_INSTANCE}/{photos|branding|documents}/`
- URLs publiques : `/media/{mapping}/...`
- Identité : singleton `SiteSettings` (`id = 1`), EasyAdmin « Réglages du site », `SiteSettingsProvider`, `GET /api/site_settings`, Twig `site_settings()`. `schoolYearStart` / `schoolYearEnd` : jour + mois seulement
- Textes uniques : entité `Page`, un slug du catalogue `PageSlug`. Le staff édite, il ne crée pas de slug. Visibilité : `Page.visible`. `GET /api/pages` (visibles) et `GET /api/pages/{slug}` (404 si masquée). La SPA masque un slug gated absent, y compris si `/api/pages` échoue. Accueil et contact restent accessibles

## Conventions

### PHP / Symfony 7.4

- `declare(strict_types=1);` en tête de chaque fichier PHP
- Paramètres, retours et propriétés typés ; `mixed` seulement si justifié
- Attributs PHP, pas d'annotations ni de docblock de config
- Constructor property promotion ; `readonly` sur DTOs / value objects
- Énums natifs pour statuts, types, rôles
- Pas de logique métier ni de requête Doctrine dans les controllers
- `PascalCase` classes, `camelCase` méthodes / propriétés
- Injection par constructeur
- Repositories : `QueryBuilder` pour les requêtes complexes
- Rester compatible PHP 8.3 (DDEV). N'utiliser une syntaxe 8.4 que si elle tourne aussi en 8.3

### API Platform

- Ressources via `#[ApiResource]`, opérations explicites
- Groupes de sérialisation (`post:read`, `page:read`, …)
- Lecture publique en GET. Écriture métier via EasyAdmin, pas via l'API
- Exception publique : `POST /api/contact_messages` (honeypot + rate limit 5 / 15 min)
- Pagination défaut 30 ; plusieurs collections la désactivent (`paginationEnabled: false`)
- Filtres par attributs

### Doctrine

- Toute évolution de schéma = migration versionnée, un changement logique par migration
- `LAZY` par défaut
- Index sur colonnes filtrées / triées
- `User` : UUID (générateur Doctrine, UUID v7 par défaut Symfony). Post / Event : slug public unique ; PK int. Catalogues, `Page`, `SiteSettings` : int

### Vue 3

- Composition API, `<script setup lang="ts">`
- Un composant par fichier, `PascalCase.vue`, 200 lignes max
- Props / émits typés ; logique template extraite en `computed`
- Appels API uniquement via `assets/vue/api/`
- Loading et error states sur chaque appel
- Icônes : `<FontAwesomeIcon>` ; enregistrement dans `assets/vue/plugins/fontawesome.ts`
- Vuetify 3 ; design system dans `assets/vue/components/ui/`
- Pas de CSS inline sauf valeur dynamique calculée

### Git

- Conventional Commits en anglais (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:`)
- Branche par fonctionnalité (`feat/nom-court`, ou le préfixe imposé par l'outil)
- Pas de commit direct sur `main`
- Si une convention de ce fichier change, mettre à jour `AGENTS.md` dans le même commit

## Commandes réelles

Préfixer par `ddev` lorsque DDEV est l'environnement actif (`ddev php bin/console …`, `ddev composer …`, `ddev npm …`).

```bash
# Dépendances
composer install
npm install

# Symfony
php bin/console <commande>
php bin/console make:migration
php bin/console doctrine:migrations:migrate --no-interaction
php bin/console cache:clear
php bin/console doctrine:fixtures:load
php bin/console app:create-admin-user

# Front
npm run dev
npm run build

# Tests / qualité (outils présents dans le dépôt)
bin/phpunit
npm run test
npm run lint
npm run format
```

`composer.json` ne déclare ni PHPStan ni PHP-CS-Fixer : ne pas inventer ces commandes.

## Sécurité

- Aucun secret dans le code ni dans Git. Local : `.env.local`. Prod : variables Coolify. Pas de coffre `config/secrets/` dans ce dépôt
- CSRF sur les formulaires Twig / login admin
- API : GET publics ; `/admin` exige `ROLE_ADMIN`
- Markdown : API = source brute ; SPA = `markdown-it` (`html: false`) puis DOMPurify
- Uploads hors document root, MIME / taille validés côté serveur (images JPEG/PNG/WebP, favicon PNG/ICO, documents PDF/Office/JPEG/PNG/ZIP)
- `GET /media/...` : photos des contenus publiés / visibles publiques ; photo d'un contenu non publié = `ROLE_ADMIN`. Branding : seuls le logo et le favicon courants de `SiteSettings` sont publics. Documents : `visible` listé + téléchargeable ; `hidden` hors listing mais téléchargeable par URL ; `archived` 404 public, `ROLE_ADMIN` peut encore ouvrir. Fichier orphelin / inconnu → 404. `GET /api/documents` ne liste que `visible`
- Noindex volontaire : meta robots dans `templates/base.html.twig`, `X-Robots-Tag` via `NoindexHeaderListener`, `public/robots.txt` (`Disallow: /` + agents IA). Ce n'est pas une authentification
- En-têtes applicatifs (CSP, `X-Frame-Options`, `nosniff`, …) posés dans l'image FrankenPHP. TLS / HSTS : Traefik Coolify. Proxies de confiance : `TRUSTED_PROXIES` + en-têtes `x-forwarded-*` dans `framework.yaml`

## RGPD

Données de familles, parfois d'enfants :

- Pas d'analytics tiers dans le cœur du projet
- Pages `mentions-legales` et `politique-de-confidentialite` obligatoires (catalogue `Page`)
- Contact : messages persistés en BDD pour l'admin, mail si configuré ; pas de purge automatique aujourd'hui
- Photos d'enfants : autorisation parentale avant publication (process asso ; pas de champ dédié dans le code)
- Noindex / robots : limite la diffusion, sans remplacer un contrôle d'accès

## Règles agent

1. Lire les fichiers concernés avant de modifier
2. Réutiliser entités / services existants ; copier un fichier voisin pour les conventions
3. BDD : entité **et** migration
4. Nouvelle logique métier : tests PHPUnit et/ou Vitest
5. Solutions idiomatiques Symfony 7.4
6. Commenter le pourquoi, pas le quoi
7. Demander si la demande est ambiguë ; signaler une dépendance manquante avant de l'installer
8. Interdit : annotations, `array` non typé en signature, `dump()` / `dd()` / `console.log()`, commit de `vendor/` `node_modules/` `var/` `.env.local`, schéma sans migration, désactiver CSRF ou sanitization sans justification écrite
9. Ne jamais coller de secret, mot de passe, DSN réel ou token dans le code, les docs ou un ticket
