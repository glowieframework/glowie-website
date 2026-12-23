# Plugins

[toc]

### Introduction
Plugins are packages that add new features to your Glowie application. A plugin can register routes, Firefly commands, Skeltch directives, publish configuration files and views, and more.

Glowie has some official plugins, like [Reactables](docs/%%version%%/plugins/reactables), [Deploy](docs/%%version%%/plugins/deploy), [Sentry](docs/%%version%%/plugins/sentry) and [Debugger](docs/%%version%%/plugins/debugger). You can also create your own.

### Installing plugins
Plugins are installed with Composer. After installing, add the plugin class to the `plugins` setting of your `app/config/Config.php` file. Plugins that should run only in the development environment (like debugging tools) go in the `dev_plugins` setting instead.

```plaintext
composer require vendor/my-plugin
```

```php
// Application plugins
'plugins' => [
    \Vendor\MyPlugin\MyPlugin::class
],

// Development plugins
'dev_plugins' => [
    \Vendor\DebugTool\DebugTool::class
],
```

Plugins in `dev_plugins` are only loaded when `APP_ENV` is `development`.

> [!NOTE]
> Each plugin has its own installation steps. Always check the plugin documentation.

#### Publishing plugin files
Some plugins have files that must be copied to your application, like configuration files, views or migrations. Publish them with the `publish` command:

```plaintext
php firefly publish
```

Files that already exist in your application are not overwritten. Use the `-force` option to overwrite them:

```plaintext
php firefly publish -force
```

> [!TIP]
> The base project runs `php firefly publish` automatically after `composer install`, `composer update` and `composer dump-autoload`, using the `post-autoload-dump` script of your `composer.json`.

### Creating plugins
A plugin is a class that extends `Glowie\Core\Plugin`, usually distributed as a Composer package. It must have a `register()` method, which is called when the application starts, both in web requests and in Firefly commands.

```php
namespace Vendor\MyPlugin;

use Glowie\Core\Plugin;

class MyPlugin extends Plugin
{
    public function register()
    {
        // Initialize your plugin here
    }
}
```

Plugins are registered after the configuration, languages and routes are loaded, and before the request is handled.

#### Registering routes
Use the [Rails](docs/%%version%%/basic-application-modules/routes) methods to add routes:

```php
use Glowie\Core\Http\Rails;
use Vendor\MyPlugin\Controllers\StatusController;

public function register()
{
    Rails::addRoute('my-plugin/status', StatusController::class, 'index', 'GET', 'my-plugin.status');
}
```

#### Registering commands
Use `Firefly::custom()` to add [Firefly commands](docs/%%version%%/extra/cli). The first argument is a namespace for your commands and the second one is the command class, which must extend `Glowie\Core\CLI\Command`.

```php
use Glowie\Core\CLI\Firefly;
use Vendor\MyPlugin\Commands\ClearLogs;

public function register()
{
    Firefly::custom('my-plugin', ClearLogs::class);
}
```

The command name is the namespace and the class name in kebab-case, separated by a colon:

```plaintext
php firefly my-plugin:clear-logs
```

Custom commands are also listed in the `php firefly help` command.

#### Registering Skeltch directives
Use `Skeltch::directive()` to add custom [Skeltch](docs/%%version%%/extra/skeltch) tags:

```php
use Glowie\Core\View\Skeltch;

public function register()
{
    Skeltch::directive('money\s*\((.+?)\)', '<?php echo number_format($1, 2); ?>');
}
```

#### Default configuration
Use `Config::set()` to set default values for your plugin settings. Remember to keep the values the user already set:

```php
public function register()
{
    if (is_null(config('my_plugin'))) {
        \Config::set('my_plugin', [
            'enabled' => true
        ]);
    }
}
```

### Publishing files
To copy files from your plugin to the application, set the `$files` property. It is an associative array, where the key is the **full path** of a file or folder in your plugin, and the value is the target path, **relative to the `app` folder**.

```php
class MyPlugin extends Plugin
{
    protected $files = [
        __DIR__ . '/../config/MyPlugin.php' => 'config/MyPlugin.php',
        __DIR__ . '/../views' => 'views/my-plugin',
        __DIR__ . '/../migrations' => 'migrations'
    ];

    public function register()
    {
        // ...
    }
}
```

When a folder is used, all its files and subfolders are copied, keeping the same structure. The target folders are created if they do not exist.

These files are copied when the user runs `php firefly publish`. Existing files are only overwritten with the `-force` option.

#### After publishing
If your plugin has an `onPublish()` method, it is called after the files are published. Use it to run extra setup steps:

```php
use Glowie\Core\CLI\Firefly;

public function onPublish()
{
    Firefly::print(Firefly::color('My Plugin files were published!', 'green'));
}
```

### Distributing your plugin
Create a `composer.json` file for your package, requiring `glowieframework/glowie-core` and setting the autoload of your namespace:

```json
{
    "name": "vendor/my-plugin",
    "type": "library",
    "require": {
        "glowieframework/glowie-core": "^1.12"
    },
    "autoload": {
        "psr-4": {
            "Vendor\\MyPlugin\\": "src/"
        }
    }
}
```

Then, publish it on [Packagist](https://packagist.org) so it can be installed with Composer.
