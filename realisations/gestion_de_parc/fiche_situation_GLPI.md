# FICHE DE SITUATION PROFESSIONNELLE — BLOC 1 (ÉPREUVE E5)

## 1. IDENTIFICATION GÉNÉRALE
- **Titre de la réalisation :** Gestion de parc et assistance aux utilisateurs avec GLPI : inventaire automatisé et traitement de tickets
- **Cadre de réalisation :** [ ] Stage 1  [ ] Stage 2  [ ] Atelier de professionnalisation  [X] Projet de cours
- **Période de réalisation :** octobre à novembre 2025 (activités du 8 octobre, 12 novembre et 19 novembre 2025)
- **Modalité :** [X] Individuel  [ ] En équipe
- **Localisation / Organisation cliente :** Lycée Henri Matisse, BTS SIO 1re année. Organisation fictive avec deux sites : Toulouse et Cugnaux

## 2. CONTEXTE ET OBJECTIFS
- **Contexte organisationnel :** L'entreprise fictive de l'exercice est répartie sur deux sites, Toulouse (31100) et Cugnaux (31270). Ses postes viennent de trois fabricants (ASUS, DELL, HP) et sont répartis par services (administratif, commercial, études). Elle a des employés, une manager et un technicien support.
- **Problématique / Besoin exprimé :**
  - Le parc informatique n'était pas recensé. La saisie manuelle prend beaucoup de temps et provoque des erreurs. Elle n'est pas envisageable pour une entreprise de 200 PC.
  - Les licences logicielles n'étaient pas suivies, ce qui fait courir un risque de non-conformité.
  - Les demandes d'assistance n'étaient ni centralisées, ni priorisées, ni tracées.
- **Objectifs fixés :**
  - Structurer le parc dans GLPI : lieux, fabricants, statuts, plan de nommage, systèmes d'exploitation, logiciels et licences
  - Automatiser l'inventaire avec l'agent GLPI et filtrer les informations remontées
  - Gérer les comptes utilisateurs avec des rôles adaptés
  - Traiter des incidents de bout en bout avec des tickets priorisés et suivis

## 3. DÉMARCHE ET ENVIRONNEMENT TECHNIQUE
- **Environnement technologique mobilisé :**
  - *Virtualisation :* Oracle VirtualBox, avec une VM serveur hébergeant GLPI et une redirection de ports (HTTP 127.0.0.1:9980 vers 10.0.2.15:80, SSH 127.0.0.1:9922 vers 10.0.2.15:22)
  - *Logiciels :* GLPI (gestion de parc et helpdesk), GLPI Agent 1.4 (fichier `agent.cfg`, script `agent.bat`)
  - *Poste client :* Windows, invite de commandes (`ipconfig`, `netsh`)
- **Démarche suivie étape par étape :**
  1. **Structuration du parc (activité 1, 8 octobre 2025)**
     - Création des lieux Toulouse et Cugnaux avec leur code postal et leurs coordonnées GPS
     - Création des fabricants (ASUS, DELL, HP) et des statuts (En service, HS, Neuf)
     - Application d'un plan de nommage : `PCF-[service]-[site]-[étage]-[bureau]`, par exemple `PCF-ADM-CGN-E2-B1` ou `PCF-ETU-TLS-E1-B2`
     - Saisie de 6 postes, puis renseignement du système d'exploitation (Windows 10 et Windows 7) avec des actions de masse
     - Recherches multicritères : PC de Cugnaux, PC ASUS, PC DELL du service études
     - Gestion du logiciel Word 16.0 : 5 installations déclarées, puis ajout des licences
  2. **Inventaire automatisé (12 novembre 2025)**
     - Constat : saisir à la main la liste des logiciels d'un seul PC est déjà long et risque de créer des erreurs
     - Installation de GLPI Agent 1.4 et configuration du serveur cible dans `agent.cfg` : `server = http://127.0.0.1:9980/glpi/front/inventory.php`
     - Exécution de l'agent : le poste remonte automatiquement dans GLPI avec 48 logiciels, 1 ordinateur, 1 moniteur et 32 composants (BIOS, processeur Intel Core i7-4790, barrettes mémoire, disques…)
     - Filtrage des options d'import pour ne remonter que les processeurs et la mémoire. Après relance de l'agent, il ne reste que 6 composants.
     - Création d'une règle d'import « bypass notepad » (Logiciel commence par `notepad++` → Ignorer l'import), validée avec le testeur du moteur de règles
  3. **Helpdesk et traitement de tickets (19 novembre 2025)**
     - Création des postes PCT, PCL et PCS (site de Toulouse) et des comptes : Dominique (rôle *Hotline*), Tristan, Lucile et Sylvie (rôle *Self-Service*)
     - Association de chaque poste à son utilisateur
     - **Ticket n°5, « Plus accès à internet » (Lucile) :** urgence très haute, impact moyen, donc priorité **Haute**. Sylvie, la manager, est ajoutée en observatrice. Le technicien demande une capture de `ipconfig`, repère une passerelle mal configurée et donne la commande de correction : `netsh interface ip set address name="Ethernet" gateway=192.168.X.1`. L'utilisatrice confirme, et le ticket passe au statut **Résolu**.
     - **Ticket n°6, « Écran bleu » (Tristan) :** priorité **Moyenne**. Le technicien explique pas à pas comment identifier la carte graphique (Win + X → Gestionnaire de périphériques) et mettre à jour son pilote avec l'outil officiel du fabricant (NVIDIA, AMD ou Intel). L'utilisateur confirme, et le ticket passe au statut **Résolu**.
     - Les tickets sont traités par ordre de priorité, avec le passage au statut « En cours » à chaque prise en charge, puis la consultation de l'historique par la manager.
- **Prise en compte de la cybersécurité :**
  - **Gestion des droits (moindre privilège) :** seul le technicien a le profil Hotline. Les employés et la manager sont en Self-Service et ne peuvent que créer et suivre leurs tickets.
  - **Traçabilité :** chaque action sur un ticket est historisée (11 événements sur un ticket), ce qui permet de savoir qui a fait quoi et quand.
  - **Inventaire logiciel :** savoir exactement quels logiciels et quelles versions sont installés permet de repérer les logiciels non autorisés ou obsolètes, donc vulnérables. Par exemple, l'activité 1 recense encore des postes sous Windows 7, qui n'est plus mis à jour par Microsoft.
  - **Bonnes pratiques transmises à l'utilisateur :** dans le ticket écran bleu, le technicien demande de télécharger le pilote uniquement avec les outils officiels du fabricant, pour éviter les fichiers piégés.
  - **Conformité des licences :** GLPI a fait apparaître 5 installations de Word pour seulement 4 licences, donc une installation non couverte.
- **Gestion des imprévus / Incidents rencontrés :**
  - **Carte des lieux :** l'icône carte affichait un point au milieu de l'océan, dans le golfe de Guinée, parce que les lieux n'avaient pas de coordonnées. J'ai renseigné l'emplacement de Toulouse et de Cugnaux sur la carte, et ensuite les deux sites se sont affichés correctement.
  - **Licences :** l'ajout de licences signalait des valeurs invalides (nombre, date d'expiration dépassée au 01/01/2024). J'ai corrigé la saisie et constaté l'écart entre les 5 installations et les 4 licences.
  - **Communication agent / serveur :** comme GLPI tournait dans une VM, l'agent ne pouvait pas joindre directement l'adresse 10.0.2.15. J'ai utilisé la redirection de ports de VirtualBox (port hôte 9980 vers port 80 de la VM) et indiqué `127.0.0.1:9980` dans `agent.cfg`.

## 4. RÔLE ET CONTRIBUTION PERSONNELLE
- **Responsabilité précise :** J'ai réalisé seul l'ensemble des activités : paramétrage de GLPI, inventaire et simulation du support. Pour le scénario de tickets, j'ai joué tour à tour chaque rôle (employés, manager, technicien) en me connectant avec chaque compte.
- **Actions menées individuellement :**
  - Configuration des lieux, fabricants, statuts et du plan de nommage, puis saisie des postes
  - Installation et configuration de GLPI Agent, réglage des options d'import et création d'une règle d'exclusion
  - Création des comptes utilisateurs avec leurs profils et association des postes
  - Ouverture, priorisation, diagnostic et résolution des tickets, avec la rédaction des réponses d'assistance pour les utilisateurs
  - Rédaction des comptes rendus avec captures d'écran

## 5. LIVRABLES ET PREUVES ASSOCIÉES
- Compte rendu « GLPI Activité 1 » : lieux, fabricants, statuts, plan de nommage, recherches, OS, logiciels et licences
- Compte rendu « GLPI Inventaires » : agent GLPI, extrait de `agent.cfg`, redirection de ports, composants remontés, règle d'import
- Compte rendu « Ticket GLPI » : comptes et profils, tickets 5 et 6 de l'ouverture à la résolution, historique
- Captures d'écran de GLPI : tableau de bord, liste des postes, tickets, testeur de règles
- [À ajouter si possible : un petit schéma « poste hôte ↔ VM GLPI » avec les ports 9980→80 et 9922→22]

## 6. COMPÉTENCES DU BLOC 1 MOBILISÉES
- [X] **B1.1 — Gérer le patrimoine informatique :** recensement du parc (lieux, plan de nommage, OS, composants), inventaire automatisé par agent et suivi des licences.
- [X] **B1.2 — Répondre aux incidents et demandes d'assistance :** prise en charge de deux incidents, priorisation selon l'urgence et l'impact, diagnostic (`ipconfig`, pilote graphique), résolution et clôture.
- [ ] **B1.3 — Développer la présence en ligne :** —
- [ ] **B1.4 — Travailler en mode projet :** —
- [X] **B1.5 — Mettre à disposition des utilisateurs un service informatique :** mise en service du helpdesk GLPI avec des comptes et des profils adaptés (Hotline / Self-Service) et l'association des postes aux utilisateurs.
- [ ] **B1.6 — Organiser son développement professionnel :** —

## 7. BILAN RÉFLEXIF ET AUTO-ÉVALUATION
- **Points forts :**
  - J'ai compris concrètement pourquoi on automatise l'inventaire : la saisie manuelle crée des erreurs qui faussent tout le système.
  - Les tickets ont été priorisés de façon cohérente (perte d'internet avant écran bleu), et les explications données aux utilisateurs sont claires, étape par étape.
  - J'ai su contourner la contrainte réseau de la VM grâce à la redirection de ports.
- **Axes d'amélioration (notamment en sécurité) :**
  - **Chiffrement :** l'agent envoie l'inventaire en HTTP, en clair. En production, il faudrait passer GLPI en HTTPS.
  - **Comptes par défaut :** les comptes `glpi`, `tech`, `normal` et `post-only` sont toujours actifs. Il faut changer leurs mots de passe ou les désactiver, sinon n'importe qui peut se connecter avec les identifiants connus.
  - **Windows 7 :** il faudrait planifier le remplacement de ces postes, qui ne reçoivent plus de correctifs de sécurité.
  - **Licences :** régulariser l'installation de Word non couverte (achat d'une licence ou désinstallation).
  - **Règles d'import :** plutôt qu'ignorer un logiciel, utiliser les règles pour signaler les logiciels interdits.
  - **Déploiement :** automatiser l'installation de l'agent sur tous les postes (par GPO ou par script) au lieu de l'installer à la main.
- **Compétences professionnelles consolidées :**
  - Structurer et maintenir un inventaire de parc fiable (nommage, lieux, statuts, licences)
  - Configurer un agent d'inventaire et comprendre la communication client / serveur (URL, ports, redirection NAT)
  - Appliquer une démarche de support : qualifier, prioriser, diagnostiquer, expliquer, résoudre, tracer
  - Prendre conscience du lien entre gestion de parc et sécurité : droits, traçabilité, logiciels obsolètes, conformité
