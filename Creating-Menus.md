Creating a new menu collection is simple. Simply use the `make()` method:

```php
...

Menu::make('example', function($menu) {
    // You may define and add your menu links here

    $menu->add('Link 1', '/link-1');
});

...
```

The above will create a new "example" menu collection, and register a new global view composer by the name of `$menu_example` that you may call within your view files to render your menu.

Some of you may ask where the best place to house the code to create your menu collections. A service provider would be the ideal place, but you may opt to simply create your menus within your routes file as well if you're developing a very small application. Here's a service provider stub to get you started:

```php
<?php
namespace App\Providers;

use Menu;
use Illuminate\Support\ServiceProvider;

class MenuServiceProvider extends ServiceProvider
{
	/**
	 * Bootstrap any menu collections.
	 *
	 * @return void
	 */
	public function boot()
	{
		Menu::make('example', function($menu) {
			$menu->add('Home', '/');
			// 
		});
	}

	/**
	 * Register any application services.
	 *
	 * This service provider is a great spot to register your various container
	 * bindings with the application. As you can see, we are registering our
	 * "Registrar" implementation here. You can add your own bindings too!
	 *
	 * @return void
	 */
	public function register()
	{
		// 
	}

}
```