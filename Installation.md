Begin by installing the package through Composer. The best way to do this is through your terminal via Composer itself:

```
composer require caffeinated/menus
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Service Provider
```
'Caffeinated\Menus\MenusServiceProvider',
```

#### Facade
```
'Menu' => 'Caffeinated\Menus\Facades\Menu',
```

And that's it! With your coffee in reach, start building out some awesome menus!
