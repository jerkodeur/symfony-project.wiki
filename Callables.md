<a name="top"></a>
__Les callables sont des fonctions de rappel, qui vont contenir du code et que l'on peut appeler si besoin sous forme de variable.
Les objets, fonctions sont nottament des callables.__

[Documentation php.net](https://www.php.net/manual/fr/language.types.callable.php)

## Table des matières
- [En appelant une fonction](#en-appelant-une-fonction)
- [En appelant une fonction anonyme](#en-appelant-une-fonction-anonyme)
- [En appelant une classe](#en-appelant-une-classe)
  * [Appeler une méthode public](#publicMethod)
  * [Appeler une méthode statique](#staticMethod)
## En appelant une fonction
```php
function sayHello(string $prenom)
{
    var_dump("Callable function: Hello $prenom");
};

call_user_func('sayHello', "Jérôme");

// :string 'Callable function: Hello Jérôme' (length=33)
```

## En appelant une fonction anonyme
```php
$sayGoodbye = function (string $prenom) {
    var_dump("Callable anonyme function: Goodbye $prenom");
};

call_user_func($sayGoodbye, "Jérôme");

// :string 'Callable anonyme function: Goodbye Jérôme' (length=43)

```
[⬆️ Haut de la page](#top)

## En appelant une classe
```php
class User
{
    private $_firstname;
    private $_lastname;

    public function __construct(string $lastname, string $firstname)
    {
        $this->_firstname = $firstname;
        $this->_lastname = $lastname;
    }
    public function getFirstName()
    {
        var_dump("Callable public method: Your firstName is $this->_firstname");
    }
    public static function getFullname(string $firstname, string $lastname)
    {
        var_dump("Callable public static function: Your fullName is $firstname $lastname");
    }
}
```

### <a name="publicMethod">Appeler une méthode public</a>
```php
call_user_func([new User("Potié", "Jérôme"), 'getFirstName']);

// :tring 'Callable public method: Your firstName is Jérôme' (length=50)
```

### <a name="staticMethod">Appeler une méthode statique</a>
```php
call_user_func([User::getFullname("Potié", "Jérôme")]); 

// :string 'Callable public static function: Your fullName is Potié Jérôme' (length=65)
```
[⬆️ Haut de la page](#top)
