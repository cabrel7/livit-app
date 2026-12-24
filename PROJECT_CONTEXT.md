# CONTEXT — Livit

tier_domaine: complexe      # lean | standard | complexe | critique  (sensibilité : paiement / auth / données perso / multi-tenant)
tier_codebase: nouveau    # nouveau | actif | legacy  (legacy = pas de modification en masse, plan par étapes)
<!-- Fixés à la création du projet. Données perso, rencontres entre inconnus et médias publics : auth, présence, messagerie, Moments et modération passent en critique (voir § 0). -->

## 0. Mode d'emploi (pour l'assistant — à lire avant de lire ou d'écrire ce fichier)
**Rôle des trois fichiers** — une information n'a qu'une place :
- `CLAUDE.md` : règles de travail courtes, chargées à chaque tour (stack, commandes, conventions, invariants).
- `PROJECT_CONTEXT.md` (ce fichier) : la RÉFÉRENCE stable — ce qui reste vrai d'une session à l'autre.
- `PROJECT_STATE.md` : l'avancement (en cours, fait, bloquant, prochaine action). Jamais ici.

**Lire** : par section, jamais en entier. `grep -n '^## ' PROJECT_CONTEXT.md` donne la table ; lis seulement les
sections utiles (Read avec offset = ligne du titre, limit = jusqu'au titre suivant). Un hook refuse la lecture
intégrale au-delà de 300 lignes.

| Tâche | Sections à lire |
|---|---|
| Nouvelle feature (cadrage, critères Given/When/Then) | 1, 2, 3, 5 |
| Backend / API | 3, 7, 8, 11, 13 |
| Frontend / mobile | 4, 5, 8, 12, 13 |
| Base de données / migrations | 3, 7, 10, 13 |
| Paiement, e-mail, services tiers | 3, 9, 11 |
| Revue, sécurité | 3, 11 |
| Déploiement, CI | 13, 14 |

**Écrire** (tu tiens ce fichier à jour, l'humain valide) :
1. Garde les titres `## N. …` exactement (numéro et nom) : agents et hooks s'y repèrent. Détaille avec des `###`.
2. Une information = un seul endroit. Mets à jour la ligne existante au lieu d'ajouter une variante ; supprime ce
   qui est devenu faux.
3. Factuel et vérifiable : chemins de fichiers, noms exacts (tables, routes, composants, variables), valeurs. Des
   listes et des tableaux, pas de prose.
4. Inconnu ou ambigu → `TODO(question): …` dans la section, et la question dans § 15. Ne jamais supposer ni inventer.
5. Règle métier découverte en codant → § 3 avec un identifiant (`RM-07`) ; décision durable → § 10. Dis-le dans ton
   résumé de fin de tâche.
6. Taille : vise moins de 300 lignes au total. Une section qui dépasse ~60 lignes → déplace le détail dans
   `docs/<sujet>.md` et laisse ici 3 lignes de résumé + le lien.
7. Secrets : jamais de valeur (clé, mot de passe, URL avec identifiants) — seulement le NOM de la variable.

**Tier** : relis les deux lignes `tier_*` en tête. Une feature qui touche auth, paiement, données perso ou crée un
nouveau modèle de données passe en **critique** le temps de cette feature, quel que soit le tier du projet.

## 1. Produit
- Pour qui : adultes (18+) à Douala qui veulent sortir, faire une activité ou rencontrer du monde ; organisateurs (particuliers, clubs, coachs, lieux).
- Problème résolu : trouver quelque chose à faire et quelqu'un avec qui le faire ; sortir du chaos des groupes WhatsApp pour organiser.
- Proposition de valeur : transformer une envie de sortir en expérience réelle, avec des inconnus de confiance.
- Dans le périmètre (MVP) : compte (SMS, Google, Apple), profils, plans spontanés et programmés, Disponible maintenant, Explorer (mosaïque, carte, Moments), participation et approbation, présence, Moments photo + vidéo courte, badges, personnes et connexions, messagerie, notifications, signalement, blocage, admin, page web publique d'un plan, mascotte Livi (identité de l'app), synchro des contacts (« Retrouve tes potes »), séries hebdomadaires.
- Hors périmètre (explicitement) : paiement et réservation (Mobile Money plus tard), abonnés, likes publics, classements, premium, live, IA conversationnelle, recherche d'adresses, multi-pays, pistage publicitaire entre applications (retargeting), fil d'abonnés.
- North Star : expériences réellement réalisées par semaine (plan ayant eu lieu avec au moins 2 présents).
- Sources : `docs/PRD.md` (v0.4), `docs/UI-UX.md` (v1.3), `docs/design/maquettes/`.

## 2. Utilisateurs & rôles
| Rôle | Peut | Ne peut pas |
|---|---|---|
| Visiteur web | Voir la page publique d'un plan (photo, titre, date, quartier, places) | Voir le point de rendez-vous précis, les participants, s'inscrire sans l'app |
| Membre (18+, vérifié par SMS) | Tout : créer, rejoindre, publier, se connecter, écrire | Écrire en privé sans connexion acceptée ; publier un Moment sans présence confirmée |
| Organisateur (créateur d'un plan) | Gérer son plan : demandes, participants, attente, modifier, annuler, partager | Faire l'appel ; voir l'identité des présents au-delà du nombre de confirmés |
| Modérateur / admin | File de signalements, masquer, suspendre, retirer un badge, attribuer « Organisateur partenaire » | Voir des positions d'utilisateurs (jamais stockées) |

## 3. Règles métier
- RM-01 : tout membre majeur et vérifié peut créer un plan dès l'inscription ; aucun statut d'organisateur requis.
- RM-02 : création en 2 écrans ; défauts : Maintenant, 8 places, gratuit, inscription directe.
- RM-03 : une inscription n'est jamais comptée deux fois (unicité plan + membre) ; un plan complet refuse les inscriptions directes et propose la liste d'attente.
- RM-04 : quand une place se libère, le premier de la liste d'attente est promu et notifié.
- RM-05 : une demande en attente n'est pas un participant confirmé.
- RM-06 : statut d'un plan : `draft → published → open ↔ full → ongoing → completed`, ou `cancelled` ; `ongoing`/`completed` posés par une tâche planifiée selon l'heure.
- RM-07 : un plan modifié (heure, lieu) ou annulé notifie tous les inscrits.
- RM-08 : la carte n'affiche que des plans, jamais des personnes ; pin = point de rendez-vous public, ou centre du quartier pour un plan privé.
- RM-09 : présence pendant le plan : notification « Ça se passe comment ? » (Je suis là / Pas pu venir) ; à la fin : « Comment c'était ? » (Super / Bien / Bof). Répondre = présence déclarée. L'organisateur ne fait pas l'appel.
- RM-10 : présence vérifiée = déclarée + une vérification ponctuelle, autorisée, à moins de 200 m du point de rendez-vous ; seul oui/non est enregistré. Refuser la localisation n'empêche pas de déclarer.
- RM-11 : un plan est « réalisé » s'il a au moins 2 présents distincts de l'organisateur ; sans aucune confirmation, il ne compte pas.
- RM-12 : un plan compte pour un badge avec ≥ 2 présences vérifiées ou ≥ 3 déclarées ; mêmes personnes comptées une fois par niveau ; plafond hebdomadaire ; durée minimale pour « Organisateur de confiance ». Seuils en configuration.
- RM-13 : niveaux : Premier plan (1 réalisé), Habitué des plans (3), Organisateur de confiance (10 + faible annulation/absence + aucun signalement fondé + identité vérifiée), Organisateur partenaire (attribué par l'équipe). Un badge ne s'achète pas et peut être retiré.
- RM-14 : un Moment n'est publié que par un participant à présence confirmée, dans les 7 jours après le plan, rattaché à ce plan.
- RM-15 : un Moment = 1 à 5 médias (photos et vidéos mêlées), vidéo ≤ 30 s, légende courte, visibilité Public ou Participants.
- RM-16 : une seule réaction ; pas de compteur d'abonnés ni de tri par réactions ; Moments triés par fraîcheur et proximité.
- RM-17 : une personne visible sur un Moment peut demander son retrait ; modération a posteriori sur signalement.
- RM-18 : « Se connecter » envoie la demande en un tap, annulable quelques secondes ; la conversation privée s'ouvre seulement après acceptation.
- RM-19 : un refus ne déclenche aucune nouvelle sollicitation automatique ; un membre bloqué ne voit plus et ne contacte plus le bloqueur.
- RM-20 : seul l'âge est affiché, jamais la date de naissance.
- RM-21 : à la publication d'un plan, carte flottante « C'est publié ! » avec un seul bouton Partager (menu natif, message + lien) ; fermeture par glissement, tap à côté ou délai.
- RM-22 : un utilisateur arrivé par un lien retrouve le plan d'origine après inscription.
- RM-23 : chaque plan enregistre un lieu (nom, catégorie, point) dans la base de lieux Livit, réutilisée plus tard pour la recherche.
- RM-24 : preuve sociale « N de tes potes y vont » sur un plan : ne compte et ne montre que des connexions acceptées, jamais des inconnus, et exclut les membres qui ont activé « Masquer mes participations ».
- RM-25 : recommandations au MVP par règles simples (proximité, heure, catégorie et intérêts, plans de mes connexions, signaux « Pas pour moi ») ; elles visent les plans réalisés, jamais le temps passé dans l'app. Seules les actions dans Livit servent, aucune donnée d'autres applications.
- RM-26 : l'utilisateur peut voir pourquoi un plan lui est proposé (« Près de toi », « 2 de tes potes y vont ») et remettre ses préférences de recommandation à zéro.
- RM-27 : synchro des contacts facultative, proposée à l'onboarding et dans les réglages, précédée d'une explication claire ; refuser n'empêche rien ; accès partiel aux contacts géré.
- RM-28 : un membre n'apparaît en suggestion de contact que s'il a activé « Mes contacts peuvent me trouver » (activé par défaut, désactivable) et n'est pas bloqué ; la suggestion montre seulement prénom et photo, le reste du profil suit les règles habituelles.
- RM-29 : le carnet d'adresses n'est jamais stocké en clair ; seules des empreintes HMAC des numéros sont gardées pour prévenir « X vient d'arriver », avec suppression possible à tout moment (réglage et suppression de compte).
- RM-30 : une série compte des semaines consécutives avec au moins un plan réalisé (présence confirmée), jamais des ouvertures d'app ; un joker par série ; aucune notification culpabilisante.
- RM-31 : Livi (mascotte) ne parle que dans ses propres messages : accueil, suggestions avec raison, pote arrivé, encouragement (une fois par semaine au plus, hors heures calmes, désactivable), moments joyeux ; jamais dans les notifications utiles, la sécurité ou les erreurs graves ; pas de conversation.

## 4. Terminologie
| Terme métier | Nom dans le code | Définition |
|---|---|---|
| Plan | `activity` | Activité proposée par un membre (spontanée, programmée, récurrente) |
| Organisateur | `activity.organizerId` | Créateur du plan (relation, pas un rôle) |
| Participation | `activity_participant` | Inscription d'un membre à un plan, avec statut |
| Présence | `presence` (`declared`, `verified`) | Confirmation qu'un inscrit était là |
| Plan réalisé | `activity.isCompleted` + règle RM-11 | Plan qui compte pour la North Star et les badges |
| Moment | `moment`, `moment_media` | Souvenir photo/vidéo d'un plan réellement vécu |
| Connexion | `connection` | Lien mutuel entre deux membres |
| Badge | `user_badge`, `badge_level` | Niveau d'organisateur gagné |
| Disponible maintenant | `feed/now` | Plans ouverts qui commencent bientôt, en swipe vertical |
| Lieu | `place` | Point de rendez-vous nommé, base de lieux Livit |
| Intention | `user.intentions` | Amitié, Sorties, Sport, Rencontres… |

## 5. Parcours clés
1. Plan spontané : Accueil → Disponible maintenant (swipe vertical) → Je participe → conversation de groupe → notification de présence → Comment c'était ? → partager un Moment.
2. Plan programmé : Explorer (mosaïque ou carte) → fiche du plan → Je participe ou demande → acceptée → rappel → présence.
3. Organiser : bouton Créer → Ton plan → Les détails → publication en arrière-plan → carte Partager → Gérer mon plan (demandes, participants, attente).
4. Arriver par un lien : WhatsApp → page web du plan (Nuxt) → ouvrir ou installer l'app → inscription → retour au plan → rejoindre.
5. Personnes : Personnes (mosaïque) → profil public → Se connecter → acceptation (Messages > Demandes) → conversation privée.
6. Moments : Explorer > Moments → Voir l'activité → Rejoindre la prochaine édition.
7. Onboarding : Bienvenue → numéro → code SMS → profil (photo, prénom, date de naissance, ville) → intérêts et intentions → Accueil.

## 6. Architecture
- `apps/mobile` : Expo (iOS + Android), expo-router, features dans `src/features/<feature>/`.
- `apps/web` : Nuxt SSR — `/p/[slug]` page publique d'un plan (Open Graph), site, `/admin` (Nuxt UI, accès modérateurs).
- `apps/api` : Hono sur Node ; modules `auth, profiles, activities, participation, presence, badges, moments, media, places, people, connections, messaging, notifications, reports, admin` ; process web (HTTP + Socket.IO) et process worker (BullMQ) séparés.
- `packages/shared` : schémas Zod (contrat), types, constantes (statuts, seuils par défaut). `packages/db` : schéma Drizzle, migrations, seed. `packages/ui-tokens` : couleurs, typo, rayons, espacements, clair/sombre.
- Frontières : mobile et web n'accèdent qu'à l'API (client RPC) ; seul `apps/api` importe `packages/db` ; un module n'importe pas le `service` d'un autre module sans passer par son interface exportée.
- Flux principal : app → API (REST /v1) → PostgreSQL/PostGIS ; effets différés (notifications, médias, badges, statuts) → BullMQ → worker ; temps réel → Socket.IO (salons par conversation et par utilisateur, adaptateur Redis).
- Médias : app compresse → URL signée → envoi direct (multipart, reprise) vers R2 → API déclare → worker (sharp / ffmpeg) produit les variantes → publication.

## 7. Modèle de données
- Schéma source : `packages/db/src/schema/` (Drizzle). Détail complet : `docs/data-model.md` (TODO : à créer à l'étape 0).
- Toutes les tables : `id` (uuid), `created_at`, `updated_at`. Suppression de compte : statut + anonymisation, pas de suppression brute.

| Domaine | Tables | Points clés |
|---|---|---|
| Comptes | `users`, `user_photos`, `user_interests`, `user_settings`, `devices` + tables Better Auth | téléphone unique, `birth_date` privée, `appearance` (system/light/dark) ; `user_settings.discoverable_by_contacts` (défaut vrai), `hide_participations` (défaut faux) |
| Plans | `activities`, `activity_participants`, `places`, `favorites` | `public_point` geography(Point) + index GiST, `exact_point` (participants confirmés), `status`, `slug`, `capacity_min/max`, `join_mode` ; unicité (activity_id, user_id) ; index (status, starts_at) |
| Présence | `presences` | `level` (declared/verified), `source`, unicité (activity_id, user_id) ; aucune coordonnée |
| Moments | `moments`, `moment_media`, `moment_reactions`, `media` | `media.kind` (photo/video), `variants` (json), `duration_s`, `moderation_status`, `blurhash` |
| Social | `connections`, `blocks`, `contact_hashes` | `connections.context_activity_id`, statut pending/accepted/declined/cancelled ; `contact_hashes` : propriétaire, empreinte HMAC, date — jamais de numéro en clair |
| Messagerie | `conversations`, `conversation_members`, `messages` | `type` (private/activity_group), `messages.type` (text/photo/system) ; index (conversation_id, created_at) |
| Badges | `badge_levels`, `user_badges`, `organizer_stats` | seuils en config ; `revoked_at` |
| Confiance | `reports`, `audit_logs`, `notifications` | `reports.target_type` (user/activity/moment/message) |

## 8. API & contrats
- Style et préfixe : REST JSON `/v1`, routes déclarées avec `@hono/zod-openapi` (doc OpenAPI générée) ; clients mobile et web via le client RPC typé de Hono.
- Authentification : Better Auth — code SMS (numéro), Google, Apple ; jeton porteur pour le mobile (stockage `expo-secure-store`), cookie pour le web et l'admin ; révocation par appareil.
- Format d'erreur : `{ "error": { "code": "ACTIVITY_FULL", "message": "...", "details": {} } }` ; codes stables dans `packages/shared/src/errors.ts`.
- Pagination : par curseur (`cursor`, `limit`) ; limites de débit sur codes SMS, connexion, messages, demandes de connexion.
- Temps réel : Socket.IO, salons `conversation:<id>` et `user:<id>` ; au retour du réseau, resynchronisation par l'API.
- Types / schémas partagés (le contrat) : `packages/shared/src/schemas/`.

## 9. Intégrations externes
| Service | Usage | Mode test / sandbox | Variables (noms seulement) |
|---|---|---|---|
| Cloudflare R2 | Photos, vidéos, fichier de carte PMTiles | Bucket `livit-dev` séparé | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PUBLIC_URL` |
| Expo Push (FCM + APNs) | Notifications push | Builds de dev EAS | `EXPO_ACCESS_TOKEN` |
| Fournisseur SMS | Codes de vérification | TODO(question): fournisseur à choisir (§ 15) | `SMS_PROVIDER`, `SMS_API_KEY` |
| Google / Apple Sign-In | Connexion | Identifiants de dev | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `APPLE_CLIENT_ID`, `APPLE_KEY_ID`, `APPLE_TEAM_ID`, `APPLE_PRIVATE_KEY` |
| Protomaps (PMTiles sur R2) + MapLibre | Fond de carte OSM, style Livit | Même fichier | `MAP_TILES_URL` |
| Sentry | Erreurs (app, web, API) | Environnement `development` | `SENTRY_DSN` |
| PostHog | Statistiques produit, North Star | Projet de dev | `POSTHOG_KEY` |
| Modération d'images | Photos et images extraites des vidéos | TODO(question): service à choisir (§ 15) | `MODERATION_API_KEY` |

## 10. Décisions d'architecture
- 2026-12-06 — Explorer : mosaïque + onglet Moments + toggle Liste/Carte — Moments liés à des expériences réelles — feed TikTok libre écarté.
- 2026-12-06 — Disponible maintenant en swipe vertical plein écran — décision rapide, un plan à la fois — swipe gauche/droite (Tinder) écarté.
- 2026-12-06 — Présence déclarée par les inscrits + vérification sur place facultative — l'organisateur ne connaît pas les participants — appel par l'organisateur écarté.
- 2026-12-08 — Stack TypeScript de bout en bout (Expo, Nuxt, Hono) en monorepo — un langage, contrat partagé, système multi-agent — Laravel + Vue/Capacitor et Flutter écartés.
- 2026-12-08 — Librairie d'abord : pas de réimplémentation de ce qu'une librairie maintenue fait déjà.
- 2026-12-08 — iOS et Android à égalité dès le MVP, pliables inclus — une grande part des jeunes utilisateurs est sur iPhone — « Android d'abord » écarté.
- 2026-12-08 — Unistyles pour les styles — thème clair/sombre/système et breakpoints performants — NativeWind écarté.
- 2026-12-08 — Icônes Phosphor — choix de design — Lucide écarté.
- 2026-12-08 — Socket.IO + Redis pour le temps réel au MVP — salons et reconnexion inclus — service géré (Ably, Pusher) gardé en plan B.
- 2026-12-08 — Admin dans l'app Nuxt (`/admin`) — une app web de moins à maintenir — app séparée écartée.
- 2026-12-08 — Carte : MapLibre + Protomaps (PMTiles sur R2), vue inclinée (pitch), pas de bâtiments 3D — coût quasi nul — tuiles OSM publiques (interdites en prod) et MapTiler écartés.
- 2026-12-08 — Point de rendez-vous posé à la main sur une carte à la création ; base de lieux Livit alimentée par les plans ; recherche d'adresses plus tard.
- 2026-12-08 — Stockage R2 (compte activé avec un moyen de paiement) — offre gratuite, pas de frais de sortie — stockage sur le VPS derrière le CDN écarté (règles Cloudflare sur la vidéo).
- 2026-12-08 — Vidéo courte dans les Moments dès le MVP (≤ 30 s) — usage type statut/story — « vidéo en v2 » du PRD annulé.
- 2026-12-08 — Vidéo : compression dans l'app (react-native-compressor, H.264 720p, ~1,2–1,5 Mbit/s) → envoi multipart avec reprise vers R2 → ffmpeg dans le worker (MP4 faststart 720p + 480p, aperçu, blurhash, métadonnées supprimées) — HLS plus tard ; Cloudflare Stream/Mux si le volume explose.
- 2026-12-08 — Lecture : autoplay toujours (pas de réglage data), contrôles natifs masqués, interface sur mesure, groupe de 3 lecteurs réutilisés, préchargement des 2 suivants, cache disque — choix expo-video ou react-native-video après test (§ 15).
- 2026-12-14 — Pas de pistage publicitaire entre applications — pas de modèle publicitaire, demande d'autorisation sur iOS — personnalisation avec les seules actions dans Livit à la place.
- 2026-12-14 — Découverte sociale centrée sur le plan (« tes potes y vont ») — rassembler autour d'un plan plutôt que suivre des gens — fil d'abonnés écarté.
- 2026-12-14 — Recommandations par règles SQL/PostGIS dans l'API au MVP, algorithme appris plus tard avec les plans réalisés comme objectif — pas assez de données au lancement — moteurs séparés écartés.
- 2026-12-23 — Nom Livit retenu (vérification OAPI avant les stores) — titre de store avec précision car une app homonyme existe.
- 2026-12-24 — Mascotte redessinée : petit personnage rond en dégradé corail-rose, tuiles de la mosaïque sur le ventre, baskets, antenne avec le point « live » — la boule jaune faisait emoji et le « L » corail faisait monstre.
- 2026-12-24 — Mascotte nommée Livi, présente dès le MVP car elle porte l'identité de l'app, personnalité de l'app (accueil, suggestions, annonces, fêtes) avec plafond d'une relance par semaine — Spark et un chatbot compagnon écartés.
- ~~2026-12-23 — Séries hebdomadaires en v1.1, mascotte, motifs géométriques modernes — l'app vise au-delà du Cameroun — motifs textiles écartés.~~ (séries avancées au MVP le 2026-12-24)
- 2026-12-24 — Synchro des contacts (empreintes HMAC, clé `CONTACT_HASH_SECRET`, opt-in, réglage « Mes contacts peuvent me trouver »), annonces de potes et séries hebdomadaires dès le MVP ; motifs géométriques modernes maintenus — la boucle sociale fait partie de la v1 — v1.1 écartée.
- ~~2026-12-14 — Synchro des contacts en v1.1, empreintes HMAC (clé `CONTACT_HASH_SECRET`), opt-in, réglage « Mes contacts peuvent me trouver » — levier de rétention, peu utile avant d'avoir des inscrits — comparaison PSI/OPRF écartée pour l'instant.~~ (avancée au MVP le 2026-12-24)

## 11. Sécurité & données sensibles
- Données personnelles : téléphone, e-mail, date de naissance, photos, intentions (dont rencontres amoureuses), messages, présences. Stockées dans PostgreSQL et R2 ; jamais dans les logs (pino avec masquage).
- Position : aucune position d'utilisateur stockée (invariant 1) ; médias nettoyés de leurs métadonnées GPS (invariant 3).
- Règles d'accès : point de rendez-vous précis et liste des participants réservés aux participants confirmés ; profils et Moments selon `user_settings` ; blocage appliqué dans toutes les requêtes (profils, recherche, messages, Moments, suggestions de contacts, preuve sociale) ; participations visibles des seules connexions, sauf « Masquer mes participations ».
- Contacts : empreintes HMAC seulement, clé `CONTACT_HASH_SECRET` côté serveur, suppression sur demande ; explication obligatoire avant la demande d'accès (règles Google Play et Apple).
- Âge : 18+ déclaré à l'inscription ; TODO(question): contrôle renforcé (§ 15).
- Secrets : variables d'environnement validées au démarrage (`@t3-oss/env-core`), fichiers `.env` jamais commités ; noms listés en § 9.
- Conformité : loi camerounaise sur la protection des données personnelles (TODO(question): validation juridique, § 15) ; règles des stores sur les contenus utilisateurs (signalement, blocage, modération, suppression de compte dans l'app) ; connexion Apple obligatoire puisque Google est proposé.

## 12. UI, design system & mobile
- Tokens : `packages/ui-tokens` (source : `docs/UI-UX.md` § 2 et § 3). Palette : Coral `#FF5B55` (actions), Electric Violet `#7557E8`, Sunshine `#FFBD45`, Mint `#30BFA3`, Blue `#4385F5`, Pink `#F08AB5`, Deep Ink `#171923`. Sombre : fond `#12141C`, surface `#1E212D`, texte `#F4F4F0` (contrastes à vérifier).
- Typo : Plus Jakarta Sans (titres), Inter (interface). Grille de 4 px. Rayons 10 à 28 px selon le composant.
- Icônes : Phosphor uniquement — Fill (objets), Bold (flèches, plus, croix, recherche, filtres), Duotone (listes de réglages) ; jamais de trait fin. Emojis : embarqués (TODO(question): Twemoji ou Noto) ; jamais dans les boutons ni sur les écrans de sécurité.
- Interface immersive : contenu plein écran, en-tête en onglets texte + icônes, barre du bas flottante en verre (expo-blur), mosaïque à grandes cartes (~3 par écran, écart 6 px).
- Composants de base à créer à l'étape 0 puis réutiliser : `ActivityCard`, `MomentCard`, `ProfileCard`, `MapPin`, `TabBarGlass`, `TopTabs`, `StatusChip`, `BadgeChip`, `BottomSheet`, `FloatingToast`, `EmptyState`, `VideoFeedPlayer`.
- Thèmes : Système (défaut), Clair, Sombre ; écrans de référence en sombre : Accueil, Explorer, Messages.
- Responsive : largeur réelle (breakpoints Unistyles), recalcul au pliage ; mosaïques 2 colonnes (téléphone) et 3 (déplié) ; plein écran centré avec largeur max ; zones sûres (`react-native-safe-area-context`).
- Accessibilité : mouvements réduits respectés (swipe, badges), info jamais portée par la couleur seule, libellés sur icônes ambiguës.
- Mobile : Expo SDK (TODO(question): version à figer à l'étape 0), expo-router, `expo-secure-store` (jetons), MMKV (cache TanStack Query, hors-ligne en lecture), expo-updates (correctifs OTA), liens universels et App Links (domaine définitif requis).

## 13. Exécution des contrôles
- Tests ciblés (local, lancés par le gate) : `pnpm turbo test --filter=<package>` (Vitest).
- Verrou des tests : `VITEST_LOCK=/tmp/livit-vitest.lock` (une seule exécution à la fois).
- Contrôles lourds et où ils tournent (CONTROLES_LOURDS) : typecheck global, lint global, suite complète, build mobile (EAS) et web → CI.
- Base de test / données de seed : PostgreSQL + PostGIS via Testcontainers pour les tests d'API ; `pnpm --filter @livit/db db:seed` (quartiers de Douala, catégories, comptes de démo).
- E2E : Maestro (mobile, builds de dev) et Playwright (page publique et admin Nuxt) — TODO(question): confirmer les outils (§ 15).

## 14. Environnements & déploiement
| Env | URL | Déploiement | Qui valide |
|---|---|---|---|
| dev | local (Docker Compose : Postgres/PostGIS, Redis) | `pnpm dev` | — |
| staging | TODO | Docker sur VPS + EAS (canal preview) | Dylan |
| prod | TODO | Docker sur VPS + EAS (canal production) + stores | Dylan et Cabrel |
- CI : `.github/workflows/ci.yml` (TODO : à créer) — install, typecheck, lint, tests, build.
- Hébergement : VPS proche des utilisateurs, latence depuis Douala à tester ; sauvegardes automatiques de la base.

## 15. Questions ouvertes
- Domaine pour Livit : bloque les liens universels et App Links.
- Fournisseur SMS (coût, délivrabilité au Cameroun, alternative par WhatsApp).
- Service de modération des images et des vidéos.
- Lecteur vidéo : expo-video ou react-native-video, après test (première image, fluidité, mémoire) sur Android d'entrée de gamme et iPhone.
- Seuils définitifs des badges et du plafond hebdomadaire ; délai de 7 jours pour publier un Moment.
- Contrôle d'âge renforcé ; validation juridique (protection des données, droit à l'image).
- Jeu d'emojis embarqué (Twemoji ou Noto).
- Mascotte Livi : vérifier le nom (homonyme dans la santé) et la ressemblance du dessin avec des mascottes existantes.
- Outils e2e (Maestro, Playwright) ; version d'Expo SDK.
- Libellés exacts des réglages « Mes contacts peuvent me trouver » et « Masquer mes participations ».
- Maquettes restant à faire (`docs/UI-UX.md` § 22) : fiche d'un plan dans le nouveau style, lecteur vidéo détaillé, envoi d'un Moment en cours, versions pliables, Retrouve tes potes, séries.
