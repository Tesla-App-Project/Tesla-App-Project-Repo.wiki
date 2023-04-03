# Le fonctionnement:
***

Les composants html nécessitant des données de la tesla contiennent un argument "data-action".
La valeur de cet argument va dépendre de l'information que l'on veut récupérer ou de l'action que l'on veux déclencher.

Par exemple, si on veut afficher la batterie de la tesla lors d'un clique sur un bouton
Le script js correspondant au fichier php, va lors du chargement de la page placer des écouteurs sur tous les boutons ou les liens comportant un data-action.
Ce qui va permettre lors du clique sur le bouton de lire la valeur de l'attribut "data-action" et de l'envoyer vers le fichier "client-model.js".
Ce fichier contient un dictionnaire faisant le lien entre les valeurs des data-action et les routes à utiliser pour requêter l'API.
Il va donc dans un premier temps récupérer la bonne route.

## Exemple:
***

Ici, dans notre exemple, s'il reçoit la valeur "charge_state" il va trouver la route : "Charge/getChargeStateData".
Et dans un deuxième temps, il va envoyer la route à utiliser au Model : "HttpRequestHandlerModel.php".

Ensuite, il retourne le json reçu au fichier demandeur, ici "index.php" .
Ce fichier va alors récupérer la ou les valeurs dont il a besoin, et ensuite insérer les données au bon endroit et/ou déclencher des actions.

Les fonctions permettant de déclencher les actions sont dans des fichiers nommés "NomdeLaPage_fonctions.js" (ex: pour index.php / index_fonctions.js)

**Ce model de fonctionnement a été pensé pour être générique est fonctionner avec toutes les pages.**


## Equipe

Pseudo github : Slynax -- Prénom nom :  Rémy Louron  
Pseudo github : AlecHggs -- Prénom nom : Alec Higgins  
Pseudo github : Mathis-Lim -- Prénom nom : Mathis Lim  