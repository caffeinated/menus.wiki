Basic Usage
-----------
Caffeinated Menus comes with similar sortBy functionality that Laravel Collections provides; it will also take into consideration any meta data you've defined on your menu items.

```php
Menu::make('example', function($menu) {
    $menu->add('Blog', 'blog')->data('order', 3);
    $menu->add('Contact', 'contact')->data('order', 4);
    $menu->add('About', 'about')->data('order', 2);
    $menu->add('Home', '/')->data('order', 1);
})->sortBy('order');
```

The above example will sort your menu items by the `order` meta data in ascending order. You may pass a second parameter to the `sortBy` method to specify the ordering:

```php
Menu::make('example', function($menu) {
    ...
})->sortBy('order', 'desc');
```

Sort By Closure
---------------
Finally, you may also optionally specify a closure if you need to run a beefier sorting algorithm against your menu items:

```php
Menu::make('example', function($menu) {
    ...
})->sortBy(function($items) {
    // Your code here
});
```