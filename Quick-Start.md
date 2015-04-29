Getting started is simple. By convention, it's best to create a new MenuServiceProvider to create your menus for your application. Below you will find a basic class to get your started with the basic functionality:

> **Note:** Don't forget to register this new service provider from within your `config/app.php` file.

```php
<?php
namespace App\Providers;

use Menu;
use Illuminate\Support\ServiceProvider;

class MenuServiceProvider extends ServiceProvider
{
    /**
     * Boot the service provider.
     *
     * @return void
     */
    public function boot()
    {
        Menu::make('example', function($menu) {
            $menu->add('Home', '/');
            $menu->add('Blog', 'blog');
            $menu->add('About', 'about');
            $menu->add('Contact', 'contact');
        });
    }

    /**
     * Register the service provider.
     *
     * @return void
     */
    public function register()
    {
        // 
    }
}

```

> **Note:** Simply replace `example` with whatever you wish to call your menu.

Caffeinated Menus will automatically register your menu as a view composer (prepending your defined menu slug with `menu_`) that is accessible from all your views. Rendering your menu is simple from within your blade view files:

```php
{!! $menu_example->asUl() !!}
```

The above will generate the following HTML:

```html
<ul>
    <li><a href="http://yourwebsite.com">Home</a></li>
    <li><a href="http://yourwebsite.com/blog">Blog</a></li>
    <li><a href="http://yourwebsite.com/about">About</a></li>
    <li><a href="http://yourwebsite.com/contact">Contact</a></li>
</ul>
```

That's it as far as basic usage goes! Pretty simple, no? This is only the tip of the iceberg though, so be sure to go through the documentation here to learn about the more advanced uses (like creating your own Twitter Bootstrap menu)!