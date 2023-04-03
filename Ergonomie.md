![image](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)  ![image](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![image](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![image](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)

# 🧠・Principe de l'ergonomie

L'ergonomie d'un site web est l'étude de la conception et de l'organisation de l'interface utilisateur dans le but de rendre le site facile à utiliser, efficace et agréable pour l'utilisateur. Cela implique de prendre en compte des facteurs tels que : 
- La disposition des éléments sur la page
- L'utilisation de couleurs et de polices appropriées 
- L'adaptabilité de la conception à différents appareils et écrans
- La réactivité du site
- L'accessibilité pour les personnes ayant des limitations physiques ou cognitives

# 🔎・Interface

L'interface a été repensée pour garantir un aspect responsif sur Ordinateur, Tablette et Mobile le plus simple et facile d'utilisation possible. Ainsi peu importe l'endroit où nous sommes, nous pouvons piloter la voiture facilement et rapidement. 

La page d'accueil se compose donc des éléments essentiels liés à la voiture ainsi qu'une barre de navigation pour accéder aux différents sous-menus et paramétrages de la voiture. 

Les éléments présents reprennent donc en majeure partie ceux existant sur l'application Tesla. Pour la développement de ce frontend, nous avons donc travaillé en mobile first pour garantir un visuel responsif sur Mobile. 

Des animations et autres touches personnelles ont été ajouté pour rendre l'expérience utilisateur plus enrichissante et agréable sur l'application.

## Sémantique HTML

L'utilisation de la bonne sémantique HTML est un aspect important de l'ergonomie d'un site web. La sémantique HTML consiste à utiliser des balises HTML de manière appropriée pour marquer le contenu d'une page web, de manière à ce qu'il soit clair pour les utilisateurs et pour les moteurs de recherche.

C'est donc dans cette idée que nous avons mis un point d'honneur sur l'utilisation correcte de nos balises. Nous avons fait également en sorte d'avoir le moins possible de balise telle que `<div>` ou `<span>` qui n'apporte pas de réel intérêt sur la sémantique et rende la lecture plus complexe pour les lecteurs de page Web. 

En d'autres termes c'est donc privilégier : 
- Les balises HTML5 pour le placement du contenu (`<header>`, `<footer>`, `<nav>`, `<aside>`, `<section>`, `<article>`)
- La bonne utilisation des balises de titre _(une balise `<h1>` par page, etc.)_

Cette bonne utilisation de la sémantique va donc permettre une meilleure adaptabilité et accessibilité ainsi qu'un meilleur rendu des lecteurs de page Web. 

## Contraste et survol

Nous avons ajouté divers effets dits de "hover" pour l'ensemble de nos boutons ou menus. Ces ajouts permettent ainsi de renforcer la lecture et l'expérience utilisateur. Ainsi, lorsqu'un utilisateur survole un élément tel qu'un bouton ou un lien, un changement de couleur, de forme ou de taille peut aider à attirer l'attention et à clarifier la fonction de l'élément.

Cependant, nous sommes restés dans des choses sobres et non extravagantes qui risquent à l'inverse de créer un trouble de lecture et d'expérience utilisateur sur notre application.

De plus, nous avons également prêté attention à garder un certain degré de contraste sur les textes et éléments de l'application. Là encore, les couleurs contrastées facilitent la lecture et aident les utilisateurs à distinguer les différents éléments de la page.

# 🔧・Architecture global des pages

```mermaid
graph LR
A[Home Page] --> B[Control] --> Z((Simone))
A --> C[Fan] --> Z((Simone))
A --> D[Planning] --> X[Charge Plan] --- Z((Simone))
A --> E[Position] --> Y(GPS) --- Z((Simone))
A --> F[Stats] --- Z((Simone))
```

Nous avons donc ici, plusieurs pages implémentée. 
Depuis la "Home Page" nous pouvons accéder à l'ensemble des autres pages et modules de contrôle de la voiture. 

Du côté, de la page "Position" celle-ci va récupérer les données de la voiture, Simone, pour ensuite communiquer avec les données GPS et affiché la position de celle-ci sur un plan type Google Maps avec les détails de la rue, code postal.. 

Pour la page "Planning", nous pourrons créer une prévision de charge et choisir quand débloquer le rechargement de la voiture.

# 👥・Equipe
- Taliesin AUBERT : [Github](https://github.com/taliesin-Aubert)
- Manon CAYETANO : [Github](https://github.com/manoncayetano)
- Antony DECROIX : [Github](https://github.com/Quezaquo)
- Matteo MOULINEAU : [Github](https://github.com/Gandja1908)
- Lucas REY : [Github](https://github.com/Rukaasa)