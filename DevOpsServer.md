## Base de données
### Conception
User et Car sont les entités les plus importante dans notre conception. 

L’entité User permet l'inscription pour la création du compte utilisateur. L’ors de cette inscription le token de l'utilisateur est stocké. Elle permet aussi la connexion qui donne l'accès à l'API de l'application et l’affichage des informations du user dans les vues de l’application. 
L’entité Car est liée à l'utilisateur et lui permettent d'indiquer quelle voiture est l'objet de l'appel car les utilisateurs peuvent avoir plusieurs voitures liées à leur compte.

L’entité Charge est prévue pour relever les informations de chaque charge, ce qui permet de fournir des statistiques. Cette fonctionnalité n'a pas encore été implémentée.

L’entité Planification inclut la charge et la climatisation. Elle est conçue pour créer des tâches cron avec un début et fin de la tache en fonction du statut. 

### Migrations
Les fichiers de migration permettent de créer de nouvelles tables dans la base de données mais aussi d'ajouter ou de modifier des colonnes dans des tables existantes, ou encore de supprimer des tables ou des colonnes si nécessaire. L'annulation des migrations est également prévue dans ces fichiers, ce qui signifie que si une migration doit être annulée, cela peut être fait en exécutant simplement le fichier de migration correspondant.
Cela se fait via des fichiers de migration et la commande d'exécution des migrations : "php migrations.php"
### Model
La partie Model consiste à mapper les tables de la base de données en objets, ce qui facilite la manipulation des données dans le code. Pour cela, on utilise les classes Database et DatabaseUser du kernel.
Une modification de DatabaseUser à été faite afin que cela correspond mieux aux besoins de l’application notamment pour la connexion à la base de données.
## Token
En début de projet, nous avons dû réfléchir à la manière la plus sécurisée afin de garder le token. Après discussion avec l’ensemble des équipes, nous avons convenu de crypter le token et de le garder en base.
### Refresh du token
Pour garantir la sécurité de l’application, le token doit être régulièrement renouvelé. Pour cela, on doit faire appel à une méthode de l’API qui permet de revoke le dernier token utilisé et d’en générer un nouveau pour l’utilisateur. Pour l’utiliser il faut entrer le dernier « bearer » token utilisé ainsi qu’un « refresh » token qui est également mis à jour. Nous avons donc réalisé un script qui appelle cette méthode sur tous les utilisateurs. Un cron se charge d’executer ce script toutes les 
## Liaison API
Pour faciliter la liaison à l’API, nous avons réalisé une classe qui surcharge le modèle APIModel. Il s’agit de HttpRequestHandlerModel.
Nous avons également réalisé un contrôleur abstrait, « ControllerAPI » dans lequel on configure une instance de la classe vue précédemment. Ainsi on peut récupérer le token de l’utilisateur en fonction de son id gardé en variable de session.
Enfin, nous avons préparé les différents contrôleurs qui extends la classe « ControllerAPI ». Ces contrôleurs ont été réalisés afin de regrouper les différents appels de l’API selon leur finalité. Par exemple, le controleur « Climate » regroupe tous les appels qui concernent le chauffage et la climatisation.
## Connexion/Inscription
La partie Connexion/Inscription de l'application Tesla comprend les fonctionnalités d'inscription et de connexion pour les utilisateurs. Lorsqu'un utilisateur s'inscrit, les paramètres POST du formulaire sont récupérés. Ensuite, une vérification de la validité de la taille des champs du formulaire. Si des erreurs sont détectées, elles sont gérées et affichées à l'utilisateur.
Lorsqu'un utilisateur essaie de se connecter, le mot de passe qu'il entre est crypté pour des raisons de sécurité. Si des erreurs sont détectées lors de la tentative de connexion, elles sont également gérées et affichées à l’utilisateur.
Si la connexion est une réussite, l’id de l’utilisateur est stocké dans une variable de session de pouvoir utiliser ses données à travers toute l’application
## Planification
On exécute un cron toutes les mints pour vérifier le statut des planifications et si le cron n’existe pas dans la crontabon écrit un avec les bonnes dates de début et de fin de la planification.
Nous souhaitions réaliser une fonctionnalité de planification pour la charge et la climatisation. C'est pour cela que nous avons défini les tables de planification en base. Ainsi, il aurait fallu écrire un objet planification grâce à un formulaire. En même temps, il faut écrire la tâche planifiée côté UNIX et préciser sont identifiant en commentaire afin de pouvoir la reconaitre plus tard. Enfin nous avons réalisé un autre cron qui permet de vérifier constamment en base de donnée si les tâches sont active ou non. Cela nous permet de désactiver les tâches en les commentant si nécessaire
Malheureusement, cette fonctionnalité n’a pas été testée, nous ne l’avons donc pas incluse au projet.

