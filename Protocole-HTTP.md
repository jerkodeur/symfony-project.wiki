# HTTP
Écrire du code Web consiste à interagir avec HTTP. Ainsi, les principes fondamentaux du framework devraient tourner autour de la spécification HTTP.

La spécification HTTP décrit comment un client (un navigateur par exemple) interagit avec un serveur (notre application via un serveur web). Le dialogue entre le client et le serveur est spécifié par des messages, des requêtes et des réponses bien définis : le client envoie une requête au serveur et sur la base de cette requête, le serveur renvoie une réponse.

En PHP, la requête est représentée par des variables globales ($_GET, $_POST, $_FILE, $_COOKIE, $_SESSION…) et la réponse est générée par des fonctions (echo, header, setcookie, …).

La première étape vers un meilleur code est probablement d'utiliser une approche orientée objet ; C'est l'objectif principal du composant Symfony HttpFoundation : remplacer les variables globales et fonctions PHP par défaut par une couche orientée objet.

## Utilisation du composant Symfony HttpFoundation
Le composant Symfony HttpFoundation permet d'écrire un code meilleur et plus testable.  
Il permet également d'écrire du code plus rapidement car de nombreux problèmes quotidiens ont déjà été résolus.  
[Documentation officielle](https://symfony.com/doc/current/components/http_foundation.html) 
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
## Request
Avec la classe Request, vous avez toutes les informations de la requête à portée de main grâce à une API simple et agréable  
[Documentation officielle](https://symfony.com/doc/current/components/http_foundation.html#component-http-foundation-request)  
```php
// the URI being requested (e.g. /about) minus any query parameters
$request->getPathInfo();

// retrieve GET and POST variables respectively
$request->query->get('foo');
$request->request->get('bar', 'default value if bar does not exist');

// retrieve SERVER variables
$request->server->get('HTTP_HOST');

// retrieves an instance of UploadedFile identified by foo
$request->files->get('foo');

// retrieve a COOKIE value
$request->cookies->get('PHPSESSID');

// retrieve an HTTP request header, with normalized, lowercase keys
$request->headers->get('host');
$request->headers->get('content-type');

$request->getMethod();    // GET, POST, PUT, DELETE, HEAD
$request->getLanguages(); // an array of languages the client accepts

// Simulate a request
$request = Request::create('/index.php?name=Fabien');
```


