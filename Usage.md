# Usage

Create a Avatar that is packaged in a Response.

```php
$ivatar = App::make('Ivatar');
return $ivatar->serve([
    'text' => 'Gareth Cozens',
    'size' => 'large',
    'group' => 'author'
]);
```
Alternatively
```php
return $ivatar->create(['text' => 'Gareth Cozens'])->response();
```

### Formatted
Return Base64 String
```php
$ivatar->create(['text' => 'Gareth Cozens'])->format( 'base64' );
```
Return img tag
```php
$ivatar->create(['text' => 'Gareth Cozens'])->format( 'tag' );
```
Return img tag with full border-radius (inline-style)
```php
$ivatar->create(['text' => 'Gareth Cozens'])->format( 'tag', 'circle' );
```
Return img tag with rounded corners (inline-style)
```php
$ivatar->create(['text' => 'Gareth Cozens'])->format( 'tag', 'rounded' );
```