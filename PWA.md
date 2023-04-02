## C'est quoi une PWA ?

Une Progressive Web App (PWA) est une application web qui offre une expérience utilisateur similaire à celle d'une application native, mais qui est construite avec des technologies web standard telles que HTML, CSS et JavaScript. Les PWA sont conçues pour être utilisées sur tous les types d'appareils, y compris les ordinateurs de bureau, les smartphones et les tablettes. Les PWA sont caractérisées par leur capacité à fonctionner hors ligne grâce à la mise en cache des ressources, à leur compatibilité avec les navigateurs web modernes, à leur capacité à être installées sur l'écran d'accueil de l'appareil de l'utilisateur, à leur capacité à envoyer des notifications push et à leur engagement envers une expérience utilisateur fluide et rapide.

## Pourquoi faire ?

Il y a plusieurs raisons pour lesquelles vous pourriez vouloir transformer votre site web en une Progressive Web App (PWA) : 
- Expérience utilisateur améliorée : Les PWA offrent une expérience utilisateur similaire à celle des applications natives, avec des temps de chargement plus rapides, une navigation fluide et des fonctionnalités avancées telles que des notifications push, qui peuvent améliorer l'engagement et la rétention des utilisateurs. 
- Accessibilité sur tous les appareils : Les PWA fonctionnent sur tous les types d'appareils, y compris les ordinateurs de bureau, les smartphones et les tablettes, et sont indépendantes de la plate-forme. Cela signifie que vous pouvez toucher un public plus large avec une seule application. 
- Accessibilité hors ligne : Les PWA sont capables de fonctionner hors ligne grâce à la mise en cache des ressources, ce qui signifie que les utilisateurs peuvent accéder à votre application même s'ils ne disposent pas d'une connexion Internet stable. 
- Coût de développement réduit : Les PWA sont plus faciles et moins coûteuses à développer et à maintenir que les applications natives, car elles utilisent des technologies web standard telles que HTML, CSS et JavaScript. 

Les PWA peuvent offrir une expérience utilisateur améliorée, une accessibilité multiplateforme, une accessibilité hors ligne et une réduction des coûts de développement pour notre projet.

## Notre contribution dans le projet 
- **manifest.json** : Décrit les caractéristiques de la PWA
- **script/sw_loader.js** : Enregistre le service worker au chargement de la page. Il vérifie aussi l'accès au réseau.
- **script/notification.js** : Permet l'envoi de notifications après demande d'autorisation.
- **service-worker.js**  : Permet de gérer les requêtes réseau et de mettre en cache les ressources statiques de l'application.

## Le fichier manifest 
**Les caractéristiques de la PWA définit sont les suivants :**
- short_name : définit le nom court affiché sur l'écran d'accueil.
- name : définit le nom de l’application.
- icons : définit les icônes utilisées par l’application, en spécifiant les tailles et les chemins vers les images.
- start_url : définit la page d'accueil de l’application.
- background_color : définit la couleur de fond de l’application.
- display : définit comment l’application doit s'afficher, par exemple en mode plein écran ou en mode fenêtre.
- theme_color : définit la couleur de fond de la barre d'outils de l’application.

## Le fichier service-worker 
**Les étapes du fonctionnement du service worker sont les suivantes**
1.  **Installation du service worker** : Lorsque le service worker est installé pour la première fois, il crée un cache nommé tesla-app et ajoute les fichiers de l'application web en cache, tels que la page d'accueil, les fichiers CSS et JS, les images, etc.
2.  **Activation du service worker** : Lorsque le service worker est activé, il supprime les anciennes versions du cache, sauf du cache tesla-app. Cela garantit que le service worker utilise toujours la dernière version du cache et ne stocke pas d'informations obsolètes.
3. **Interception des requêtes réseau** : Lorsque l'application web envoie une requête réseau, le service worker intercepte la requête en utilisant l'événement *fetch* en vérifiant d'abord s'il existe une réponse en cache. Si elle existe, le service worker renvoie la réponse en cache. Si elle n'existe pas, le service worker renvoie la réponse du serveur et ajoute la réponse en cache pour les prochaines requêtes. Si la requête échoue car il n'y a pas de connexion Internet, le service worker envoie un message aux clients pour informer que l'application est hors ligne.

## Utilisation d'une base de données
Pour gérer les données de notre application, nous utilisons une base de données. La structure des fichiers relatifs à la base de données est la suivante :
- **scripts/database/api.js** : Effectue des requêtes HTTP pour récupérer et envoyer des données à l'API
- **scripts/database/car.js** : Inclut des méthodes pour effectuer des opérations sur les objets voiture
- **scripts/database/db.js** : Gère la connexion à la base de données
- **scripts/database/db\_loader.js** : Charge et initialise la base de données au démarrage de l'application

En effet, dans ce projet particulier, nous avons choisi de tirer parti du cache pour stocker toutes les informations nécessaires directement sur les pages de l'application. Grâce à cette approche, les données sont facilement accessibles même lorsque l'utilisateur est hors ligne, ce qui améliore l'expérience utilisateur et la performance de l'application. Ainsi, l'implémentation d'un système de gestion de base de données n'était pas nécessaire dans ce contexte, bien que nous soyons en mesure de l'intégrer si les besoins le justifient.

## Comment installer la PWA

Pour installer notre Progressive Web App (PWA) sur votre appareil, suivez les étapes ci-dessous. L'installation de la PWA vous permettra de bénéficier d'une expérience utilisateur améliorée et de l'accès aux fonctionnalités avancées telles que les notifications push et l'accès hors ligne. Veuillez noter que l'apparence du popup d'installation peut varier en fonction du navigateur et de la plateforme utilisée.

1. Ouvrez notre application web dans un navigateur compatible avec les PWA (comme Google Chrome, Mozilla Firefox ou Microsoft Edge).
2. Attendez que l'application se charge complètement. Vous devriez voir un popup d'installation apparaître à l'écran, ressemblant à l'image ci-dessous.

![Popup d'installation de la PWA](https://i.imgur.com/2Jua0Je.png)

3. Cliquez sur le bouton "Installer" ou "Ajouter à l'écran d'accueil" (selon le navigateur) dans le popup d'installation. L'application commencera à être installée sur votre appareil.
4. Une fois l'installation terminée, vous verrez une icône de l'application sur l'écran d'accueil de votre appareil.
5. Pour lancer l'application, il vous suffit de cliquer sur son icône. L'application s'ouvrira dans un mode d'affichage dédié, sans les éléments habituels de l'interface du navigateur (barre d'adresse, barre des favoris, etc.), offrant une expérience utilisateur plus immersive.

Maintenant que la PWA est installée sur votre appareil, vous pouvez profiter de ses avantages, tels que les notifications push, l'accès hors ligne et une expérience utilisateur fluide et rapide.