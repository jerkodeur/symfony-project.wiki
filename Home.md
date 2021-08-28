# Page d'accueil
### Bienvenue sur la page d'accueil de symfony-project

Le but de ce projet est de recréer la partie contrôleur du framework Symfony grâce au tutoriel présent sur le site officiel.
Ceci dans le but de mieux comprendre comment fonctionne un Framework, et de découvrir ce qui se trouve derrière le capot, ce qui permettra ensuite de mieux apprehender et maîtriser Symfony.

[Tutoriel de Symfony (page officielle)](https://symfony.com/doc/current/create_framework/index.html)  
[Voir la documentation du projet](https://github.com/jerkodeur/symfony-project/wiki)

### Pourquoi créer son propre framework ?
- Pour en savoir plus sur l'architecture de bas niveau des frameworks Web modernes en général et sur les composants internes du framework Symfony full-stack en particulier
- Pour créer un cadre adapté à des besoins très spécifiques
- Expérimenter la création d'un framework pour le fun
- Refactoriser une application ancienne/existante qui nécessite une bonne dose de bonnes pratiques de développement Web récentes;

### Fonctionnalités
- Initialisation du fichier de configuration _composer.json_ | [Voir la documentation](https://getcomposer.org/doc/03-cli.md#init)  
- Réalisation de tests unitaires avec phpunit
- [Utilisation de http-foundation pour gérer les requêtes plus facilement](https://github.com/jerkodeur/symfony-project/wiki/Protocole-HTTP#utilisation-du-composant-symfony-httpfoundation)
- [Mise en place du design pattern 'front controller'](https://github.com/jerkodeur/symfony-project/wiki/Front-Controller)

### Sécurité
- Protéger les données des attaques XSS grâce à htmlspecialchars.

### Bundles
- __PHPUnit__ -  `composer require phpunit/phpunit --dev` - Réaliser des tests
- __http-foundation__ -  `composer require symfony/http-foundation` - Remplace les variables globales et fonctions PHP par défaut par une couche orientée objet
