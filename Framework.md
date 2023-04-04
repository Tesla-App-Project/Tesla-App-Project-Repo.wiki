## 🧑‍💻 Team
- Wassim Mesfioui ([On1zuma](https://github.com/On1zuma))
- Angèle Derrives ([angele-DERRIVES](https://github.com/angele-DERRIVES))
- Florian Grosjean ([Florian70](https://github.com/Florian70))
- Anthony Torre ([ajstorre](https://github.com/ajstorre))


## 🦕 Configuration de l'environnement de développement

### 🦎 Installation de Composer

Dans notre application web Tesla MVC, nous avons commencé par installer Composer. Composer est un outil de gestion des dépendances pour PHP, qui permet de gérer facilement les bibliothèques et les packages utilisés dans notre projet.

L'installation de Composer a été nécessaire car notre application web utilise plusieurs bibliothèques tierces telles que le Env, qui doivent être installées et gérées de manière centralisée. Avec Composer, nous pouvons facilement ajouter ces dépendances à notre projet, les mettre à jour et les gérer de manière cohérente.

Nous avons donc installé Composer en suivant les instructions fournies sur le site officiel de Composer. Une fois installé, nous avons pu utiliser la commande "composer install" pour installer toutes les dépendances nécessaires pour notre projet. Avec Composer, nous avons pu garantir que notre application web Tesla MVC était bien organisée, facilement maintenable et fiable.

### 🦎 Configuration du fichier .env

La configuration du fichier .env est une étape importante dans le développement d'une application web sécurisée. Dans notre application Tesla MVC, nous avons utilisé la bibliothèque PHP Dotenv (vlucas/phpdotenv) pour gérer les variables d'environnement.

Le fichier .env est un fichier de configuration qui contient des variables d'environnement telles que des clés d'API, des noms d'utilisateur et des mots de passe. En utilisant un fichier .env, nous pouvons stocker ces informations sensibles en dehors du code source de notre application web et les rendre accessibles via des variables d'environnement.

La bibliothèque PHP Dotenv simplifie la gestion du fichier .env en fournissant une interface simple pour charger les variables d'environnement dans notre application web. Pour l'utiliser, nous avons ajouté la dépendance "vlucas/phpdotenv" à notre fichier composer.json et exécuté la commande "composer install".

## 🦕 Configuration de la base de données

### 🦎 Configuration des migrations

La configuration des migrations est une étape importante dans le développement d'une application web qui utilise une base de données. Dans notre application Tesla MVC, nous avons utilisé les migrations pour gérer la structure de notre base de données et effectuer des mises à jour en toute sécurité.

Pour configurer les migrations, nous avons utilisé un fichier DbMigration.php situé dans le dossier kernel de notre application web. Ce fichier contient une classe DbMigration qui gère l'application des migrations à la base de données.

Nous avons également ajouté la dépendance "illuminate/database" à notre fichier composer.json pour utiliser l'ORM (Object-Relational Mapping) Eloquent, qui simplifie la gestion de la base de données dans notre application web.

### 🦎 Requêtes dynamiques vers la base de données (CRUD)

Les requêtes dynamiques vers la base de données sont une étape essentielle dans le développement d'une application web. Elles permettent d'effectuer les opérations CRUD (Create, Read, Update, Delete) sur la base de données de manière dynamique, en fonction des données fournies par l'utilisateur.

Dans notre application web Tesla MVC, nous avons utilisé des requêtes dynamiques pour effectuer des opérations CRUD sur notre base de données MySQL. Nous avons utilisé l'extension PHP PDO (PHP Data Objects) pour communiquer avec notre base de données.

## 🦕 Configuration de la sécurité

### 🦎 Mise en place de reCaptcha

La mise en place de reCaptcha est une mesure de sécurité importante pour toute application web. Cela permet de prévenir les bots et les attaques par force brute en vérifiant que l'utilisateur est humain. Dans notre application web Tesla MVC, nous avons intégré le service reCaptcha de Google.

### 🦎 Implémentation de jetons CSRF

L'implémentation de jetons CSRF (Cross-Site Request Forgery) est une mesure de sécurité importante pour toute application web qui permet d'éviter les attaques de type CSRF. Cette attaque consiste à faire exécuter à l'utilisateur une action non désirée sur un site web auquel il est authentifié, en exploitant la confiance qu'a le site dans les requêtes émises par l'utilisateur.

Dans notre application web Tesla MVC, nous avons mis en place la protection CSRF en générant des jetons CSRF à chaque fois qu'un formulaire est généré. Ce jeton est ensuite vérifié à chaque soumission du formulaire pour s'assurer qu'il provient bien du site web et qu'il est valide.

`$token = bin2hex(random_bytes(32));`
`$_SESSION['csrf_token'] = $token;`

### 🦎 Sécurisation des formulaires et validation de l'entrée utilisateur (adresse e-mail et requêtes SQL)

La sécurisation des formulaires est une étape cruciale pour la sécurité de toute application web. Dans notre application web Tesla MVC, nous avons mis en place des mesures de sécurité pour garantir que les données entrées par l'utilisateur sont valides et ne peuvent pas être utilisées pour exploiter des vulnérabilités.

Nous avons commencé par sécuriser les entrées utilisateur, en validant notamment les adresses e-mail et les requêtes SQL. Pour les adresses e-mail, nous avons utilisé une fonction de validation pour garantir que l'adresse entrée est valide et ne contient pas de caractères dangereux. Pour les requêtes SQL, nous avons utilisé des requêtes préparées pour éviter les injections SQL.

Nous avons également mis en place une vérification côté serveur des formulaires, en utilisant notamment des fonctions de validation pour vérifier que les données entrées sont bien du type attendu. Nous avons également ajouté des contrôles de saisie pour garantir que les champs obligatoires sont remplis et que les données entrées respectent certaines règles (par exemple, la longueur minimale ou maximale des chaînes de caractères).

En somme, la sécurisation des formulaires est un processus complexe qui implique de multiples étapes et méthodes de vérification pour garantir la sécurité de notre application web. En mettant en place ces mesures de sécurité, nous avons pu nous assurer que les données entrées par l'utilisateur sont valides et ne peuvent pas être utilisées pour exploiter des vulnérabilités.

## 🦕 Configuration de l'interface utilisateur

### 🦎 Configuration d'URL personnalisées (Htaccess)

La configuration d'URL personnalisées (Htaccess) permet de rediriger toutes les requêtes qui ne correspondent ni à un fichier ni à un répertoire vers le fichier index.php sous le nom d'URL spécifié. Elle repose sur l'utilisation de mod_rewrite, un module du serveur Apache qui permet de modifier dynamiquement les URL. Cette configuration est utile pour rendre les URL de votre application web plus conviviales et plus faciles à comprendre pour les utilisateurs.

### 🦎 Implémentation de messages flash

L'implémentation de messages flash est une fonctionnalité qui permet d'afficher des messages temporaires à l'utilisateur pour lui donner des informations sur le statut d'une action, comme la réussite ou l'échec d'une opération. Cette fonctionnalité est généralement utilisée pour informer l'utilisateur d'une action réussie ou pour afficher une erreur lorsque quelque chose ne fonctionne pas comme prévu. Les messages flash sont généralement stockés en session et sont affichés sur la page suivante.

### 🦎 Gestion de session utilisateur (avec connexion/déconnexion)

L'implémentation de la gestion de session utilisateur permet de garantir l'authentification de l'utilisateur sur le site web, ainsi que sa capacité à interagir avec les fonctionnalités réservées aux membres connectés.

Dans notre projet Tesla MVC, la gestion de session utilisateur a été mise en place pour permettre aux utilisateurs de s'identifier en utilisant leurs identifiants Tesla. Une fois connecté, l'utilisateur peut utiliser les fonctionnalités de l'application qui ne sont accessibles qu'aux membres authentifiés.

Lorsqu'un utilisateur se connecte, un identifiant de session unique est généré et stocké dans un cookie sur le navigateur de l'utilisateur. Ce cookie est utilisé pour identifier l'utilisateur lors des interactions ultérieures avec l'application.

La déconnexion de l'utilisateur est également prise en compte pour assurer la sécurité et la protection des données personnelles des utilisateurs. Lorsqu'un utilisateur se déconnecte, l'identifiant de session est détruit et le cookie correspondant est supprimé du navigateur de l'utilisateur.

## 🦕 Configuration de l'architecture

### 🦎 Mise à jour de l'autoload et de la structure MVC (modification de la convention de nommage des routes)

La mise à jour de l'autoload et de la structure MVC peut être réalisée en utilisant Composer. Tout d'abord, on peut créer un fichier composer.json à la racine du projet avec les dépendances requises, telles que les contrôleurs, les modèles et les vues.

Ensuite, on peut utiliser Composer pour générer l'autoload avec la commande composer dump-autoload, qui créera automatiquement le fichier vendor/autoload.php. Ce fichier permettra à l'application d'utiliser les classes sans nécessiter de chargement manuel.

En ce qui concerne la modification de la convention de nommage des routes, on peut utiliser une bibliothèque comme FastRoute pour gérer les routes de l'application. FastRoute permet de définir des routes en utilisant des schémas d'URL et de les associer à des méthodes de contrôleur spécifiques.

Par exemple, on peut utiliser la convention de nommage NomDuController@nomDeLaMethode pour définir les routes. Ensuite, on peut utiliser FastRoute pour associer chaque URL à une méthode de contrôleur spécifique.

En résumé, la mise à jour de l'autoload et de la structure MVC peut être réalisée en utilisant Composer pour générer l'autoload et en utilisant une bibliothèque comme FastRoute pour gérer les routes de l'application. En modifiant la convention de nommage des routes, on peut rendre le code de l'application plus lisible et plus facile à maintenir.

**README : https://github.com/Tesla-App-Project/Tesla-App-Project-Repo/blob/develop/README.md**

**ISSUES : https://github.com/On1zuma/Tesla_Team_Framework_MVC/issues?q=is%3Aissue+is%3Aclosed**