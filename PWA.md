# PWA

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