## Configuration de l'environnement de développement:

- Installation de Composer

Dans notre application web Tesla MVC, nous avons commencé par installer Composer. Composer est un outil de gestion des dépendances pour PHP, qui permet de gérer facilement les bibliothèques et les packages utilisés dans notre projet.

L'installation de Composer a été nécessaire car notre application web utilise plusieurs bibliothèques tierces telles que le Env, qui doivent être installées et gérées de manière centralisée. Avec Composer, nous pouvons facilement ajouter ces dépendances à notre projet, les mettre à jour et les gérer de manière cohérente.

Nous avons donc installé Composer en suivant les instructions fournies sur le site officiel de Composer. Une fois installé, nous avons pu utiliser la commande "composer install" pour installer toutes les dépendances nécessaires pour notre projet. Avec Composer, nous avons pu garantir que notre application web Tesla MVC était bien organisée, facilement maintenable et fiable.

- Configuration du fichier .env

La configuration du fichier .env est une étape importante dans le développement d'une application web sécurisée. Dans notre application Tesla MVC, nous avons utilisé la bibliothèque PHP Dotenv (vlucas/phpdotenv) pour gérer les variables d'environnement.

Le fichier .env est un fichier de configuration qui contient des variables d'environnement telles que des clés d'API, des noms d'utilisateur et des mots de passe. En utilisant un fichier .env, nous pouvons stocker ces informations sensibles en dehors du code source de notre application web et les rendre accessibles via des variables d'environnement.

La bibliothèque PHP Dotenv simplifie la gestion du fichier .env en fournissant une interface simple pour charger les variables d'environnement dans notre application web. Pour l'utiliser, nous avons ajouté la dépendance "vlucas/phpdotenv" à notre fichier composer.json et exécuté la commande "composer install".

## Configuration de la base de données

- Configuration des migrations
- Requêtes dynamiques vers la base de données (CRUD)

## Configuration de la sécurité :

- Mise en place de reCaptcha
- Implémentation de jetons CSRF
- Sécurisation des formulaires et validation de l'entrée utilisateur (adresse e-mail et requêtes SQL)

## Configuration de l'interface utilisateur :

- Configuration d'URL personnalisées (Htaccess)
- Implémentation de messages flash
- Gestion de session utilisateur (avec connexion/déconnexion)

## Configuration des erreurs :

- Redirection de l'erreur 404... / page d'erreur personnalisée

## Configuration de l'architecture :

- Mise à jour de l'autoload et de la structure MVC (modification de la convention de nommage des routes)