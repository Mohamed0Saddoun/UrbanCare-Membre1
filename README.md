🏙️ UrbanCare — Module Authentification & Gestion de Profil (Membre 1)

UrbanCare est une plateforme web collaborative permettant aux citoyens de signaler des incidents urbains (voirie, éclairage, propreté, etc.), de les localiser sur une carte interactive et de suivre leur résolution par les agents et administrateurs municipaux.
Ce dépôt présente l'architecture globale du projet ainsi que la contribution détaillée du Membre 1, responsable du module d'Authentification et de Gestion des Comptes Utilisateurs.

👨‍💻 Contribution : Membre 1 (membre1_auth)

Le module membres/membre1_auth/ gère l'ensemble du cycle de vie des sessions utilisateurs et la sécurisation des accès à la plateforme :
• Inscription (register.php) : Création de nouveaux comptes citoyens avec validation des champs et hachage sécurisé des mots de passe.
• Connexion (login.php) : Vérification des identifiants, initialisation des variables de session ($_SESSION) et redirection dynamique selon le rôle de l'utilisateur (citoyen, agent, admin).
• Gestion du Profil (profile.php & update_profile.php) : Consultation et mise à jour des informations personnelles et du mot de passe de l'utilisateur connecté.
• Déconnexion (logout.php) : Destruction propre de la session active et redirection vers la page d'accueil ou de connexion.

📂 Structure des Fichiers (Module Membre 1)

UrbanCare/
├── membres/
│   └── membre1_auth/
│       ├── backend/
│       │   ├── login.php           # Traitement de l'authentification
│       │   ├── register.php        # Traitement de l'inscription
│       │   ├── update_profile.php  # Mise à jour des données du profil
│       │   └── logout.php          # Fermeture de la session
│       └── frontend/
│           ├── login.php           # Formulaire de connexion
│           ├── register.php        # Formulaire d'inscription
│           ├── profile.php         # Interface de gestion du profil
│           └── style.css           # Styles spécifiques au module Auth
-----------
├── shared/
│   ├── config/
│   │   └── database.php            # Connexion PDO à la base de données
│   └── includes/
│       ├── header.php              # Barre de navigation dynamique selon la session
│       ├── footer.php              # Pied de page commun
│       └── functions.php           # Fonctions utilitaires et contrôle d'accès
└── database/
    └── urbancare.sql               # Schéma SQL et données initiales


