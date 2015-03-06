Chances are you will be prepending a font icon before your menu item titles frequently. With that in mind, Caffeinated Menus provides the means to easily do this to save you from having to type out long messy HTML for every icon you need.

At the moment, Caffeinated Menus supports both Font Awesome (default) and Glyphicon.

```php
...

// FontAwesome
$menu->add('Users', 'admin/users')
    ->icon('users');

// Glyphicon
$menu->add('Users', 'admin/users')
    ->icon('users', 'glyphicon');

...
```