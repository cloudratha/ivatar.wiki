# Usage

Create a Avatar that is packaged in a Response.

```php
$ivatar = App::make('Ivatar');
$ivatar->create([
    'text' => 'Gareth Cozens',
    'size' => 'large',
    'group' => 'author'
]);
return $ivatar->response();
```