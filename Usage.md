### Initializing Ivatar
Using the App Container
```php
$ivatar = App::make('Ivatar');
```
Using the Facade
```php
...
use Ivatar;
...
$ivatar = Ivatar::create(['text' => 'Gareth Cozens']);
```
### Creating, Saving, & Fetching

Create the Base Ivatar and save
```php
$ivatar = App::make('Ivatar');
$ivatar->create([
    'text' => 'Gareth Cozens',
    'size' => 'large',
    'group' => 'author'
]);
$ivatar->save();
/* save() returns path array
*  [ 
*     'filename' => '1c585f94f29f9d5f7400bdedcce606ea.jpg', 
*     'path' => /var/www/site/public/ivatar/1c585f94f29f9d5f7400bdedcce606ea.jpg', 
*     'url' => 'http://sitename.com/ivatar/1c585f94f29f9d5f7400bdedcce606ea.jpg'
*  ]
*/
```
The above will output the Ivatar with a MD5 hash of the options.

We can use the fetch method to check if the configuration has been saved before and call the resource instead. If it doesn't exist it will create it and save it for us.
```php
$ivatar = App::make('Ivatar');
$ivatar->fetch([
    'text' => 'Gareth Cozens',
    'size' => 'large',
    'group' => 'author'
]);
// returns path array. 
```
___
### Response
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