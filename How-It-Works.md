### Initials
When initializing the Ivatar by passing the "text" parameter through either the create, serve, or fetch methods. It will process the string and separate into either 1 or two characters (depending on initials config parameter).

```php
// (Config) "initials" => 2
"Gareth Cozens" // GC
"Gareth Robert Cozens" // GR
"Gareth" // GA
```

### Generating
When an avatar is generated it looks to see if a size has been defined. If it cannot find a matching size group, it will use the default. Next it identifies the group. It will randomly choose a color from the matching group. If no group is set, or if it cannot match it will use the default.

Both the size and group parameters can use dot notation to identify nested groups.

```php
'groups' => [
    'company' => [
        'google' => '#0266C8', '#F90101', '#F2B50F', '#00933B'
        'yahoo' => '136,0,137', '183,104,162', '156,37,66'
    ],
    'guests' => '#EAEAEA'
],
'sizes' => [
    'dashboard' => [
        'main' => 150,
        'sidebar' => 100
    ],
],
```
So with the following in mind the below can generate:
```php
$ivatar->create([
    "group" => "company.google",
    "size" => "dashboard.main", 
    "text" => "Gareth Cozens"
]);
// Group - #F90101 
// Size - 150
```
### Image Overlays
To overlay an image define the path to the image in the config. Set the method to "image".
Make sure that the image is at minimum the same resolution as your largest set size, to preserve image quality.
When the image is overlayed it will resample to the same height as the Ivatar and center it's position. Transparency will be preserved, so the background color can persist. The default font color will be used with this method.

### Fetching
When an Ivatar is saved, the filename is exported as a MD5 hash of the options. When fetching the Ivatar with the same options it will first look to see if the file exists. If it does it will encode that file instead of generating a new one.