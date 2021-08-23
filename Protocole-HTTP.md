# HTTP
Écrire du code Web consiste à interagir avec HTTP. Ainsi, les principes fondamentaux du framework devraient tourner autour de la spécification HTTP.

La spécification HTTP décrit comment un client (un navigateur par exemple) interagit avec un serveur (notre application via un serveur web). Le dialogue entre le client et le serveur est spécifié par des messages, des requêtes et des réponses bien définis : le client envoie une requête au serveur et sur la base de cette requête, le serveur renvoie une réponse.

En PHP, la requête est représentée par des variables globales ($_GET, $_POST, $_FILE, $_COOKIE, $_SESSION…) et la réponse est générée par des fonctions (echo, header, setcookie, …).

La première étape vers un meilleur code est probablement d'utiliser une approche orientée objet ; C'est l'objectif principal du composant Symfony HttpFoundation : remplacer les variables globales et fonctions PHP par défaut par une couche orientée objet.

## Utilisation du composant Symfony HttpFoundation
```php
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

// Créer un objet Request basé sur les variables globales PHP actuelles.
$request = Request::createFromGlobals();

// Récupération d'un paramètre présent dans l'url
$name = $request->query->get('name', 'word');  // === $name = $_GET['name'] ?? 'world';

// Création d'une nouvelle réponse HTTP
$response = new Response();

$response->headers->set('Content-type', 'text/html; charset=utf-8'); // === header('Content-type: text/html; charset=utf-8 ');

// On définit le contenu à renvoyer au client
$response->setContent(sprintf('Hello %s', htmlspecialchars($name, ENT_QUOTES, 'UTF-8')));

// La méthode send() renvoie l'objet Response au client (elle génère d'abord les en-têtes HTTP suivis du contenu).
$response->send();
```
