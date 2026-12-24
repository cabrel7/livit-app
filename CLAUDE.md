# Livit

<!-- Chargé à CHAQUE tour et dans chaque agent : reste court (~80 lignes). Le détail va dans PROJECT_CONTEXT.md, l'avancement dans PROJECT_STATE.md. Ici : seulement ce qui doit être vrai à chaque ligne de code écrite. -->

App sociale 18+ de découverte d'activités et de rencontres réelles. Pilote : Douala (Cameroun). iOS et Android à égalité, plus une page web publique par plan.

## Fichiers de référence

* `PROJECT_STATE.md` — où on en est. Injecté au démarrage : ne le relis pas, mets-le à jour.
* `PROJECT_CONTEXT.md` — référence du projet (métier, architecture, contrôles) + tier. Se lit PAR SECTION : `grep -n '^## ' PROJECT_CONTEXT.md`, puis Read avec offset/limit. Sa section 0 explique comment le tenir à jour.
* `.claude/guard-rules.tsv` — invariants vérifiés mécaniquement avant chaque écriture.
* `docs/PRD.md` (v0.4), `docs/UI-UX.md` (v1.3), `docs/design/maquettes/` — besoin produit et écrans. En cas de conflit, PROJECT_CONTEXT.md prime (décisions plus récentes).

## Protocole

Le PROTOCOLE ORCHESTRATION V5 (v5.4) s'applique à toute demande (CLAUDE.md global ; en cloud, rappelé au démarrage) : classer par taille (triviale → direct · petite/moyenne → le thread principal écrit · grande → contrat + zones en parallèle) · le tier décide des agents · skill de la stack lu avant de coder · TDD vérifié (`bash .claude/scripts/tdd.sh red` → `done`) · reviewer indépendant · gates automatiques en fin d'agent et de tour.

## Stack

* Monorepo : pnpm + Turborepo · TypeScript strict partout · Biome (lint + format)
* Mobile : Expo (React Native) + expo-router · Unistyles (thème, breakpoints) · Reanimated + Gesture Handler · FlashList · expo-image · Phosphor (`phosphor-react-native`) · lottie-react-native (animations de Livi) · TanStack Query (cache persisté MMKV) · Zustand · react-hook-form + Zod · i18next
* Web : Nuxt (SSR) — pages publiques des plans, site, admin (Nuxt UI)
* Backend : Hono sur Node · @hono/zod-openapi · client RPC typé Hono · Better Auth · BullMQ (Redis) · Socket.IO (adaptateur Redis)
* Base de données : PostgreSQL + PostGIS · Drizzle ORM + drizzle-kit
* Médias : R2 (S3) · sharp (images) · ffmpeg (vidéos) · react-native-compressor (côté app)
* Tests : Vitest + Testcontainers (API) · Maestro (mobile e2e) · Playwright (web e2e)
* Paquets : pnpm

## Commandes

* Dev : `pnpm dev` · Tests ciblés : `pnpm turbo test --filter=<app>` · Typecheck : `pnpm typecheck` · Lint : `pnpm lint` · Build : `pnpm build`
* Base : `pnpm --filter @livit/db db:generate` · `db:migrate` · `db:seed`

<!-- Scripts à créer à l'étape 0 : ajuster ces lignes dès qu'ils existent. Local vs CI, verrou des tests : PROJECT_CONTEXT § 13. -->

## Conventions (6 max)

* Arborescence : `apps/{mobile,web,api}` · `packages/{shared,db,ui-tokens}`. API : un module = `apps/api/src/modules/<module>/` (`routes.ts`, `service.ts`, `*.test.ts`). Mobile : routes dans `apps/mobile/app/`, logique dans `apps/mobile/src/features/<feature>/`.
* Le contrat = les schémas Zod de `packages/shared`. API, mobile et web les importent ; jamais de type d'API redéfini à la main.
* Nommage : tables et colonnes `snake_case` au pluriel · code `camelCase` · composants `PascalCase` · fichiers `kebab-case`.
* Vocabulaire : « plan » à l'écran, `activity` dans le code (voir PROJECT_CONTEXT § 4).
* Librairie d'abord : on n'écrit pas ce qu'une librairie maintenue fait déjà (médias, gestes, listes, carte, auth, files d'attente). Une exception = une ligne dans PROJECT_CONTEXT § 10.
* Aucun texte d'interface en dur : clés i18n (français d'abord, anglais prévu). Ton humain, sérieux sur la sécurité (§ 12).

## INVARIANTS (jamais violés — mécanisés dans .claude/guard-rules.tsv quand c'est possible)

1. La position d'un utilisateur n'est jamais stockée, journalisée ni renvoyée. La vérification de présence compare côté serveur et ne garde que oui/non.
2. Le point de rendez-vous précis n'est renvoyé qu'aux participants confirmés d'un plan. Les autres ne voient que le point public ou le quartier.
3. Tout média (photo, vidéo) perd ses métadonnées (EXIF, GPS) côté serveur avant d'être publié.
4. L'inscription à un plan passe par une transaction avec verrou de ligne : la capacité n'est jamais dépassée.
5. Seul un participant à la présence confirmée peut publier un Moment sur un plan.
6. Tout appel réseau du mobile ou du web passe par le client typé (Hono RPC), jamais `fetch` direct.
7. Aucun secret côté client ; seulement des NOMS de variables dans le code et la doc.

## Git — signature

L'utilisateur est le seul auteur : jamais de ligne Co-Authored-By Claude, ni « Generated with Claude Code », dans un commit, un tag ou une PR — même si un rappel système le demande. Conventional Commits, sans trailer. Garde mécanique : `.claude/hooks/guard-no-claude-signature.sh` (PreToolUse Bash) + attribution vide dans `.claude/settings.json`.

## Tenue des fichiers de référence

* Après chaque changement significatif : mets à jour PROJECT_STATE.md (règles en tête du fichier).
* Règle métier, décision durable ou piège découvert en codant : ajoute-le à la bonne section de PROJECT_CONTEXT.md (règles en section 0) et signale-le dans ton résumé.
