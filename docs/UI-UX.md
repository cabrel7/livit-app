# Spécifications UI/UX — Livit (nom de travail)

**Version :** 1.3 — Document de travail (14 décembre 2026)
**Statut :** base de conception UI/UX · **Marché :** Cameroun (pilote : Douala) · **Public :** adultes de 18 ans et plus
**Nom :** Livit · **Plateformes :** iOS et Android à égalité (téléphones pliables inclus) ; web mobile pour les pages publiques des plans
**Maquettes de référence :** `docs/design/maquettes/` · **Besoin produit :** `docs/PRD.md` (v0.4)

## Ce qui change depuis la v1.2

- La section « Mises à jour du 6 décembre » (ancienne § 27) est intégrée dans le corps du document ; il n'y a plus de version en 6 étapes ni d'écran « Qui était là ? ».
- Icônes : **Phosphor** à la place de Lucide.
- **Vidéo courte (≤ 30 s) dans les Moments** dès le MVP ; lecteur vidéo sur mesure.
- Carte : **vue inclinée**, pas de bâtiments en 3D.
- Nouvelle section **Découverte sociale** : « tes potes y vont », raison d'une recommandation, réglages de visibilité, synchro des contacts, séries.
- Responsive : iPhone, Android et **pliables** ; nouvelle règle d'emojis et de langage local ; motifs graphiques.

---

# 1. Présentation du produit

## 1.1. Vision

Une application sociale qui permet aux adultes de découvrir des plans autour d'eux, de rencontrer de nouvelles personnes et de vivre des expériences individuelles ou collectives. Elle transforme une envie de sortir en expérience réelle.

Ce n'est ni un réseau social classique (publications, likes, abonnés), ni une application de rencontre, ni un outil de réservation ou de gestion d'événements.

## 1.2. Promesse

**Découvrir des plans. Rencontrer des personnes. Vivre des expériences.** Slogan de marque : « Go out. Live more. »

L'utilisateur ouvre l'application sans projet précis et trouve vite quelque chose qui lui donne envie : « Je suis libre maintenant, qui est dispo ? », « Je veux faire du sport avec de nouvelles personnes », « Je veux sortir ce soir », « Je veux organiser quelque chose et trouver du monde ».

## 1.3. Principes fondamentaux

1. Les plans sont le principal point d'entrée.
2. Les rencontres prolongent les plans.
3. La proximité géographique prime pour les plans ; les affinités et intentions priment pour les personnes.
4. Les plans peuvent être spontanés ou programmés, individuels ou collectifs.
5. Les intentions (amitié, sorties, sport, nouvelles connaissances, rencontres) sont déclarées et contrôlées par l'utilisateur ; les rencontres amoureuses en sont une parmi d'autres.
6. La sécurité et le consentement sont intégrés dans les parcours : chacun choisit s'il est trouvable.
7. Le contenu partagé (Moments) vient toujours d'une expérience réellement vécue.
8. On montre qui tu connais autour d'un plan, pas des gens à suivre.
9. L'ambiance est humaine et chaleureuse, jamais corporate.
10. Le contenu occupe l'écran : l'interface s'efface au profit des photos et des vidéos.

---

# 2. Direction artistique

## 2.1. Colorful Lifestyle

Esthétique claire, lumineuse, colorée, fun et spontanée, moderne et premium, très visuelle, chaleureuse et humaine. Le mode clair est la référence ; le mode sombre est proposé dans les réglages (voir § 2.4).

À éviter : le réseau social générique, les interfaces administratives, les tableaux de bord, les cartes uniformes sans hiérarchie, les couleurs sans logique, les photos artificielles ou publicitaires, les dégradés décoratifs systématiques, les « maquettes à l'ancienne » avec de grands espaces vides et des boutons qui mangent la place.

## 2.2. Palette de référence (mode clair)

| Couleur | Code | Utilisation |
| --- | --- | --- |
| Pure White | #FFFFFF | Fond principal |
| Warm Canvas | #F7F7F2 | Fond secondaire |
| Deep Ink | #171923 | Texte principal |
| Texte secondaire | #5E6070 | Métadonnées (plus foncé que l'ancien Muted #777985, pour la lisibilité) |
| Coral | #FF5B55 | Actions principales |
| Electric Violet | #7557E8 | Découverte, recommandations, « ce soir » |
| Sunshine | #FFBD45 | Mises en avant, « week-end » |
| Mint | #30BFA3 | Disponibilité, « maintenant », confirmation |
| Blue | #4385F5 | Informations, catégories |
| Pink | #F08AB5 | Catégories, accents |

Les photos et vidéos restent les éléments dominants. Les couleurs de statut ont un sens fixe (Mint = maintenant, Violet = ce soir, Sunshine = week-end). Contrastes et couleurs définitives vérifiés lors du design system.

## 2.3. Logo et marque

Symbole « L en mosaïque » (grande tuile, petite tuile, point jaune), mot « livit » en minuscules arrondies, slogan « Go out. Live more. ». Kit complet (icônes iOS/Android dont icône adaptative, favicons, réseaux sociaux, écran de démarrage) dans `livit-brand-kit`. Le nom reste provisoire : le symbole doit pouvoir vivre seul.

## 2.4. Thèmes : Système, Clair, Sombre

Réglages > Apparence : **Système (par défaut)**, Clair, Sombre. « Système » suit le réglage du téléphone.

| Rôle | Clair | Sombre |
| --- | --- | --- |
| Fond | #FFFFFF | #12141C |
| Surface | #F5F5EF | #1E212D |
| Texte principal | #171923 | #F4F4F0 |
| Texte secondaire | #5E6070 | #A3A5B3 |
| Séparateurs | #EEEEE6 | #272A36 |
| Violet (liens, badges) | #7557E8 | #B3A8F7 |
| Corail (alertes, destructif) | #D93B35 | #FF8A85 |

Le corail #FF5B55 des boutons principaux, les couleurs de statut et les photos ne changent pas. En sombre, la barre du bas est un peu plus claire pour rester visible. Écrans de référence en sombre : Accueil, Explorer, Messages ; les autres suivent par les composants réutilisables. Contrastes à vérifier.

## 2.5. Typographie

- **Plus Jakarta Sans** : titres et éléments éditoriaux.
- **Inter** : interface, informations secondaires, formulaires.

Titres de page grands et semi-bold ; titres de cartes bold ou semi-bold ; textes regular ; métadonnées en taille réduite ; boutons semi-bold. Respect de la taille de texte choisie dans le téléphone.

## 2.6. Ton et voix

L'application parle comme une personne, pas comme une entreprise.

**Trois registres**

1. **Français neutre** pour tout le fonctionnel : boutons, formulaires, prix, sécurité.
2. **Français familier léger** pour l'ambiance : « potes », « chaud pour sortir », « on y va ».
3. **Expressions locales** en touches rares, dans les moments de plaisir (accueil, succès, écrans vides) : une seule par écran, jamais dans un bouton. Choisies et testées avec 5 à 10 personnes de Douala, car l'argot varie selon les quartiers et les âges.

**Le registre se calme sur la sécurité** : signalement, blocage, vérification d'âge, rencontres, incidents. Langage simple, clair, sérieux, sans humour ni emoji.

| On dit | On ne dit pas |
| --- | --- |
| « On fait quoi aujourd'hui ? » | « Consulter les activités disponibles » |
| « Qui est chaud pour sortir ? » | « Rechercher des participants » |
| « Ça se passe près de toi » | « Résultats à proximité » |
| « De nouvelles têtes » | « Profils suggérés » |
| « 2 de tes potes y vont » | « 2 utilisateurs de votre réseau participent » |
| « Oups, le réseau fait des siennes, réessaie » | « Erreur de connexion (code 503) » |
| « Comment c'était ? Partage un moment » | « Évaluez votre expérience » |
| « C'est bon, t'es inscrit(e) 🎉 » | « Votre inscription a été enregistrée » |

Tous les textes sont dans des fichiers de traduction (français d'abord, anglais prévu pour le reste du Cameroun).

## 2.7. Emojis

- **Oui** dans le contenu des gens (titres de plans, légendes de Moments ; un emoji de catégorie peut être proposé) et dans quelques textes chaleureux (confirmation, bienvenue, badge obtenu) : un seul par message.
- **Non** dans les boutons, les menus et tout ce qui touche à la sécurité.
- Jeu d'emojis **embarqué** dans l'application (Twemoji ou Noto, à choisir) pour un rendu identique sur les Android d'entrée de gamme et sur iPhone.
- Un emoji ne porte jamais seul une information (les lecteurs d'écran le lisent à voix haute).

## 2.8. Motifs graphiques

Des motifs en accent, pour l'identité, jamais en fond de texte ni dans les grands flux (mosaïque, Moments, Accueil), où ce sont les photos qui parlent.

- Où : badges (le motif se complexifie avec le niveau), états vides et erreurs, onboarding, cartes de partage sans photo, écran de chargement, cadres de Moments.
- Un seul motif de base décliné ; SVG légers en tuile ; versions recolorées pour le sombre ; couleurs de la palette.
- **Décidé : motifs géométriques modernes** (cercles, vagues, tuiles arrondies rappelant la mosaïque du logo). L'application ne s'adresse pas qu'au Cameroun : pas de motifs tirés de tissus traditionnels.

## 2.9. Mascotte : Livi (dès le MVP)

- Un petit personnage rond et fun : corps en dégradé #FF7A59 → #F08AB5, trois tuiles de la mosaïque sur le ventre (Mint, Sunshine, Blue), baskets blanches à semelle violette (#7557E8), antenne terminée par le point jaune « live » (#FFBD45), grands yeux brillants. Pas de face d'emoji (boule jaune, joues roses) ni d'air de monstre (sourcils, couleur unie sombre).
- Quatre poses de base : **Salut** (onboarding), **Fête** (badge, série, plan publié), **Cherche** (aucun résultat), **Repos** (aucune discussion, rien pour l'instant).
- Lisible à 64, 40 et 24 px ; formes simples pour l'animation en Lottie. Planche de référence : artboard « Mascotte » de la maquette.
- **Rôles :** accueil, suggestions de plans avec leur raison, pote arrivé sur Livit, encouragement à sortir (une fois par semaine au plus, désactivable), animations et notifications joyeuses.
- **Voix :** première personne, uniquement dans ses messages : « Hey ! C'est Livi. J'ai trouvé trois plans qui pourraient te plaire ce week-end ! ». Un emoji au plus.
- **Jamais :** notifications utiles (plan annulé, demande acceptée, rappel), écrans de sécurité, erreurs graves, grands flux. Livi n'est pas un chatbot : il annonce, on ne lui répond pas.

---

# 3. Design system

## 3.1. Formes

| Élément | Rayon |
| --- | --- |
| Petits champs et contrôles | 10 à 14 px |
| Boutons | 14 à 18 px |
| Cartes standard | 16 à 20 px |
| Cartes immersives | 20 à 24 px |
| Grandes surfaces, feuilles du bas, modales | 22 à 28 px |
| Avatars | Circulaires |

## 3.2. Espacements

Grille de 4 px : 4, 8, 12, 16, 20, 24, 32. Exception volontaire : **6 px** entre les cartes des mosaïques.

## 3.3. Boutons

- **Principal** : fond Coral, texte blanc, hauteur tactile, états pressé, désactivé, chargement (« Je participe », « Publier le plan », « Partager »).
- **Secondaire** : surface teintée ou bordure discrète, texte Deep Ink.
- **Tertiaire** : sans fond, avec libellé si l'icône est ambiguë.
- **Bouton rond** : actions flottantes (Se connecter sur une carte profil, colonne d'actions des feeds plein écran), en verre sur les médias.

## 3.4. Champs de saisie

Texte, recherche, sélection multiple, date, heure, carte avec pin déplaçable, catégories, compteur numérique (places), description. États : normal, focus, rempli, erreur, désactivé, chargement.

## 3.5. Chips et badges

- **Chips** : catégories, intérêts, statuts (Maintenant, Ce soir, Week-end, Gratuit, Places dispo, Complet), intentions, filtres. Couleurs à sens fixe.
- **Badges d'organisateur** : petits et discrets, distincts des chips, jamais utilisés pour hiérarchiser agressivement les profils.
- **Badge de vérification** sur les profils vérifiés.

## 3.6. Cartes

- **Carte immersive de plan** (mosaïque, Accueil) : grande photo, statut, titre, catégorie, lieu, distance, participants, et si c'est le cas « 2 de tes potes y vont » avec leurs avatars.
- **Carte compacte** : carte sélectionnée sur la carte, listes.
- **Carte profil** : grand portrait, prénom, âge, zone approximative, intentions, bouton rond de connexion.
- **Carte Moment** : média plein cadre (photo ou vidéo), auteur, plan d'origine, légende, réaction, « Voir l'activité » ou « Rejoindre la prochaine édition ».
- **Pin de carte** : ballon avec vignette ronde de la photo du plan, bordure à la couleur du statut.

## 3.7. Photos et vidéos

- Expériences réelles ou crédibles, groupes variés, ambiance lumineuse, ratios adaptés ; dégradé de contraste discret sous le texte superposé.
- Chargement : aperçu flou (blurhash), puis image légère (WebP).
- Vidéos : voir § 3.10.

## 3.8. Icônes

Bibliothèque **Phosphor** uniquement, en style doux et plein : **Fill** pour les objets (maison, bulle, cloche, pin, cœur…), **Bold** pour les signes simples (flèches, chevrons, plus, croix, recherche, filtres), **Duotone** pour les icônes des listes de réglages. Pas de trait fin. Libellé quand l'action peut être ambiguë.

## 3.9. Animations et micro-interactions

Transitions entre écrans, retour à la participation, favoris, apparition des avatars, nouvelle demande, carte « C'est publié ! », retour haptique sur les actions principales, swipe vertical fluide, obtention de badge, état « Demande envoyée ». Rapides, discrètes, non bloquantes ; mouvements réduits respectés.

## 3.10. Lecteur vidéo

- Interface **sur mesure** : contrôles natifs du système masqués ; tap pour mettre en pause, appui long pour maintenir, fine barre de progression, colonne d'actions.
- **Lecture automatique** dès qu'une vidéo est visible, sans le son au départ, en boucle ; pas de réglage de data.
- Image d'aperçu affichée immédiatement, vidéo suivante préchargée : le swipe ne doit jamais montrer d'écran noir.
- Durée et indicateur de son discrets ; sous-titres non prévus au MVP.

## 3.11. Composants de base

À créer une fois et réutiliser : `ActivityCard`, `MomentCard`, `ProfileCard`, `MapPin`, `TabBarGlass`, `TopTabs`, `StatusChip`, `BadgeChip`, `BottomSheet`, `FloatingToast`, `EmptyState`, `VideoFeedPlayer`, `FriendsGoing` (avatars « tes potes y vont »), `WhyThis` (raison d'une recommandation).

---

# 4. Navigation

## 4.1. Principes d'interface immersive

- Le contenu occupe tout l'écran, comme sur TikTok : pas de gros boutons, de barres de recherche ou de rangées de chips qui mangent la place.
- En-tête minimal : deux onglets en texte (par exemple Activités | Moments) et quelques icônes (recherche, filtres, carte ou liste).
- Les catégories et filtres vivent dans un panneau du bas.

## 4.2. Barre principale

Cinq espaces : **Accueil, Explorer, Créer, Personnes, Messages**. Barre du bas **flottante, en verre foncé**, icônes seules, bouton Créer intégré au centre, état actif discret. Elle reste visible dans « Disponible maintenant » ; elle est masquée dans les parcours de création et de publication.

## 4.3. Navigation secondaire

Profil personnel, modifier le profil, Mes badges, Mes plans, Mes connexions, Mes Moments, favoris, notifications, recherche, réglages (compte, notifications, confidentialité et sécurité, apparence, langue, aide et sécurité, règles de conduite, déconnexion).

---

# 5. Accueil

**Objectif :** répondre à « Qu'est-ce que je peux faire et avec qui aujourd'hui ? » sans recherche préalable.

**Structure**

- **Barre du haut réduite** : ville (Douala), recherche, notifications, avatar.
- **Grand bloc « Disponible maintenant »** : « Hey ! On fait quoi aujourd'hui ? », un plan mis en avant (« On sort ce soir ? »), participants, distance. Il ouvre le swipe vertical (§ 7).
- **Près de toi** : rangée de grandes cartes qu'on fait défiler.
- **Ce week-end** : plans programmés à venir.
- **Avec tes potes** : plans où vont des connexions, si il y en a.
- **De nouvelles têtes** : quelques profils, sans prendre le dessus sur les plans.
- **Moments récents** (à tester).

Toucher un plan ouvre sa fiche ; un titre de section ouvre la liste ; l'avatar ouvre le profil.

---

# 6. Explorer

## 6.1. Structure

En-tête : onglets texte **Activités | Moments**, icônes recherche, filtres et **Liste / Carte**. Pas de barre de recherche ni de rangée de catégories visibles en permanence.

## 6.2. Onglet Activités — mosaïque

- Deux colonnes sur téléphone, trois sur pliable déplié ; cartes de hauteurs variables.
- **Grandes cartes** : environ 3 visibles par écran, plus l'aperçu des suivantes ; **écart de 6 px**.
- Chaque carte : statut, titre, catégorie, lieu, distance, participants, places restantes, « tes potes y vont » le cas échéant.

## 6.3. Filtres

Panneau du bas : catégories (Sport, Sorties, Food, Musique, Loisirs, Culture, Nature, Autres), moment (maintenant, aujourd'hui, demain, week-end, date), distance, prix (gratuit, payant), places disponibles, tri.

## 6.4. Vue Carte

- Plein écran, **vue inclinée** (perspective) sur un fond de carte aux couleurs de Livit ; pas de bâtiments en volume.
- Elle affiche **les plans autour de toi ou dans toute la ville**, **jamais des personnes**.
- Pins en ballon sur le point de rendez-vous public, ou au centre du quartier pour un plan privé ; couleur de statut.
- Toucher un pin ouvre une carte compacte flottante, puis la fiche.
- « Recentrer sur moi » ; localisation refusée → choix manuel de la ville ou du quartier.
- Mêmes filtres que la mosaïque.

## 6.5. Onglet Moments

- Feed vertical plein écran, un Moment à la fois ; **photos et vidéos**.
- Auteur, plan d'origine, quartier, légende, une réaction, Partager, signaler (menu), bouton bien visible « Rejoindre la prochaine édition » ou « Voir l'activité ».
- Actions en colonne de boutons en verre sur le côté.
- Pas de compteur d'abonnés ni de tri par réactions : fraîcheur et proximité.

## 6.6. États

Chargement (squelettes), aucun résultat (proposer d'élargir les filtres), aucun Moment (« Pas encore de souvenirs par ici. Sois le premier à organiser quelque chose ! »), erreur réseau, fin de liste.

---

# 7. Disponible maintenant

**Objectif :** décider vite, un plan à la fois.

- **Swipe vertical** plein écran, comme TikTok ; **pas de swipe gauche/droite** (il veut dire « je juge, je rejette », crée une ambiance de rencontre et peut blesser un organisateur).
- En haut : fermer, pill « Maintenant · N plans », accès à la carte. Petit indicateur de position sur le bord.
- **Colonne d'actions à droite** : organisateur (avatar, accès au profil), Garder, Partager, **Pas pour moi** (signal pour les recommandations, pas un rejet).
- En bas à gauche : « Maintenant · dans 25 min », titre en grand, catégorie, lieu, distance, gratuité, participants et places restantes, organisateur avec son badge, « tes potes y vont » le cas échéant.
- Bouton **« Je participe »** large, toujours visible, au-dessus de la barre du bas (qui reste affichée).
- Tap sur le média → fiche complète.

**États :** aucun plan en ce moment (proposer ce soir ou créer un plan), plan complet entre-temps (passage au suivant avec un message), localisation refusée (choix du quartier).

---

# 8. Fiche d'un plan

- **Zone média** : grande photo, retour, partager, menu, statut, titre, lieu, distance.
- **Infos essentielles** : date, heure, durée, prix, conditions, âge conseillé facultatif (information, pas une restriction).
- **Avec qui** : nombre d'inscrits, avatars, places restantes ; **« 2 de tes potes y vont »** en premier si c'est le cas.
- **Pourquoi ce plan** : raison discrète si le plan vient d'une recommandation (« Près de toi », « Tes potes y vont »).
- **À propos**, catégories et tags.
- **Organisateur** : photo, prénom, vérification, badge, accès au profil.
- **Moments des éditions précédentes** (masqué s'il n'y en a pas).
- **Point de rendez-vous** : précis seulement pour les participants confirmés ; sinon quartier ou point public.
- **Action principale** « Je participe » : directe ou sur demande (« En attente »). Autres états : Complet (liste d'attente), Annulé, Terminé, Déjà inscrit.
- **Actions secondaires** : garder, partager, signaler, écrire à l'organisateur si autorisé.
- Suggestions en fin de fiche.

## 8.1. Page web publique d'un plan

- Aperçu du lien dans les messageries : photo, titre, heure, quartier, places, gratuité.
- Page mobile : photo, infos essentielles, organisateur et badge, bouton fixe **« Rejoindre dans l'appli »**.
- Le point de rendez-vous exact et la liste des participants ne sont visibles qu'après inscription dans l'application. Après inscription, l'utilisateur retrouve ce plan.

---

# 9. Création d'un plan

**Objectif :** proposer un plan en moins d'une minute, sans formulaire administratif. Aucun statut d'organisateur requis. La barre du bas est masquée.

**Écran 1 — Ton plan :** photo, titre, catégorie, un mot facultatif pour donner envie.

**Écran 2 — Les détails :** sur un seul écran, tout prérempli :

- Quand : Maintenant (défaut), Ce soir, Aujourd'hui, Autre date ; heure ; durée.
- Où : **pin posé à la main** sur une petite carte, nom du lieu, quartier. Mention : « L'adresse précise n'est montrée qu'aux participants confirmés. »
- Places : compteur (défaut 8), minimum facultatif.
- Prix : gratuit (défaut) ou payant avec budget indicatif.
- Inscription : directe (défaut) ou sur approbation.
- « Plus d'options » : âge conseillé, conditions.

**Publication :** l'ajout se fait en arrière-plan et l'utilisateur revient où il était. Une **petite carte flottante** « C'est publié ! » propose un seul bouton **Partager** (menu de partage du téléphone avec le message et le lien). Elle se ferme en glissant vers le bas, en touchant à côté, ou seule après quelques secondes (fine barre de compte à rebours). Pas d'écran de confirmation.

**Gérer mon plan :** onglets Demandes, Participants, Attente ; Accepter et Refuser en un tap ; partager, modifier, annuler. L'organisateur voit le nombre de présents confirmés, sans faire l'appel.

---

# 10. Présence

- **Pendant le plan** : notification (y compris sur l'écran verrouillé) « [Plan] a commencé. Ça se passe comment ? » → **Je suis là** / **Pas pu venir**.
- **À la fin** : carte « Comment c'était ? » → **Super** / **Bien** / **Bof**, puis « Partager un moment ». Lien « Je n'y étais pas ».
- Répondre = **présence déclarée**. Si la personne l'autorise, une vérification ponctuelle de proximité la marque **vérifiée sur place** ; refuser n'empêche rien. Texte de permission simple et honnête : on vérifie une fois, on ne garde pas ta position.
- L'organisateur n'a rien à faire.

---

# 11. Publier un Moment

**Entrées :** carte « Comment c'était ? Partage un moment » dans la conversation de groupe (principale), notification de fin de plan, fiche du plan terminé. Pas depuis le bouton Créer (réservé aux plans).

**Un seul écran :** aperçu plein écran ; **1 à 5 médias** (photos et vidéos, 30 s maximum chacune, découpe possible) ; légende courte ; visibilité **Public** ou **Participants** ; Publier. Le plan est déjà sélectionné.

**Publication en arrière-plan** avec reprise si le réseau coupe ; un petit indicateur de progression, puis une confirmation discrète et la proposition de se connecter aux autres participants.

**Règles :** participants à présence confirmée seulement, dans les 7 jours (à valider) ; retrait sur demande d'une personne visible ; signalement à tout moment.

---

# 12. Personnes et découverte sociale

## 12.1. Personnes

- Mosaïque de **grands portraits** : prénom, âge, quartier et distance approximative, intérêts, intention.
- Onglets Pour toi | Nouveaux ; icônes recherche et filtres (intérêts, intentions).
- **Pas de swipe.** Bouton rond **Se connecter** : un tap envoie la demande, le bouton devient « Demande envoyée » et un message propose « Annuler » quelques secondes.

## 12.2. Profil public

Grande photo, prénom et âge, vérification, quartier et distance approximative, badge d'organisateur, intentions, présentation, intérêts, Moments. « Se connecter » fixé en bas. Signaler et bloquer dans le menu « … ».

## 12.3. Tes potes y vont

- Sur les cartes et fiches de plans : avatars et « 2 de tes potes y vont ».
- Ne concerne que les **connexions acceptées**, jamais des inconnus ; respecte « Masquer mes participations ».

## 12.4. Pourquoi ce plan

Petite mention sur les plans recommandés (« Près de toi », « Tes potes y vont », « Parce que tu aimes le sport ») ; dans les réglages, « Réinitialiser mes recommandations ».

## 12.5. Retrouve tes potes

- Proposé à la fin de l'onboarding et dans les réglages, **facultatif** ; un écran explique clairement ce qui est fait avant la demande d'accès aux contacts.
- Accès partiel aux contacts géré (l'utilisateur peut n'en partager qu'une partie).
- Suggestions : prénom et photo seulement, bouton Se connecter.
- Réglage **« Mes contacts peuvent me trouver »** (activé par défaut) ; notification « Un de tes contacts vient d'arriver sur Livit ».

---

# 13. Messagerie

- **Liste** : onglets Discussions et Demandes · N. Groupes de plans avec vignette carrée et étiquette de contexte (Maintenant, Ce soir) ; conversations privées avec avatar rond ; pastille pour les non-lus.
- **Conversation de groupe** : en-tête avec le plan, rappel du lieu, messages, messages système ; en fin de plan, carte « Comment c'était ? Partage un moment ».
- **Conversation privée** : mention « Vous êtes connectés depuis [plan] » ; signaler et bloquer dans le menu.
- **Demandes reçues** : Accepter et Refuser en un tap.

---

# 14. Profil personnel et badges

## 14.1. Mon profil

Grande photo, retour, modifier, réglages ; prénom, âge, vérification, badge actuel ; trois chiffres : plans rejoints, plans organisés, connexions ; carte de progression (« 3 / 10 plans réalisés ») avec lien « Voir mes badges » ; Mes Moments. Accès à Mes plans (À venir, Organisés, Passés) et Mes connexions (dernier plan fait ensemble, bouton écrire).

## 14.2. Mes badges

Badge actuel en grand, progression vers le suivant, quatre niveaux : Premier plan, Habitué des plans, Organisateur de confiance, Organisateur partenaire (attribué par l'équipe). Une phrase rappelle que seuls les plans réellement réalisés comptent, avec des présences confirmées par les participants. Animation de célébration discrète à l'obtention ; chaque niveau a son motif.

---

# 15. Onboarding

1. **Bienvenue** : mosaïque de photos, logo, promesse, « Continuer avec mon numéro », « Continuer avec Google », « Continuer avec Apple », option e-mail, confirmation des 18 ans.
2. **Ton numéro**, puis **le code** (pavé numérique, renvoi du code).
3. **Toi** : photo, prénom, date de naissance (seul l'âge est affiché), ville.
4. **Intérêts et intentions** : au moins 3 catégories, ce que tu cherches ; modifiable à tout moment.
5. **Retrouve tes potes**, facultatif.

Arrivé par un lien : retour au plan d'origine après l'inscription. Les préférences facultatives se complètent plus tard.

---

# 16. Notifications

Centre de notifications groupé par Aujourd'hui et Cette semaine, pastille pour les non-lues. Types : demande de connexion (Accepter / Refuser dans la notification), demande de participation, participation acceptée ou refusée, rappel de plan, « Ça se passe comment ? », « Comment c'était ? », changement d'heure ou de lieu, plan annulé, nouveau message, badge obtenu, nouveau Moment sur un plan suivi, contact arrivé sur Livit, série (semaine validée). Chaque notification mène à son contexte et reste configurable par type.

---

# 17. Réglages

- **Compte** : numéro, e-mail, connexions Google et Apple, déconnexion, suppression du compte.
- **Notifications** : par type.
- **Confidentialité et sécurité** : qui voit mon profil, qui peut me demander une connexion, afficher mon quartier, afficher ma disponibilité, visibilité par défaut de mes Moments, **Masquer mes participations**, **Mes contacts peuvent me trouver**, réinitialiser mes recommandations, utilisateurs bloqués, mes signalements. Rappel : « Ta position précise n'est jamais partagée. »
- **Apparence** : Système (par défaut), Clair, Sombre.
- **Langue**, **Ville**, **Aide et sécurité**, **Règles de conduite**.

---

# 18. Sécurité et confiance

- **Signaler un profil** (ou un plan, un Moment, un message) : six motifs, détails facultatifs, option de bloquer en même temps, « Envoyer le signalement ». Ton sérieux.
- **Aide et sécurité** : conseils avant une première rencontre (lieux publics, prévenir un proche), signaler et bloquer, questions fréquentes, contacter d'abord les secours en cas de danger immédiat (numéros à vérifier pour le Cameroun), « Contacter le support ».
- Vérification du compte, contrôle des demandes, protection de la localisation, modération, rencontres fondées sur le consentement mutuel.

---

# 19. États transversaux

- **Chargement** : squelettes adaptés au contenu, aperçus flous des médias.
- **États vides et erreurs** (message court et humain + action utile, illustration à motif) : aucun résultat, aucune discussion, erreur réseau, plan complet avec liste d'attente, plan annulé, localisation refusée.
- **Confirmations** : plan publié, inscription, demande envoyée, connexion acceptée, Moment publié, badge obtenu.
- **Permissions refusées** (localisation, notifications, photos, caméra, contacts) : l'application reste utilisable.
- **Hors connexion** : ce qui est déjà chargé reste consultable ; les envois en attente partent au retour du réseau.

---

# 20. Accessibilité

Contrastes suffisants, tailles de texte du téléphone respectées, zones tactiles adaptées, libellés sur les icônes ambiguës, erreurs explicites, mouvements réduits respectés (swipe, badges, autoplay), information jamais portée par la couleur ou un emoji seuls, textes alternatifs pour les médias de Moments.

---

# 21. Plateformes et responsive

- **iOS et Android à égalité**, avec les conventions de chaque système (geste de retour, retour haptique, feuilles du bas, partage natif).
- Mise en page selon la **largeur réelle de l'écran**, recalculée quand on plie ou déplie un téléphone.
- **Pliables** : mosaïques en 3 colonnes une fois dépliés ; feeds plein écran centrés avec une largeur maximale pour ne pas étirer les médias.
- Zones sûres respectées (encoche, Dynamic Island, barre de gestes).
- Tests sur un Android d'entrée de gamme, un iPhone récent et un pliable.
- Web : la page publique d'un plan, conçue d'abord pour mobile.

---

# 22. Écrans

**Maquettés (48 écrans + planche mascotte, `docs/design/maquettes/`) :** Écran de démarrage · Onboarding (Bienvenue, Numéro, Code SMS, Toi, Intérêts) · Accueil (+ sombre) · Explorer : Activités, Moments, Vue carte, Filtres (+ sombre) · Disponible maintenant · Création : Ton plan, Les détails, carte de partage après publication · Personnes · Profil public (+ demande envoyée) · Messages : discussions, demandes reçues (+ sombre) · Conversation de groupe après le plan · Conversation privée · Publier un Moment · Présence : notification pendant le plan, retour de fin · Mon profil · Mes badges · Mes plans · Mes connexions · Gérer mon plan · Notifications · Recherche · Réglages (+ sombre, Apparence) · Confidentialité et sécurité · Signaler un profil · Aide et sécurité · Aperçu du lien · Page web publique · États : aucun résultat, aucune discussion, erreur réseau, plan complet, plan annulé, localisation refusée.

**Corrections appliquées le 14 décembre :** icônes Phosphor (Fill, Bold, Duotone), carte inclinée, vidéo dans les Moments, « tes potes y vont », bouton Apple, nouveaux réglages de confidentialité.

**À maquetter :** fiche d'un plan dans le nouveau style, lecteur vidéo (pause, son, progression), envoi en cours d'un Moment, versions pliables (mosaïque 3 colonnes), Retrouve tes potes, série sur le profil et sur un plan récurrent, autres écrans en sombre par les composants.

---

# 23. Parcours principaux

- **A. Plan spontané** : Accueil → Disponible maintenant → swipe → Je participe → conversation de groupe → Ça se passe comment ? → Comment c'était ? → Moment.
- **B. Plan programmé** : Explorer (mosaïque ou carte) → fiche → Je participe ou demande → acceptation → rappel → présence.
- **C. Organiser** : Créer → Ton plan → Les détails → carte Partager → Gérer mon plan → badge.
- **D. Personne** : Personnes → profil → Se connecter → acceptation → conversation privée.
- **E. Prolonger** : plan terminé → Moment → participants → connexion.
- **F. Moments** : Explorer → Moments → fiche → prochaine édition.
- **G. Lien** : WhatsApp → page web → app → inscription → retour au plan.

---

# 24. Règles métier visibles dans l'interface

1. Un plan a un organisateur et une capacité ; il est ouvert ou sur approbation, spontané ou programmé.
2. Une participation n'est jamais comptée deux fois ; un plan complet propose la liste d'attente.
3. Les modifications importantes et les annulations sont notifiées ; chacun peut quitter un plan.
4. Connexion et conversation privée exigent le consentement mutuel ; une intention n'est jamais supposée.
5. La carte n'affiche jamais la position de personnes ; la position d'un utilisateur n'est jamais gardée.
6. Le point de rendez-vous précis n'est visible que des participants confirmés.
7. La présence est déclarée par les inscrits, jamais exigée de l'organisateur.
8. Un Moment n'est publié que par un participant à présence confirmée.
9. Les badges se calculent sur des plans réalisés, ne s'achètent pas et peuvent être retirés.
10. « Tes potes y vont » ne montre que des connexions et respecte « Masquer mes participations ».
11. Une recommandation peut toujours dire pourquoi elle est là.

---

# 25. Priorités de conception (MVP)

- **Priorité 1 — Expérience principale** : onboarding (SMS, Google, Apple), profil, Accueil, Explorer (mosaïque, carte, filtres), Disponible maintenant, fiche, création en 2 écrans et partage, participation, présence, page web publique, **mascotte Livi** (onboarding, états vides, chargement).
- **Priorité 2 — Expérience sociale** : Personnes, profils, connexions, messagerie, notifications, Moments (photo et vidéo), badges, tes potes y vont, pourquoi ce plan, suggestions et fêtes de Livi.
- **Priorité 3 — Confiance et gestion** : signalement, blocage, modération, réglages de confidentialité, gestion du plan, Mes plans.
- **Priorité 2 aussi** : Retrouve tes potes (contacts), séries hebdomadaires.
- **Plus tard** : outils avancés pour organisateurs, plans payants (Mobile Money), recherche d'adresses.

---

# 26. Décisions et points à arbitrer

## Décisions validées

- Application sociale de plans et de rencontres réelles, Douala, 18+, iOS et Android à égalité.
- Colorful Lifestyle, interface immersive, barre du bas en verre, icônes Phosphor, thème Système par défaut.
- Explorer : mosaïque à grandes cartes + Moments + carte inclinée ; filtres dans un panneau.
- Disponible maintenant en swipe vertical ; pas de swipe type Tinder, ni pour les plans ni pour les personnes.
- Création en 2 écrans, carte de partage unique.
- Présence déclarée par les inscrits, vérification sur place facultative.
- Moments photo et vidéo (≤ 30 s, 1 à 5 médias), lecteur sur mesure en lecture automatique.
- Badges progressifs avec règles anti-triche.
- Tes potes y vont, pourquoi ce plan ; synchro des contacts dès le MVP.
- Séries hebdomadaires dès le MVP ; mascotte Livi (accueil, suggestions, fêtes) ; motifs géométriques modernes.
- Ton humain, sérieux sur la sécurité ; emojis encadrés ; langage local en touches rares.

## Points à arbitrer

- Coral comme couleur principale définitive ; polices finales ; contrastes du mode sombre.
- Jeu d'emojis embarqué (Twemoji ou Noto).
- Expressions locales à retenir (test auprès d'utilisateurs).
- Noms et seuils définitifs des badges ; délai de publication des Moments.
- Libellés exacts des réglages de visibilité.

---

# 27. Conclusion

L'Accueil donne envie. Explorer permet de trouver. Les Moments donnent envie d'y aller. La fiche aide à décider, et « tes potes y vont » rassure. La participation transforme la découverte en expérience, et les connexions prolongent les rencontres.

**La réussite du produit se mesure à ce qui se passe après que l'utilisateur a fermé l'application.**
