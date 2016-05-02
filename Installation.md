In the root of your Laravel Project, require the Ivatar package:

```terminal
composer require cloudratha\ivatar
```

Add the Service Provider to your **config/app.php**

```php
'providers' => [
...
Cuzzy\Ivatar\IvatarServiceProvider::class,
],
```

Publish the Ivatar config file

```terminal
php artisan vendor:publish --provider="Cuzzy\Ivatar\IvatarServiceProvider"
```

To use the Facade add the following to **config/app.php**
```php
'aliases' => [
...
    'Ivatar' => Cuzzy\Ivatar\Facades\Ivatar::class,
]
```
