## Table de matières
- [Création des contrôleurs](#controller_create)
- [Optimisations des routes](#optimisations-des-routes)
- [Appel du contrôleur](#call_controller)

##

__Notre framework code en dur la manière dont le « code » spécifique (les modèles) est exécuté. Pour des pages simples comme celles que nous avons créées jusqu'à présent, ce n'est pas un problème, mais si nous souhaitons ajouter plus de logique, nous serions obligé de mettre la logique dans le modèle lui-même, ce qui n'est probablement pas une bonne idée, surtout si nous gardons à l'esprit le principe de la séparation des préoccupations.__

__Séparons le code du modèle de la logique en ajoutant une nouvelle couche : le contrôleur : La mission du contrôleur est de générer une réponse basée sur les informations véhiculées par la requête du client.__


## <a name="controller_create">Création des contrôleurs</a>

Nous allons ajouter un dossier __controller__ à la racine du dossier __src__  
Créons un contrôleur qui va gérer nos deux routes _/hello_ et _/bye_.

`GreetingController`
```php
class GreetingController
{

    public function hello(Request $request): Response
    {
        // Récupération des attributs ajoutés à la requête
        $name = $request->attributes->get('name');
        $route = $request->attributes->get('_route');
        ob_start();

        include __DIR__ . '/../pages/' . $route . '.php';

        return new Response(ob_get_clean());
    }

    public function bye(Request $request): Response
    {
        $route = $request->attributes->get('_route');
        ob_start();

        include __DIR__ . '/../pages/' . $route . '.php';

        return new Response(ob_get_clean());
    }
}

```
[⬆️ Haut de la page](#top)  

## <a name="optimisations-des-routes">Optimisations des routes</a>
Par convention dans symfony, pour chaque route, le contrôleur associé est configuré via l'attribut route __\_controller__ .  
Nous y fournissons la classe et la méthode à appeler et les séparant par un caractère (__@_ ici).  
On peut également y ajouter les paramêtres par défaut.

`routes.php`
```php
$routes->add('hello', new Route('/hello/{name}', [
    'name' => 'world',
    '_controler' => 'App\Controller\GreetingController@hello'
]));
$routes->add('bye', new Route('/bye', [
    '_controler' => 'App\Controller\GreetingController@bye'
]));
$routes->add(
    'about/about',
    new Route('/about', [
        '_controler' => 'App\Controller\PageController@about'
    ])
);
```
[⬆️ Haut de la page](#top)

## <a name="call_controller">Appel du contrôleur</a>
Maintenant que nous avons configuré nos routes et nos contrôleurs, l'on va utiliser un callable afin d'appeler le contrôleur qui a été ajouté aux paramêtres de la route.
```php
$urlMatcher = new UrlMatcher($routes, $context);
try {
    $resultat = $urlMatcher->match($request->getPathInfo());
    $request->attributes->add($resultat);
    
    // Récupération de la classe et de la méthode du contrôleur
    [$className, $methodName] = explode('@', $resultat['_controler']);

    // Utilisation d'un callable pour instancier la classe et envoie de la request en paramêtre.
    $response = call_user_func([new $className, $methodName], $request);
```
[⬆️ Haut de la page](#top)
