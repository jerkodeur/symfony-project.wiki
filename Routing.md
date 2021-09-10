<a name="top"></a>
## Table des matières
- [Gestion des routes avec Symfony](#gestion-des-routes-avec-symfony)
  * [L'url Matcher](#urlmatcher)
- [Refactorisation de notre framework.php](#refacto)
  * [Déplacer les routes vers un nouveau fichier](#deplacer-les-routes-vers-un-nouveau-fichier)
- [Routing et gestion des erreurs](#routing-et-gestion-des-erreurs)
- [Bénéfices](#pros)
## 
__Un aspect très important de tout site Web est la forme de ses URL. Grâce à l'URL map, nous avons découplé l'URL du code qui génère la réponse associée, mais ce n'est pas encore assez flexible. Par exemple, nous pourrions vouloir prendre en charge les chemins dynamiques pour permettre l'intégration de données directement dans l'URL (par exemple /hello/Fabien) au lieu de compter sur une chaîne de requête (par exemple /hello?name=Fabien).__  

Pour prendre en charge cette fonctionnalité, on peut installer le composant Symfony Routing en tant que dépendance:
```php
composer require symfony/routing
```

## Gestion des routes avec Symfony
Au lieu d'un tableau pour le mappage d'URL, le composant `Routing` s'appuie sur une instance `RouteCollection` :
```php
use Symfony\Component\Routing\RouteCollection;

$routes = new RouteCollection();
```
On peut maintenant y ajouter les routes de notre application:
```php
// $routes->add('CheminDeLaRoute', new Route(urlPathInfo), parametreParDefaut)
$routes->add('hello', new Route('/hello/{name}', ['name' => 'world']));
$routes->add('bye', new Route('/bye'));
$routes->add('about/about', new Route('/about'));
```
Chaque entrée de la collection est définie par un nom (hello) et une instance de `route`, qui est définie par un modèle de route (/hello/{name}) et un tableau de valeurs par défaut pour les attributs de route (['name' = 'World ']).
[⬆️ Haut de la page](#top)

<a name="urlmatcher"></a>
### L'url Matcher
Sur la base des informations stockées dans l'instance RouteCollection, une instance UrlMatcher peut correspondre aux chemins d'URL:
```php
use Symfony\Component\Routing\Matcher\UrlMatcher;
use Symfony\Component\Routing\RequestContext;
use Symfony\Component\HttpFoundation\Request;

$request = Request::createFromGlobals();

// Récupération des informations contenues dans la requête HTTP actuelle
context = new RequestContext();
$context->fromRequest($request);

// Vérification si la requête contient une route de l'application
$urlMatcher = new UrlMatcher($routes, $context);

// Renvoi un tableau avec les attributs contenus dans la route
$attributes = $matcher->match($request->getPathInfo());
```
> La méthode match() prend un chemin de requête et renvoie un tableau d'attributs (notez que la route correspondante est automatiquement stockée sous l'attribut spécial _route) :  

```php
$matcher->match('/bye');
/* Result:
[
    '_route' => 'bye',
];
*/

$matcher->match('/hello/Fabien');
/* Result:
[
    'name' => 'Fabien',
    '_route' => 'hello',
];
*/

$matcher->match('/hello');
/* Result:
[
    'name' => 'World',
    '_route' => 'hello',
];
*/
```

> L'URL matcher lève une exception lorsqu'aucune des routes ne correspond :

```php
$matcher->match('/not-found');

// Lève une Symfony\Component\Routing\Exception\ResourceNotFoundException
```
[⬆️ Haut de la page](#top)

<a name="refacto"></a>
## Refactorisation de notre framework.php
Nous pouvons dorénavant nous servir du composent `Routing` pour optimiser le code de notre page d'index
<a name="deplacer-les-routes-vers-un-nouveau-fichier"></a>
### Déplacer les routes vers un nouveau fichier
Dans le but de bien séparer la configuration de notre framework, nous allons déplacer les routes dans un fichier
à la racine du dossier `src/`  

> `routes.php`
```php
use Symfony\Component\Routing\Route;
use Symfony\Component\Routing\RouteCollection;

$routes = new RouteCollection();

$routes->add('hello', new Route('/hello/{name}', ['name' => 'world']));
$routes->add('bye', new Route('/bye'));
$routes->add('about/about', new Route('/about'));

return $routes;
```
## Routing et gestion des erreurs
> `index.php`
```php
$routes = require('../src/routes.php');

$context = new RequestContext();
$context->fromRequest($request);

$urlMatcher = new UrlMatcher($routes, $context);

try {
    // Si une correspondance a été trouvée par l'urlMatcher, on en extrait le contenu
    extract($urlMatcher->match($request->getPathInfo()));

    ob_start();
    include __DIR__ . '/../src/pages/' . $_route . '.php';
    $response = new Response(ob_get_clean());
} catch (ResourceNotFoundException $e) {
    $response = new Response('La page recherchée n\'a pas été trouvée !', 404);
} catch (Exception $e) {
    $response = new Response('Une erreur est survenue au niveau du serveur', 500);
}

$response->send();
```
[⬆️ Haut de la page](#top)

## <a name="pros">Bénéfices</a>
Nous avons maintenant une séparation claire entre la configuration (tout ce qui est spécifique à notre application dans routes.php) et le framework (le code générique qui alimente notre application dans index.php).

Avec moins de 30 lignes de code, nous avons un nouveau framework, plus puissant et plus flexible que le précédent.
[⬆️ Haut de la page](#top)