## Table des matières
- [Le résolveur de contrôleur](#controllerResolver)
- [Le résolveur d'arguments](#argumentResolver)


Le composant `HttpKernel` possède de nombreuses fonctionnalités intéressantes, mais celles dont nous avons besoin en ce moment sont le résolveur de contrôleur et le résolveur d'arguments. 

__Un résolveur de contrôleur sait comment déterminer le contrôleur à exécuter tandis ce que le résolveur d'arguments détermine les arguments à lui transmettre__
```sh
composer require symfony/http-kernel
```

## <a name="controllerResolver">Le résolveur de contrôleur (controllerResolver)</a>
Tous les résolveurs de contrôleur implémentent l'interface suivante :
```php
namespace Symfony\Component\HttpKernel\Controller;

// ...
interface ControllerResolverInterface
{
    public function getController(Request $request);
}
```

> La méthode `getController()` repose sur la même convention que celle que nous avons définie précédemment : l'attribut de requête `_controller` doit contenir le contrôleur associé à la Requête. Outre les méthodes de rappels PHP intégrés, `getController()` prend également en charge les chaînes composées d'un nom de classe suivi de deux points et d'un nom de méthode en tant que rappel valide, comme «__class::method__». 

Nous allons donc changer les valeurs attribuées à nos paramêtres pour que le `controllerResolver` puisse déterminer le controleur à appeler:

> `routes.php`  

```php
$routes->add('hello', new Route('/hello/{name}', [
    'name' => 'world',
    '_controller' => 'App\Controller\GreetingController::hello'
]));
$routes->add('bye', new Route('/bye', [
    '_controller' => 'App\Controller\GreetingController::bye'
]));
$routes->add(
    'about/about',
    new Route('/about', [
        '_controller' => 'App\Controller\PageController::about'
    ])
);
```
Pour faire fonctionner ce code, modifions le code du framework pour utiliser le `controllerResolver` de `HttpKernel` :
> `index.php`
```php
use Symfony\Component\HttpKernel\Controller\ControllerResolver;

// Avant
// [$className, $methodName] = explode('@', $resultat['_controler']);
// $response = call_user_func([new $className, $methodName], $request);
    
//Après
$controllerResolver = new ControllerResolver();
$controller = $controllerResolver->getController($request);
    
$response = call_user_func($controller, $request);
```
Comme on peut le voir, le `controllerResolver` a été capable de retouver par lui-même la valeur du paramêtre `_controller`, d'instancier le bon contrôlleur et d'appeler la bonne méthôde.  

[⬆️ Haut de la page](#top)  

## <a name="argumentResolver">Le résolveur d'arguments (argumentResolver)</a>
Voyons maintenant comment les arguments du contrôleur sont devinés. `GetArguments()` introspecte la signature du contrôleur pour déterminer les arguments à lui transmettre en utilisant la réflexion PHP native. Cette méthode est définie dans l'interface suivante :
```php
namespace Symfony\Component\HttpKernel\Controller;

// ...
interface ArgumentResolverInterface
{
    public function getArguments(Request $request, $controller);
}
```
> L'`argumentResolver` va donc vérifier les paramêtres de la méthode appelée et va être capable de fournir à la méthode les paramêtres requis s'il sont présents dans les paramêtres de la requête. Sinon, il se charge de renvoyer une exception.

Modifions notre code pour prendre en compte l'`argumentResolver`:
```php
use Symfony\Component\HttpKernel\Controller\ArgumentResolver;

$argumentResolver = new ArgumentResolver();

$controller = $controllerResolver->getController($request);
$arguments = $argumentResolver->getArguments($request, $controller);

// On fournit le callable (le contrôleur) et un tableau d'arguments(dont notre request)
$response = call_user_func_array($controller, $arguments);
```

Maintenant dans notre méthode de contrôleur, nous pouvons directement mettre le _$name_ en paramêtre pour la route _hello_, et même la route récupérée par l'urlMatcher; l'`argumentResolver` va extraire par lui-même les paramêtres grâce au tableau d'arguments fourni. Nous n'avons alors plus besoin de la request dans notre méthode.
```php
public function hello(string $name, string $_route): Response
    {
        // $name = $request->attributes->get('name');
        // $route = $request->attributes->get('_route');
        
        ob_start();

        include __DIR__ . '/../pages/' . $_route . '.php';

        return new Response(ob_get_clean());
    }
```
[⬆️ Haut de la page](#top)  