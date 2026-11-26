# FICHE DE SITUATION PROFESSIONNELLE — BLOC 1 (ÉPREUVE E5)

## 1. IDENTIFICATION GÉNÉRALE
- **Titre de la réalisation :** Création d'un site vitrine sécurisé pour la poissonnerie La Vague Bleue
- **Cadre de réalisation :** [X] Stage 1  [ ] Stage 2  [ ] Atelier de professionnalisation  [ ] Projet de cours
- **Période de réalisation :** du 25 mai au 25 juin 2026
- **Modalité :** [X] Individuel  [ ] En équipe
- **Localisation / Organisation cliente :** La Vague Bleue, poissonnerie, 2 rue Jacques Babinet, 31100 Toulouse

## 2. CONTEXTE ET OBJECTIFS
- **Contexte organisationnel :** La Vague Bleue est une poissonnerie familiale créée en 2014 à Toulouse. C'est une petite structure, sans service informatique. Sa présence en ligne se limitait à une page Facebook, un compte TikTok (@lavaguebleue31) et une fiche Google avec des avis clients.
- **Problématique / Besoin exprimé :** Le gérant voulait un site simple et propre qui donne envie aux clients de venir. Le site devait présenter les produits et regrouper les infos pratiques : horaires, adresse, téléphone, plan d'accès et réseaux sociaux.
- **Objectifs fixés :**
  - Créer un site vitrine léger et facile à héberger, sans CMS
  - Présenter les produits (poissons, crustacés, coquillages, commandes spéciales) avec de vraies photos
  - Mettre en avant les réseaux sociaux et les avis clients
  - Permettre aux clients de laisser un commentaire et une note
  - Limiter les risques de sécurité en gardant une architecture simple

## 3. DÉMARCHE ET ENVIRONNEMENT TECHNIQUE
- **Environnement technologique mobilisé :**
  - Langages : HTML5, CSS3 (dont CSS Grid), JavaScript natif, sans framework ni CMS
  - Fichiers du projet : `index.html`, `style.css`, `script.js`
  - Services externes intégrés : Google Fonts (Playfair Display, Inter), Google Maps (iframe), liens Facebook et TikTok
  - Outils : éditeur de code, navigateur web pour les tests
  - Contenus fournis par le client : textes, horaires, photo de la boutique, 15 photos de produits, avis clients
- **Démarche suivie étape par étape :**
  1. **Analyse du besoin (semaine 1) :** échange avec le gérant pour définir les attentes et les sections du site. Choix d'un site statique en HTML/CSS/JS : c'est léger, facile à héberger, et il n'y a ni base de données ni CMS à maintenir.
  2. **Structure et design (semaine 1) :** création des 3 fichiers, structure HTML (nav, sections, footer), barre de navigation avec ancres, palette bleu marine / bleu vif, intégration du contenu réel et de la carte Google Maps.
  3. **Dynamisme (semaine 2) :** ajout du JavaScript : barre de progression, titre en effet machine à écrire, navbar qui change au scroll, lien actif, bulles animées, compteurs, apparition des cartes au scroll, effet 3D au survol, bouton retour en haut, défilement fluide.
  4. **Communication (semaine 3) :** photo de la boutique en fond, bouton Facebook, carte TikTok, section avis Google avec note globale, formulaire de commentaire avec notation par étoiles et validation en JavaScript.
  5. **Galerie produits (semaine 4) :** section « Notre Étalage » en grille CSS de 6 colonnes avec 15 photos, des tags et des descriptions, plus une bannière panoramique avec effet zoom.
  6. **Tests :** vérification de chaque fonctionnalité dans le navigateur au fur et à mesure (affichage, liens, formulaire, animations).
- **Prise en compte de la cybersécurité :**
  - **Site statique, sans CMS ni base de données :** il n'y a pas de WordPress ni de plugins à mettre à jour, et aucune base de données à pirater. La surface d'attaque est donc très réduite.
  - **Avis clients intégrés manuellement :** aucun contenu tapé par un visiteur n'est affiché automatiquement, ce qui évite l'injection de code malveillant (XSS) ou de spam.
  - **Validation du formulaire :** les champs sont nettoyés (`trim()`), et le formulaire refuse les champs vides et l'envoi sans note.
  - **Liens externes maîtrisés :** seules les pages officielles de la poissonnerie (Facebook, TikTok) sont référencées.
- **Gestion des imprévus / Incidents rencontrés :**
  - **Intégration TikTok :** le code d'intégration officiel de TikTok (blockquote + script externe) affichait un écran noir. Après des recherches sur des forums, j'ai remplacé ce script externe par une carte en HTML/CSS qui redirige vers le profil. C'est plus fiable, et ça évite de charger un script tiers sur le site.
  - **Grille de l'étalage :** des cases vides apparaissaient entre les cartes photos. En me documentant sur CSS Grid, j'ai compris que chaque rangée devait faire exactement 6 colonnes. J'ai donc alterné 2 grandes cartes (3 colonnes chacune) et 3 petites (2 colonnes chacune).

## 4. RÔLE ET CONTRIBUTION PERSONNELLE
- **Responsabilité précise :** J'étais seul sur le projet, de l'analyse du besoin jusqu'à la livraison, en lien direct avec le gérant.
- **Actions menées individuellement :**
  - Recueil du besoin auprès du gérant et choix de la solution technique
  - Écriture de tout le code HTML, CSS et JavaScript
  - Intégration et organisation des photos et des contenus fournis par le client
  - Rédaction des descriptions des 15 produits
  - Résolution des problèmes techniques (TikTok, grille CSS)
  - Rédaction d'un rapport de suivi chaque semaine

## 5. LIVRABLES ET PREUVES ASSOCIÉES
- Code source du site (`index.html`, `style.css`, `script.js`) avec des extraits commentés
- 4 rapports de stage hebdomadaires (semaines 1 à 4)
- Captures d'écran : navbar et titre, section réseaux sociaux, avis Google, formulaire à étoiles, bannière et grille « Notre Étalage »
- Extraits de code : effet typewriter, navbar au scroll, barre de progression, notation par étoiles, validation du formulaire, grille CSS
- [À ajouter si possible : l'adresse du site en ligne ou une capture du site final complet]

## 6. COMPÉTENCES DU BLOC 1 MOBILISÉES
- [ ] **B1.1 — Gérer le patrimoine informatique :** —
- [ ] **B1.2 — Répondre aux incidents et demandes d'assistance :** —
- [X] **B1.3 — Développer la présence en ligne :** création du site vitrine, mise en avant de Facebook, TikTok et des avis Google, et formulaire d'avis pour les clients.
- [X] **B1.4 — Travailler en mode projet :** projet découpé en 4 étapes d'une semaine, avec un suivi hebdomadaire écrit et des échanges réguliers avec le client.
- [X] **B1.5 — Mettre à disposition des utilisateurs un service informatique :** site testé fonction par fonction dans le navigateur, puis livré au client pour ses clients.
- [X] **B1.6 — Organiser son développement professionnel :** autoformation sur CSS Grid et sur les problèmes d'intégration TikTok grâce à la documentation et aux forums.

## 7. BILAN RÉFLEXIF ET AUTO-ÉVALUATION
- **Points forts :**
  - J'ai bien cerné le besoin dès le départ grâce à la discussion avec le gérant.
  - Le site est léger, rapide, et n'a besoin ni de base de données ni de CMS, donc il demande peu de maintenance et présente peu de risques.
  - Quand une solution bloquait (TikTok), j'en ai trouvé une autre au lieu de rester bloqué.
  - Le contenu est réel (photos, avis, horaires), ce qui rend le site crédible.
- **Axes d'amélioration (notamment en sécurité) :**
  - **HTTPS :** à la mise en ligne, le site doit être servi en HTTPS avec un certificat SSL (par exemple Let's Encrypt).
  - **RGPD :** le formulaire demande le nom des clients, et Google Maps et Google Fonts transmettent des données à Google. Il faudrait ajouter des mentions légales, une politique de confidentialité et un bandeau cookies, et héberger les polices sur le serveur.
  - **Formulaire :** pour l'instant, la validation se fait seulement côté navigateur et les commentaires ne sont pas enregistrés. Pour l'envoyer vraiment, il faudrait un traitement côté serveur avec une validation et un filtrage des données (protection contre le XSS et les injections) et un anti-spam (captcha).
  - **Sauvegarde :** garder une copie du code, par exemple sur Git/GitHub, pour pouvoir restaurer le site.
  - **Organisation :** prévoir plus tôt l'arrivée des photos, qui sont arrivées en 3 lots pendant la semaine 4.
- **Compétences professionnelles consolidées :**
  - Recueillir le besoin d'un vrai client et le transformer en solution technique
  - Maîtriser HTML, CSS (dont CSS Grid) et JavaScript (événements, DOM, animations, validation de formulaire)
  - Chercher des solutions par soi-même face à un problème technique
  - Prendre conscience des enjeux de sécurité et de RGPD liés à un site web
