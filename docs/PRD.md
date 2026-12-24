# PRD — Livit (nom de travail) · Social Discovery & Real-Life Experiences Platform

**Version :** 0.4 — Draft stratégique (14 décembre 2026)
**Nom :** Livit (retenu ; vérification de marque OAPI avant les stores) · Slogan : « Go out. Live more. »
**Marché initial :** Cameroun · **Ville pilote :** Douala · **Public :** adultes de 18 ans et plus
**Nature :** application sociale communautaire, centrée sur les sorties et les activités
**Plateformes :** iOS et Android à égalité dès le lancement (téléphones pliables inclus) ; web pour les pages publiques des plans

## Ce qui change depuis la v0.3

- Les mises à jour du 6 décembre (ancienne section 15) sont intégrées dans le corps du document.
- **Vidéo courte (≤ 30 s) dans les Moments dès le MVP**, en plus des photos.
- **Présence** : déclarée par les inscrits, vérifiable sur place ; l'organisateur ne fait jamais l'appel.
- **Nouveau module M — Découverte sociale et recommandations** : « tes potes y vont », recommandations par règles, synchro des contacts en v1.1, aucun pistage publicitaire.
- **Carte** : vue inclinée des plans autour de soi ou dans la ville, intégrée au MVP.
- Connexion Apple ajoutée (obligatoire dès qu'une connexion Google est proposée).
- Les rencontres amoureuses sont une intention parmi d'autres, pas le but de l'application.

---

## 1. Vision du produit

Créer une plateforme sociale qui permet aux adultes de découvrir des activités, de rencontrer des personnes, de participer à des expériences collectives et de développer de nouvelles relations dans leur environnement.

La plateforme facilite les interactions humaines dans la vie réelle, en réduisant les difficultés liées à la recherche de partenaires d'activité, à la disponibilité de son entourage et à la découverte de nouvelles personnes.

**Proposition de valeur :** permettre à chacun de trouver quelque chose à faire et quelqu'un avec qui le faire.

**Positionnement :** Social Discovery & Real-Life Experiences Platform. Livit n'est pas une application de rencontre : les activités sont le cœur, les rencontres en sont le prolongement.

### Principes fondamentaux

- Les expériences réelles sont au cœur du produit.
- Les activités (« plans ») sont le premier point d'entrée ; les personnes sont le deuxième espace de découverte.
- Le contenu partagé (Moments) vient toujours d'une expérience réellement vécue.
- Les utilisateurs gardent le contrôle de leurs intentions et de leur visibilité.
- La plateforme accueille les relations amicales, sociales et, pour ceux qui le souhaitent, amoureuses.
- La sécurité, le consentement et la confiance sont fondamentaux : quand des inconnus peuvent se retrouver en vrai, chacun choisit s'il est trouvable.
- La plateforme fonctionne aussi bien pour les activités spontanées que programmées.
- L'ambiance est humaine, chaleureuse et proche des gens : ni corporate, ni professionnelle.
- Ce n'est pas un réseau social classique : pas d'abonnés, pas de course aux likes, pas d'objectif de temps passé dans l'application. On rassemble les gens autour d'un plan, et on les fait sortir.

## 2. Problèmes à résoudre

1. **Trouver des partenaires d'activité** : l'entourage n'est pas toujours disponible.
2. **Rencontrer de nouvelles personnes** : les réseaux sociaux facilitent le numérique, pas toujours le réel.
3. **Visibilité des activités locales** : elles sont dispersées entre WhatsApp, Facebook, Instagram, les établissements et les réseaux personnels.
4. **Organiser des sorties spontanées** : peu de moyens de trouver vite des participants.
5. **Absence d'un espace unifié** : activités, rencontres, groupes et conversations sont répartis sur plusieurs applications.
6. **Organisation chaotique dans les groupes WhatsApp** : suivi des inscrits, places limitées, rappels, « qui vient ? » noyé dans les messages.

## 3. Public cible

**Cible générale :** adultes de 18 ans et plus. Une grande part des jeunes adultes visés utilise un iPhone, les autres des Android de toutes gammes : les deux plateformes sont traitées à égalité.

**Segments (non exclusifs) :**

1. Personnes qui souhaitent élargir leur cercle social.
2. Nouveaux arrivants dans une ville.
3. Amateurs d'activités collectives.
4. Personnes cherchant des partenaires de loisirs.
5. Personnes cherchant de nouvelles amitiés.
6. Personnes ouvertes à une rencontre amoureuse (intention possible, jamais mise en avant).
7. Groupes d'amis souhaitant rencontrer d'autres groupes.
8. Organisateurs d'activités et d'événements (particuliers, clubs, coachs, promoteurs).
9. Établissements proposant des expériences sociales (restaurants, bars, plages, lieux de loisirs).

## 4. Fonctionnalités principales

### Module A — Authentification et identité

- Inscription et connexion par **numéro de téléphone avec code SMS**, **Google** ou **Apple** (la connexion Apple est obligatoire sur iOS dès que Google est proposé). E-mail en option.
- Date de naissance et contrôle de majorité (18 ans minimum, déclaratif au MVP). Seul l'âge est affiché.
- Ville et préférences de localisation.
- Paramètres de confidentialité, de notification et d'apparence (Système par défaut, Clair, Sombre).
- Désactivation et suppression du compte depuis l'application.

### Module B — Profil

Identifiant public, prénom, photos, présentation, ville et quartier (si l'utilisateur l'autorise), centres d'intérêt, activités favorites, disponibilités, intentions (amitié, sorties, sport, nouvelles connaissances, rencontres), badge d'organisateur si obtenu, Moments et historique selon les paramètres de confidentialité.

Réglages de visibilité propres au social : « Mes contacts peuvent me trouver » (v1.1, activé par défaut) et « Masquer mes participations » (désactivé par défaut).

### Module C — Plans (gestion des activités)

- **Création en 2 écrans :**
  1. *Ton plan* : photo, titre, catégorie, un mot facultatif pour donner envie.
  2. *Les détails* : quand (Maintenant, Ce soir, Aujourd'hui, Autre date, avec heure et durée), où (point de rendez-vous posé sur une carte, nom du lieu, quartier), nombre de places, prix (gratuit ou payant, budget indicatif), type d'inscription. « Plus d'options » replie l'âge conseillé et les conditions particulières.
  - Valeurs par défaut : Maintenant, 8 places, gratuit, inscription directe.
- **Publication en arrière-plan**, puis une petite carte flottante « C'est publié ! » avec un seul bouton **Partager** (menu de partage du téléphone, message et lien). Elle se ferme en glissant, en touchant à côté ou seule après quelques secondes. Pas d'écran de confirmation.
- Types : spontané, programmé, récurrent, événementiel.
- Statuts : brouillon, publié, ouvert, complet, en cours, terminé, annulé.
- Tout utilisateur vérifié et majeur peut créer un plan dès l'inscription. Il n'existe pas de statut d'organisateur au départ : il se gagne (Module L).
- Chaque plan a un **lien partageable** qui ouvre une page web publique (aperçu soigné dans WhatsApp, informations essentielles, bouton pour rejoindre dans l'application). Après inscription, la personne arrivée par ce lien retrouve le plan d'origine.
- Chaque plan enregistre son **lieu** (nom, catégorie, point) dans une base de lieux Livit, qui servira plus tard à la recherche d'adresses.
- Gestion par l'organisateur : demandes, participants, liste d'attente, modification, annulation, partage.

### Module D — Découverte des plans

- Accueil : « Disponible maintenant », Près de toi, Ce week-end, De nouvelles têtes.
- Explorer : onglets **Activités** (mosaïque) et **Moments**, bascule **Liste / Carte**.
- **Carte** : vue inclinée des plans autour de soi ou dans toute la ville. Pins sur le point de rendez-vous public, ou sur le quartier pour un plan privé. **Jamais de position de personnes.**
- **Disponible maintenant** : défilement vertical plein écran, un plan à la fois, bouton « Je participe » toujours visible, petit bouton « Pas pour moi » qui sert de signal aux recommandations.
- Recherche par mots-clés (plans, personnes, lieux) ; filtres : catégorie, moment, distance, prix, places disponibles.
- Recommandations et preuve sociale : voir Module M.

### Module E — Participation

- Rejoindre directement ou demander à participer ; accepter ou refuser une demande.
- Quitter un plan, annuler sa participation, liste d'attente (le premier est promu quand une place se libère).
- Accès à la conversation de groupe du plan.
- Notifications et rappels.
- **Confirmation de présence par les inscrits eux-mêmes** (l'organisateur ne fait jamais l'appel) :
  - Pendant le plan : « Ça se passe comment ? » → *Je suis là* / *Pas pu venir*.
  - À la fin : « Comment c'était ? » → *Super* / *Bien* / *Bof*, puis invitation à partager un Moment.
  - Répondre note la personne **présente (présence déclarée)**.
  - Avec son autorisation, une vérification ponctuelle de proximité du point de rendez-vous (par exemple moins de 200 m) la marque **vérifiée sur place**. Seul « oui / non » est enregistré, jamais la position. Refuser la localisation n'empêche pas de déclarer sa présence. Aucune détection en arrière-plan, aucun suivi entre utilisateurs.
  - L'organisateur voit seulement le nombre de présents confirmés.
  - La présence alimente les Moments, les badges et la North Star.

### Module F — Découverte des personnes

- Découvrir et rechercher des profils ; filtrer par ville, intérêts et intentions.
- **Pas de swipe** de type application de rencontre : on consulte un profil et on envoie une demande.
- « Se connecter » envoie la demande en un geste, annulable quelques secondes ; les demandes reçues arrivent dans Messages, onglet Demandes.
- Bloquer un utilisateur, contrôler sa visibilité.
- Suggestions de contacts du téléphone : v1.1 (Module M).

### Module G — Relations

Types : amitié, social et loisirs, professionnel et réseautage, rencontres amoureuses. Les intentions sont déclarées, modifiables et visibles selon les préférences de confidentialité. Une conversation privée ne s'ouvre qu'après acceptation mutuelle de la connexion. Une intention n'est jamais supposée à partir d'un simple intérêt commun.

### Module H — Messagerie

- Conversations privées (entre membres connectés) et de groupe (liées à un plan).
- Onglets Discussions et Demandes.
- En fin de plan, une carte « Comment c'était ? Partage un moment » apparaît dans la conversation de groupe.
- Notifications de messages, blocage et signalement, gestion des membres et historique.

### Module I — Notifications

Demande de participation, acceptation ou refus, invitation, nouveau message, rappel de plan, modification ou annulation, demande de connexion (acceptable directement depuis la notification), connexion acceptée, « Ça se passe comment ? », « Comment c'était ? », badge obtenu, nouveau Moment sur un plan suivi, alertes de sécurité. En v1.1 : « Un de tes contacts vient d'arriver sur Livit ». Chaque notification importante existe aussi dans le centre de notifications de l'application.

### Module J — Confiance et sécurité

- Vérification des comptes (numéro de téléphone au MVP).
- Signalement de profils, de plans, de messages et de Moments ; blocage.
- Modération des contenus, photos et vidéos comprises (signalement et modération a posteriori, contrôle automatique à choisir).
- Suppression des métadonnées de localisation de toutes les photos et vidéos avant publication.
- Gestion des comportements abusifs, prévention des faux plans, procédures d'incident.
- Écran « Aide et sécurité » : conseils avant une première rencontre, signaler, bloquer, contacter d'abord les secours en cas de danger immédiat.

### Module K — Moments

Souvenirs d'expériences réellement vécues, affichés dans Explorer > Moments (feed vertical plein écran), sur la fiche des plans (éditions passées) et sur les profils.

**Règles**

- Seuls les participants à la présence confirmée publient un Moment, rattaché à un plan réalisé, dans les **7 jours** après le plan (à valider).
- Un Moment contient **1 à 5 médias**, photos et **vidéos courtes (30 secondes maximum chacune)** mélangées, plus une courte légende. Visibilité : Public ou Participants.
- Entrées : la carte « Comment c'était ? » de la conversation de groupe (principale), la notification de fin de plan, la fiche du plan terminé. Le parcours tient sur un écran ; la publication se fait en arrière-plan, et l'envoi reprend si le réseau coupe.
- Les vidéos se lancent automatiquement dans le feed, sans le son au départ.
- Bouton « Voir l'activité » ou « Rejoindre la prochaine édition » sur chaque Moment.
- Une seule réaction ; pas de compteur d'abonnés, pas de tri par réactions ; classement par fraîcheur et proximité.
- Les participants et l'organisateur peuvent signaler un Moment. Une personne visible peut demander son retrait.

**Points à définir :** service de modération automatique, durée de conservation, droit à l'image.

### Module L — Badges d'organisateur

Pas de titre d'organisateur au départ : un badge s'obtient en organisant des plans **réellement réalisés**.

| Niveau | Condition indicative (seuils à calibrer) | Effet |
|---|---|---|
| Membre | Inscription | Peut créer des plans |
| Premier plan | 1 plan réalisé | Reconnaissance du premier pas |
| Habitué des plans | 3 plans réalisés | Visibilité accrue sur le profil |
| Organisateur de confiance | 10 plans réalisés, faible taux d'annulation et d'absence, aucun signalement fondé, identité vérifiée, durée minimale d'activité (par exemple 2 mois) | Mise en avant, outils avancés |
| Organisateur partenaire | Attribué par l'équipe (lieux, clubs, professionnels) | Outils pro, plans sponsorisés |

**Règles anti-triche**

- Un plan compte s'il a au moins **2 participants présents distincts de l'organisateur** ; un plan sans aucune confirmation ne compte pas.
- Il compte pour un badge avec au moins **2 présences vérifiées sur place** ou **3 présences déclarées**.
- Les mêmes personnes ne comptent qu'une fois par niveau ; un plafond hebdomadaire limite les plans comptabilisés.
- Un badge ne s'achète jamais, n'est pas transférable, peut être retiré après un signalement fondé, et ne donne aucun passe-droit sur la sécurité.

### Module M — Découverte sociale et recommandations (nouveau)

**Principe :** on ne suggère pas des gens à suivre, on montre **qui tu connais autour d'un plan**.

- **Preuve sociale** : « 2 de tes potes y vont » sur un plan. Elle ne concerne que les **connexions acceptées**, jamais des inconnus, et respecte le réglage « Masquer mes participations ».
- **Recommandations au MVP par règles simples** : proximité, heure, catégorie et intérêts, plans de mes connexions, signaux « Pas pour moi ». Seules les actions faites dans Livit servent ; **aucune donnée d'autres applications, aucun pistage publicitaire**.
- L'utilisateur voit **pourquoi** un plan lui est proposé (« Près de toi », « 2 de tes potes y vont ») et peut **remettre ses préférences à zéro**.
- L'objectif des recommandations est le nombre de **plans réalisés**, jamais le temps passé dans l'application.
- **Invitations par lien** vers un plan : le premier moteur de croissance au lancement.
- **Synchro des contacts (v1.1)** : « Retrouve tes potes sur Livit », facultative, proposée à l'onboarding et dans les réglages, précédée d'une explication claire. Une personne n'apparaît en suggestion que si elle a activé « Mes contacts peuvent me trouver » ; la suggestion montre seulement le prénom et la photo. Le carnet d'adresses n'est jamais stocké en clair : seules des empreintes protégées des numéros sont gardées pour prévenir « X vient d'arriver », et elles sont supprimables à tout moment.
- **Plus tard** : recommandations apprises à partir des habitudes, avec le même objectif (plans réalisés) et la même transparence.

### Module N — Mascotte et séries (nouveau)

**Séries (v1.1)**

- Une série compte des **semaines d'affilée avec au moins un plan réalisé**, jamais des jours d'ouverture de l'application.
- Seules les présences confirmées comptent, avec les mêmes règles anti-triche que les badges.
- **Série de groupe** sur les plans récurrents : « Ça fait 6 samedis que vous jouez au foot ensemble ».
- Un **joker** couvre une semaine ratée ; aucune notification culpabilisante (« Tu vas perdre ta série ! »).
- Les séries récompensent les participants ; elles restent séparées des badges d'organisateur.

**Mascotte : Livi (dès le MVP, elle fait partie de l'identité de l'application)**

- Une étincelle jaune née du point du logo, une étoile corail sur la tête, des pieds en tuiles corail et violette. Livi est une vraie personnalité de l'application.
- **Ce que fait Livi :** accueille les nouveaux ; propose des plans en disant toujours pourquoi (« Hey ! C'est Livi. J'ai trouvé trois plans qui pourraient te plaire ce week-end ! ») ; annonce qu'un pote vient d'arriver (v1.1, avec la synchro des contacts) ; encourage à sortir quand on n'a pas d'idée ; accompagne les animations et les notifications joyeuses (badge, série, plan publié, idées du week-end).
- **Limites :** une suggestion ou un encouragement par semaine au plus, jamais pendant les heures calmes, désactivable dans les réglages de notifications.
- **Ce que Livi ne fait jamais :** les notifications utiles restent neutres (demande acceptée, plan modifié ou annulé, rappel) ; rien côté sécurité (signalement, blocage, aide, vérification d'âge) ; ce n'est pas un chatbot ni un compagnon, on ne discute pas avec Livi ; absent des grands flux (mosaïque, Moments).
- **Voix :** Livi parle à la première personne, seulement dans ses propres messages ; le reste de l'application garde sa voix habituelle. Un emoji au plus par message.
- Animé en Lottie. Le nom est à vérifier avec la marque Livit (un service de santé porte déjà ce nom).

## 5. Parcours prioritaires

**Parcours 1 — Trouver un plan tout de suite :** ouvrir l'application → Disponible maintenant → swiper verticalement → ouvrir la fiche ou « Je participe » → confirmation ou demande → conversation de groupe → « Ça se passe comment ? » → « Comment c'était ? » → partager un Moment.

**Parcours 2 — Organiser un plan :** bouton Créer → *Ton plan* → *Les détails* → publication en arrière-plan → Partager (WhatsApp ou autre) → gérer demandes, participants et liste d'attente → les présences sont déclarées par les inscrits → progression vers un badge.

**Parcours 3 — Trouver une personne :** Personnes → profil → Se connecter (un geste) → acceptation mutuelle → conversation privée → éventuellement un plan ensemble.

**Parcours 4 — Prolonger une rencontre :** participer à un plan → partager un Moment → voir les autres participants → demande de connexion → rejoindre d'autres plans ensemble.

**Parcours 5 — Découvrir par les Moments :** Explorer → Moments → voir une expérience réelle → ouvrir le plan → rejoindre la prochaine édition.

**Parcours 6 — Arriver par un lien partagé :** lien reçu sur WhatsApp → page web du plan → installer ou ouvrir l'application → inscription → retour sur le plan → rejoindre.

**Parcours 7 — Onboarding :** Bienvenue (numéro, Google, Apple ou e-mail, confirmation des 18 ans) → code SMS → profil (photo, prénom, date de naissance, ville) → intérêts et intentions → Accueil. En v1.1 : proposition facultative « Retrouve tes potes ».

## 6. Architecture de navigation

1. **Accueil** — découvrir rapidement.
2. **Explorer** — Activités (mosaïque, carte) et Moments.
3. **Créer** — bouton central, création d'un plan.
4. **Personnes** — découverte des profils.
5. **Messages** — Discussions et Demandes.

Accessibles en secondaire : profil personnel, badges et progression, Mes plans (à venir, organisés, passés), Mes connexions, notifications, recherche, réglages (compte, notifications, confidentialité et sécurité, apparence, langue, aide).

## 7. Règles métier essentielles

### Plans

- Un plan a toujours un organisateur.
- Un plan public respecte les règles de publication.
- Un plan complet n'accepte plus d'inscriptions directes ; il propose la liste d'attente.
- Une demande en attente n'est pas un participant confirmé ; une inscription n'est jamais comptée deux fois.
- L'organisateur peut modifier ou annuler un plan ; les inscrits sont notifiés.
- Les participants peuvent annuler leur présence.
- Un plan est « réalisé » s'il a au moins 2 présents distincts de l'organisateur.
- Les plans passés sont archivés ; leurs Moments restent consultables.

### Moments et badges

- Un Moment n'est publié que par un participant à la présence confirmée.
- Les badges se calculent uniquement sur des plans réalisés, selon les règles anti-triche du Module L.

### Relations

- Une conversation privée exige une connexion acceptée par les deux.
- Les intentions sont visibles selon les préférences de confidentialité.
- Un refus ne déclenche aucune nouvelle sollicitation automatique.
- Chacun peut bloquer et signaler à tout moment ; un membre bloqué ne voit plus et ne contacte plus le bloqueur.
- Les participations d'un membre ne sont visibles que de ses connexions, et jamais s'il a activé « Masquer mes participations ».

### Localisation

- La ville et le quartier s'affichent si l'utilisateur le souhaite ; la position précise d'un utilisateur n'est **jamais** stockée ni rendue publique.
- La carte n'affiche que des plans.
- Les pins correspondent à des points de rendez-vous publics, ou au quartier pour un plan privé.
- Le point de rendez-vous précis n'est communiqué qu'aux participants confirmés.

### Confiance

- Tous les utilisateurs ont au moins 18 ans.
- Les comptes et contenus signalés sont examinés ; un plan à risque peut être suspendu.
- Les comportements frauduleux et le harcèlement entraînent des mesures adaptées.

## 8. Modèle économique

**Phase initiale :** priorité à l'acquisition et à la rétention. Les fonctions sociales essentielles restent gratuites. Aucun modèle n'est encore validé : l'ordre ci-dessous est une hypothèse à tester.

**Sources de revenus envisagées, par priorité**

1. Partenariats et plans sponsorisés avec des établissements (restaurants, bars, plages, lieux de loisirs) : les lieux veulent du monde. Ne nécessite pas de paiement dans l'application.
2. Commissions sur plans payants via Mobile Money (MTN MoMo, Orange Money), quand la densité le permet.
3. Outils avancés et services pour organisateurs réguliers.
4. Abonnement premium individuel : en dernier, la volonté de payer étant limitée au départ.

**Principes**

- Ne pas faire payer les interactions sociales essentielles.
- Ne pas vendre les données personnelles ; pas de pistage publicitaire entre applications.
- Pas de publicité dans les conversations ; contenus sponsorisés clairement identifiés.
- Aucun avantage payant sur les mécanismes de sécurité.

**Validation recommandée :** échanger avec une dizaine de lieux et d'organisateurs de Douala pour mesurer ce qu'ils paieraient pour accueillir plus de monde, avant de construire quoi que ce soit côté paiement.

## 9. Motivation des utilisateurs

L'application n'est pas indispensable en soi : les gens utilisent déjà WhatsApp. Chaque rôle a besoin d'une raison concrète.

| Rôle | Ce qu'il gagne |
|---|---|
| Participant | Ne plus rester seul, découvrir, rencontrer ; voir que ses potes y vont. Il vient s'il y a des plans fiables. |
| Organisateur | Moins de chaos qu'avec WhatsApp (inscrits, places, rappels), portée auprès d'inconnus, reconnaissance (badge, historique, Moments), revenus pour les professionnels. |
| Auteur de Moments | Souvenir, fierté, visibilité auprès du groupe ; pas de course aux likes. |
| Établissement | Fréquentation et nouveaux clients. |

Les leviers de croissance sont le lien partageable de chaque plan (les gens continueront d'inviter par WhatsApp), la preuve sociale entre connexions, puis la synchro des contacts en v1.1.

## 10. Stratégie de lancement

**Phase 0 — Amorçage à Douala :** une seule niche (sport + sorties), deux ou trois quartiers ; 10 à 20 organisateurs réguliers recrutés à la main, avec des outils gratuits ; l'équipe organise elle-même les premiers plans pour que l'application ne soit jamais vide ; observer les comportements réels.

**Phase 1 — Douala :** premiers utilisateurs et communautés d'activité ; élargir progressivement les catégories ; synchro des contacts (v1.1).

**Phase 2 — Yaoundé :** répliquer le modèle, partenariats locaux, version anglaise des textes.

**Phase 3 — Expansion nationale :** autres villes, recherche géographique améliorée, organisateurs partenaires.

**Phase 4 — Expansion internationale :** langues, multi-pays et multi-devises.

## 11. Indicateurs de performance

- **Acquisition :** nouveaux comptes, coût d'acquisition, complétion des profils, arrivées via liens partagés, invitations envoyées et acceptées.
- **Activation :** part des utilisateurs qui rejoignent un premier plan, délai avant la première participation.
- **Engagement :** plans publiés et rejoints, participants par plan, taux de présence effective, Moments publiés par plan réalisé, part des plans avec au moins un Moment.
- **Social :** connexions créées après un plan, plans rejoints avec au moins une connexion présente ; en v1.1, synchros de contacts et correspondances trouvées.
- **Organisateurs :** organisateurs réguliers, progression des badges, délai entre le premier et le troisième plan, taux de réorganisation.
- **Rétention :** actifs hebdomadaires et mensuels, rétention à J7 et J30.
- **Confiance :** taux d'annulation, taux d'absence, signalements par plan, délai de traitement, incidents.

**North Star :** nombre d'expériences sociales réellement réalisées par semaine (plan qui a eu lieu, avec au moins deux participants présents), mesuré par les confirmations de présence, jamais par les seules inscriptions.

## 12. Périmètre

### Inclus dans le MVP

- Authentification (SMS, Google, Apple), profils, intérêts, intentions, réglages (dont apparence).
- Création de plans en 2 écrans, plans spontanés et programmés, lien partageable et page web publique.
- Découverte : Accueil, Explorer en mosaïque, carte inclinée, Disponible maintenant, recherche, filtres.
- Participation, approbation, liste d'attente, confirmation de présence (déclarée et vérifiée).
- Personnes, connexions mutuelles, messagerie privée et de groupe, notifications.
- Moments (photos et vidéos de 30 s maximum).
- Badges d'organisateur (niveaux de base, règles anti-triche).
- Preuve sociale entre connexions, recommandations par règles.
- Signalements, blocages, administration et modération.
- **Mascotte Livi** (identité de l'app) : accueil, suggestions de plans, encouragement à sortir, animations et notifications joyeuses, poses des états vides.

### Prévu en v1.1

- Synchro des contacts et suggestions « Retrouve tes potes ».
- Séries hebdomadaires (voir Module N).

### Hors périmètre initial

- Paiement et réservation (Mobile Money avec les plans payants).
- Compteur d'abonnés, likes publics, classements, fil d'abonnés.
- Pistage publicitaire entre applications.
- Algorithme de recommandation appris, algorithme de compatibilité.
- Recherche d'adresses (le point de rendez-vous est posé sur la carte).
- Abonnement premium, programme de fidélité.
- Streaming en direct, marketplace, IA conversationnelle.
- Expansion multi-pays.

## 13. Conditions de réussite

Le produit doit démontrer que :

1. Les utilisateurs ont envie de découvrir des plans.
2. Ils sont prêts à rejoindre des plans avec des inconnus.
3. Ils organisent eux-mêmes des expériences, et reviennent le faire.
4. Les rencontres produisent des interactions positives.
5. Les utilisateurs reviennent pour recommencer.
6. Une densité locale suffisante peut être maintenue.
7. Les organisateurs trouvent un avantage réel par rapport à WhatsApp.

**Décision produit fondamentale :** la plateforme ne mesure pas son succès au volume de publications, de likes, de messages ou de temps passé, mais à sa capacité à transformer les envies en expériences humaines réelles.

## 14. Points restant à arbitrer

- Domaine et vérification de marque OAPI pour Livit (une app du même nom existe sur l'App Store : prévoir un titre de store avec précision).
- Fournisseur des codes SMS.
- Service de modération automatique des photos et vidéos ; droit à l'image ; durée de conservation des Moments.
- Délai de publication des Moments (7 jours proposé).
- Seuils définitifs des badges et du plafond hebdomadaire.
- Contrôle de la toute première activité d'un nouvel utilisateur.
- Contrôle d'âge renforcé et modalités de vérification des profils.
- Vérification du nom de mascotte « Livi » (homonyme dans la santé).
- Synchro des contacts : v1.1 confirmée, ou MVP s'il reste du temps.
- Premier modèle de revenu à tester avec les lieux partenaires.

**Statut :** Draft stratégique v0.4 — base de travail pour la conception et le développement.
