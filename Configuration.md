## Config

### Driver (default: gd)
Supports: "gd", "imagick".

Determine which image library to use for rendering.

### Initials (default: 2)
Supports: 1, 2.

Determine how many characters to show in the avatar.

### Font (default: OpenSans Bold)
Supports: TTF Fonts.

Set the path to the **TTF** font relative to the root directory.

### Method (default: standard)
Supports: "standard", "opposite", "darken", "lighten", "image".

Set which render style to use for the avatars.
- Standard : Uses the default font color
- Opposite : Uses the color inverse of the background.
- Darken : Uses a darker tone of the background.
- Lighten : Uses a lighter tone of the background.
- Image : Uses the defined image as the background with the default font color

### Image (default: none)
Supports: "JPG", "PNG", "GIF".

Set the path to the overlayed image relative to the root directory. Only used if the method is set to "image".

### Export (default: ivatar)
Set the public path where avatars will be saved.

### Defaults
Set the defaults to be used when identifiers are not set or cannot be matched.
- Size : The default size in px
- Group : The Background Color
- Font : The Font Color

### Prop (default: 30)
Supports: 0 - 100.

Set the proportion of the height of the text relative to the image size.

### Opacity (default: 0)
Supports: 0 - 100.

Set the opacity of the font.

### Sizes
Supports: Nested Arrays

Define custom size groups.
```php
'sizes' => [
    'dashboard' => [
        'main' => 150,
        'sidebar' => 100
    ],
    'comments' => 50
],
```

### Groups
Supports: Nested Arrays

Define custom color groups.
```php
'groups' => [
    'company' => [
        'google' => '#0266C8', '#F90101', '#F2B50F', '#00933B'
        'yahoo' => '136,0,137', '183,104,162', '156,37,66'
    ],
    'guests' => '#EAEAEA'
],
```

### Offset
Set the x & y offset percentage for the text placement.