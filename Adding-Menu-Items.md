Add menu items through the `add()` method. Below you will find the simplest example:

```php
Menu::make('example', function($menu) {
    $menu->add('Home', '/');
    $menu->add('About', '/about');
    $menu->add('Blog', '/blog');
    $menu->add('Contact Me', '/contact-me');
});
```

Routing
=======
Caffeinated Menus gives you various ways to link to your resources from your menus. Let's go over each method below.

---

URLs
----
This is as easy and basic as it goes. You may simply assign a URL to your menu item by passing the URI as the second parameter when `add`ing your menu item:

```php
...

$menu->add('Blog', 'blog');

...
```

Named Routes
------------
If you make use of the named routes functionality of Laravel, why not do the same for your menu items as well? Simply pass an array referencing the route in the second parameter, like so:

```php
...

$menu->add('Blog', array('route' => 'blog.page'));

...
```

Controller Actions
------------------
You may also link directly to controller actions in a similar manner as named routes:

```php
...

$menu->add('Blog', array('action' => 'BlogController@index'));

...
```

### Named Route and Controller Action Parameters
If you need to pass along additional parameters to either the named routes or controller actions methods, simply utilize an array in place of a string like so:

```php
...

// Named Route
$menu->add('Blog', array('route' => array('blog.page', 'slug' => 'lorem-ipsum-dolor')));

// Controller Action
$menu->add('Blog', array('action' => array('BlogController@index', 'slug' => 'lorem-ipsum-dolor')));

...
```

Sub-Items
=========
Menu items can have as many child items as you need, and it's super simple to do.

```php
Menu::make('example', function($menu) {
    $menu->add('Espresso', '/espresso');
        $menu->espresso->add('Americano', '/espresso/americano');
        $menu->espresso->add('Breve', '/espresso/breve');
        $menu->espresso->add('Cappuccino', '/espresso/cappuccino');
        $menu->espresso->add('Latte', '/espresso/latte');
});
```