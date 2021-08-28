## Symfony
### Server
[Documentation officielle](https://symfony.com/doc/current/setup/symfony_server.html)  | 
[Serveur Web intégré de PHP](https://symfony.com/doc/4.2/setup/built_in_web_server.html)  

symfony open:local `Ouvre le navigateur en localhost avec le port 8000`  
symfony server:ca:install `Sécurise le serveur interne de Symfony`  
symfony server:log `Voir les derniers log du serveur`   
symfony server:start --no-tls `Démarrer le serveur de Symfony en mode sécurisé`  
symfony server:start --no-tls -d `Idem mais tourne en arrière plan`  
symfony server:status `Voir l'état du serveur`  
symfony server:stop `Arrête le serveur`

## PHP
[printf](https://www.php.net/manual/fr/function.printf.php)(string $format, mixed ...$values): int `Affiche une chaîne de caractères formatée`  
[sprintf](https://www.php.net/manual/fr/function.sprintf.php)(string $format, mixed ...$values): string `Retourne une chaîne formatée, avec le format format, en utilisant les arguments args.`  
[pathinfo](https://www.php.net/manual/fr/function.pathinfo.php)(string $path, int $flags = PATHINFO_ALL): array|string) `Retourne des informations sur le chemin path, sous forme de chaine ou de tableau associatif`