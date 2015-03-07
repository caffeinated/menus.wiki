Begin by installing the package through Composer. Add `caffeinated/menus` to your composer.json file:

```
"caffeinated/menus": "~1.0@dev"
```

Then run `composer update` to pull the package in.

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
