# STATE — Livit
Updated: 2026-12-24 00:45 | Session: préparation du démarrage

<!-- Injecté au démarrage de chaque session — SEULS LES ~4 000 PREMIERS CARACTÈRES : le plus important en haut. Règles : une ligne par entrée, factuelle, avec fichier / PR / commande si utile. 🔄 Active ≤ 5 entrées. ✅ Done : les 10 dernières ; le reste part dans docs/STATE-ARCHIVE.md. Pas de détail technique ici : ce qui reste vrai durablement va dans PROJECT_CONTEXT.md (§ 3 règles métier, § 10 décisions). -->

## 🎯 Objectif courant
* Étape 0 — Fondations : monorepo, environnements, CI, schéma de base, design system en code, test du lecteur vidéo.

## ⏭️ Reprise (la prochaine session commence ici)
* Cadrage terminé, aucun code encore. Prochaine action : créer le monorepo (`init-project.sh`, pnpm + Turborepo, `apps/{mobile,web,api}`, `packages/{shared,db,ui-tokens}`), puis figer les versions (Expo SDK, Nuxt, Hono, Drizzle) après vérification de compatibilité.

## 🔄 Active
* (rien encore)

## ⚠️ Known issues / bloquants
* Domaine non choisi : liens universels et App Links impossibles à configurer en prod.
* Fournisseur SMS non choisi : l'inscription utilisera un code de dev en attendant.

## 📋 Queue (par priorité)
1. Avant l'étape 0 — comptes Expo/EAS, Cloudflare (R2), Firebase ; identifiant d'app au nom de l'entreprise ; téléphones de test.
2. Étape 0 — monorepo, Docker Compose (Postgres/PostGIS, Redis), CI, tokens et composants de base, schéma Drizzle v1, test expo-video vs react-native-video.
3. Étape 1 — Compte : code SMS, Google, Apple, onboarding, profil, photos, intérêts, réglages (dont Apparence).
4. Étape 2 — Plans : création en 2 écrans, fiche, participation, liste d'attente, lien partageable, page web Nuxt.
5. Étape 3 — Découverte : Accueil, Explorer (mosaïque, carte inclinée), Disponible maintenant, filtres.
6. Étape 4 — Échanges : messagerie de groupe et privée (Socket.IO), push, centre de notifications.
7. Étape 5 — Confiance : présence, Moments (photo + vidéo ≤ 30 s), badges, signalements, blocages, admin.
8. Étape 6 — Personnes : découverte, profils publics, connexions, demandes, preuve sociale « tes potes y vont ». Synchro des contacts ensuite (v1.1).
9. Étape 7 — Bêta fermée à Douala : tests sur vrais téléphones (Android d'entrée de gamme, iPhone, pliable), mesure de la North Star.

## 🏗️ Decisions récentes (AAAA-MM-JJ — décision — pourquoi ; les durables migrent dans PROJECT_CONTEXT § 10)
* 2026-12-14 — Découverte sociale : pas de pistage publicitaire, « tes potes y vont », recommandations par règles, synchro des contacts en v1.1 — reportées en § 3 (RM-24 à RM-29) et § 10.
* 2026-12-08 — Stack TS (Expo, Nuxt, Hono, Drizzle/PostGIS, BullMQ, Socket.IO) en monorepo — reportée en § 10.
* 2026-12-08 — Vidéo courte au MVP, compression dans l'app, ffmpeg dans le worker, R2 — reportée en § 10.
* 2026-12-08 — iOS et Android à égalité, pliables inclus ; icônes Phosphor ; carte inclinée MapLibre + Protomaps — reportées en § 10.

## ✅ Done (10 dernières, plus récente en haut)
* 2026-12-24 — Mascotte nommée Livi, rôles et limites (RM-31) ; planche mise à jour.
* 2026-12-23 — Nom Livit retenu ; séries (v1.1), mascotte et motifs géométriques validés ; planche mascotte dans la maquette.
* 2026-12-14 — Maquettes corrigées (Phosphor plein, carte inclinée, vidéo, tes potes y vont, Apple, réglages).
* 2026-12-14 — PRD v0.4 et specs UI/UX v1.3 réécrits avec toutes les décisions (`docs/PRD.md`, `docs/UI-UX.md`).
* 2026-12-14 — Volet découverte sociale et recommandations ajouté à PROJECT_CONTEXT.md.
* 2026-12-08 — Stack et librairies validées (voir PROJECT_CONTEXT § 10).
* Avant 2026-12-08 — Kit de marque Livit (logo « L en mosaïque », icônes iOS/Android, favicons, réseaux sociaux).
* 2026-12-06 — Maquettes : 48 écrans (`docs/design/maquettes/`).
