# ⚙️ Authentification

## 📚 Documentation

Tesla API est une interface de programmation applicative (API) qui permet d'interagir avec les véhicules électriques Tesla à distance. Pour commencer à utiliser l'API Tesla, il est recommandé de se rendre sur la page de référence de l'API sur le site officiel de Tesla. Cette page fournit une documentation complète sur les différentes ressources, endpoints, méthodes et paramètres disponibles via l'API.

## 🔑 Token 

Pour pouvoir accéder à l'API, il est nécessaire de disposer d'un token d'authentification, qui est généré lors de la connexion à l'application mobile Tesla. Ce token est un jeton de sécurité qui permet d'authentifier l'utilisateur auprès de l'API et d'accéder aux différentes ressources disponibles. Il est important de protéger ce token et de ne pas le partager avec des tiers non autorisés, car il permet d'accéder aux données personnelles et sensibles de l'utilisateur, ainsi qu'au contrôle à distance de son véhicule Tesla.

# 🏎️ Véhicules

Une fois que l'on dispose du token d'authentification, il est possible d'utiliser l'API pour réaliser différentes opérations sur son véhicule Tesla, comme récupérer l'état de la batterie, l'emplacement du véhicule, ou encore envoyer des commandes pour verrouiller ou déverrouiller les portes, ou démarrer ou arrêter le moteur.

# 👨‍💻 Code

L'une des fonctions importantes pour nous est le `makeApiRequest` : 

```php
    private function makeAPIRequest(string | null $requestIdCar, string $requestUrl, string $requestType, array $requestBody): array {

        $requestIdCar === null ? $urlRequest = "{$this->baseURLDEV}/" : $urlRequest = "{$this->baseURLDEV}/{$requestIdCar}/{$requestUrl}";

        $ch = curl_init();

        // Check if initialization had gone wrong*    
        if ($ch === false) {
            throw new Exception('failed to initialize');
        }

        $wakeUp = $this->postWakeUp('url' . $requestIdCar . '/wake_up');

        if(($wakeUp["response"]["id"] ?? "") != $requestIdCar) {
            throw new Exception("failed to wake up car");
        }

        curl_setopt($ch, CURLOPT_URL, $urlRequest);

        // Bearer token and data type

        $headers = [
            0 => 'Content-Type: application/json; charset=utf-8',
            1 => "Authorization: Bearer {$this->token}",
        ];

        curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
        curl_setopt($ch, CURLOPT_CUSTOMREQUEST, $requestType);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($requestBody));

        try {
            $result = curl_exec($ch);
        } catch (Exception $e) {
            var_dump($e->getCode() . " " . $e->getMessage());
        } finally {
            curl_close($ch);
            if(json_decode($result, true) === null) return [];
            return json_decode($result, true);
        }
    }
```

* `$requestIdCar` : une chaîne de caractères optionnelle qui représente l'identifiant d'une voiture. Si cette valeur est null, la requête sera envoyée à l'URL de base de l'API, sinon elle sera envoyée à l'URL spécifique de la voiture identifiée par cette valeur.
* `$requestUrl` : une chaîne de caractères qui représente l'URL de la requête.
* `$requestType` : une chaîne de caractères qui représente le type de la requête HTTP (par exemple GET, POST, PUT, DELETE, etc.).
* `$requestBody` : un tableau associatif qui représente le corps de la requête (par exemple les paramètres d'une requête POST).
La fonction utilise la bibliothèque cURL pour envoyer une requête HTTP à l'API Tesla. Elle ajoute également un en-tête d'autorisation avec un jeton Bearer, qui est stocké dans la variable $this->token.

La fonction commence par construire l'URL de la requête en fonction de l'identifiant de la voiture. Si $requestIdCar est null, elle utilise l'URL de base de l'API, sinon elle ajoute l'identifiant de la voiture à l'URL de la requête.

Ensuite, la fonction initialise la bibliothèque cURL et ajoute les options de configuration nécessaires à la requête. Elle ajoute également l'en-tête d'autorisation et le corps de la requête JSON.

La fonction essaie ensuite d'exécuter la requête HTTP en appelant curl_exec($ch). Si une exception est levée lors de l'exécution de la requête, la fonction renvoie une chaîne vide. Si la réponse de l'API est nulle, la fonction renvoie également une chaîne vide.

Enfin, la fonction ferme la connexion cURL et renvoie le résultat de la requête sous forme de tableau associatif, après l'avoir converti en JSON.


# 📌 Routes

L'API Tesla permet d'interagir avec les véhicules et les produits Tesla via des requêtes HTTP. Les routes GET/POST de l'API sont les suivantes: 

## 🎯 GET 

### GET Vehicles

Cette route permet de récupérer une liste de tous les véhicules associés à un compte Tesla. Elle renvoie une réponse JSON contenant des informations sur chaque véhicule, telles que son ID, son état de charge et son emplacement.

```php
    public function getVehicleData(): array {
        return $this->makeAPIRequest($this->idCar, "", "GET", array());
    }
```

### GET Products

Cette route permet de récupérer une liste de tous les produits Tesla associés à un compte. Elle renvoie une réponse JSON contenant des informations sur chaque produit, telles que son nom et sa description.

### GET Vehicle Data

Cette route permet de récupérer les données du véhicule spécifié par l'ID dans l'URL. Elle renvoie une réponse JSON contenant des informations sur l'état actuel du véhicule, telles que son niveau de charge, son état de verrouillage et son emplacement.

```php
    public function getAllData(): array {
        return $this->makeAPIRequest($this->idCar, "vehicle_data", "GET", array());
    }
```


## 🥏 POST

### POST Wake Up

Cette route permet de réveiller le véhicule spécifié par l'ID dans l'URL. Cela est nécessaire avant d'envoyer des commandes au véhicule. Elle renvoie une réponse JSON indiquant si le réveil a été réussi ou non.

### POST Door Unlock

Cette route permet de déverrouiller les portes du véhicule spécifié par l'ID dans l'URL. Elle renvoie une réponse JSON indiquant si la commande a été réussie ou non.

```php
    public function postDoorUnlock(): array {
        $result = $this->makeAPIRequest($this->idCar, "command/door_unlock" , "POST", array());
        return array("result" => $result["response"]["result"],"reason" => $result["response"]["reason"]);

    }
```

### POST Window Control

Cette route permet de contrôler les vitres du véhicule spécifié par l'ID dans l'URL. Elle peut être utilisée pour ouvrir ou fermer les vitres du véhicule. Elle renvoie une réponse JSON indiquant si la commande a été réussie ou non.

Il est important de noter que ces routes ne sont qu'un échantillon des fonctionnalités de l'API Tesla. Pour plus d'informations sur les routes disponibles, il est recommandé de consulter la documentation officielle de l'API Tesla.

# 🔒 Sécurité

Nous avons surveillé en temps réel les appels à l'API, pour être prévenus de toute activité suspecte et de vérifier le bon fonctionnement de l'application.
Des tests de sécurité réguliers ont aussi été effectués afin de détecter les vulnérabilités de l'application web, pour cela, nous nous sommes servis d'outils tels qu'OWASP ZAP pour tester l'application.

# 🤝 Teams

La collaboration en équipe est essentielle pour le développement d'un projet. Dans notre cas, nous travaillons avec une équipe de 8 personnes, chacune ayant des compétences différentes mais complémentaires pour le développement de l'API.

Lors de la création de nouvelles fonctionnalités, nous utilisons des méthodes agiles pour une meilleure gestion du projet. Les méthodes agiles permettent une collaboration et une communication continue entre les membres de l'équipe, tout en garantissant une livraison rapide de fonctionnalités utilisables.

Une fois que nous avons terminé le développement d'une nouvelle fonctionnalité, nous poussons notre code dans la branche _develop_ du référentiel Git. Cela nous permet de partager notre travail avec le reste de l'équipe et de s'assurer que notre code est bien intégré et fonctionne correctement avec le reste du projet.

- [Alexandre Arniaud](https://github.com/alexandre-arniaud)
- [Nathan Borel](https://github.com/NotDemin)
- [Manaud Calixte](https://github.com/CalixteManaud)
- [Tania Dias](https://github.com/tania2b)
- [Nolan El Assi](https://github.com/nolan450)
- [Théo Facciotti](https://github.com/Theo-FACCIOTTI)
- [Eliot Zouania](https://github.com/0Zou0)
- [Quentin Meyer](https://github.com/meyerquentin)






