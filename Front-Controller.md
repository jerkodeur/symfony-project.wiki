<a name="top"></a>
Dans le but de mieux organiser nos fichiers et de répéter le moins souvent possible le code, nous allons configurer le fichier `index.php` afin qu'il appelle les pages à afficher sur le navigateur.
C'est ce fichier qui va gérer la page à afficher en fonction du chemin spécifié dans l'Url.
Les pages qu'il va appeler ne vont contenir que du contenu à afficher (ce qui va représenter les vues de notre framework).
>__L'exposition d'un seul script PHP à l'utilisateur final est un modèle de conception appelé «front controller».__

## Table de matières
- [Arborescence de notre framework après refactorisation](#tree)
- [Démarrage le serveur sur le dossier public](#server)
- [index.php](#indexphp)
- [Les vues](#les-vues)


<a name="tree"></a>
## Arborescence de notre framework après refactorisation
- Le fichier index est placé dans un répertoire public par soucis de sécurité.
- Les vues sont placées dans un répertoire dédié (src)
```bash
|___ public/
     |___ index.php
|___ src/
     |___ pages/
           |___ hello.php
           |___ bye.php
           |___ about/
                 |___ about.php
|___vendor/
     |___ autoload.php
```

<a name="server"></a>
## Démarrage le serveur sur le dossier public
```
php -S localhost:8000 -t public
```
[⬆️ Haut de la page](#top)

## index.php
```php
<?php
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

require_once __DIR__ . '/../vendor/autoload.php';

$request = Request::createFromGlobals();
$response = new Response();

// Tableau contenant les différentes vues de notre applications ainsi que leurs localisations dans le dossier src
$map = [
    '/hello' => 'pages/',
    '/bye' => 'pages/',
    '/about' => 'pages/about'
];

// On récupère le chemin appelé dans l'url
$path = $request->getPathInfo();

// On vérifie que le chemin correspond bien à l'une de nos vues
if (in_array($path, array_keys($map))) {
    // Mise en tampon de la page à afficher (Dans le but d'être plus facilement testable)
    ob_start();
    include __DIR__ . '/../src/' . $map[$path] . $path . '.php';
    $response->setContent(ob_get_clean());
} else {
    // Sinon on renvoi une erreur 404
    $response->setStatusCode(404)->setContent('Page not found');
}

// Envoi de la réponse au client
$response->send();
```
[⬆️ Haut de la page](#top)

## Les vues
Dorénavant le contenu de nos vues se concentre sur l'essentiel, à savoir, afficher du contenu !
```php
<?php
$name = $request->query->get('name', 'word');
?>

<h1>Hello <?= htmlspecialchars($name, ENT_QUOTES, 'UTF-8') ?></h1>
```
[⬆️ Haut de la page](#top)