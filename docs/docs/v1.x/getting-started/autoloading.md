# Autoloading

[toc]

### Introduction
When you have a PHP application with a large number of classes, dependencies and files, it can be very painful to write several `require()` or `include()` calls in order to load all classes upon every request. This practice can lead to errors, besides making your application slower, since every single file would be loaded even if the current request is not using it. That's where autoloaders come in.

An autoloader automatically loads, at runtime, only the files that are being used. It also gives your application predefined paths where to look for files, and a nice way to organize your dependencies.

Glowie uses the [Composer autoloader](https://getcomposer.org/doc/01-basic-usage.md#autoloading) following the [PSR-4 standards](https://www.php-fig.org/psr/psr-4). If you need to set up a custom namespace or file for autoloading, use the `composer.json` file in the root directory.

### Namespace reference
Glowie has several predefined namespaces that are processed by the autoloader. They are, by default, mapped to the following folders:

| Namespace | Folder |
| --- | --- |
| `Glowie\Commands` | `app/commands` |
| `Glowie\Controllers` | `app/controllers` |
| `Glowie\Enums` | `app/enums` |
| `Glowie\Helpers` | `app/views/helpers` |
| `Glowie\Interfaces` | `app/interfaces` |
| `Glowie\Jobs` | `app/jobs` |
| `Glowie\Middlewares` | `app/middlewares` |
| `Glowie\Migrations` | `app/migrations` |
| `Glowie\Models` | `app/models` |
| `Glowie\Services` | `app/services` |
| `Glowie\Traits` | `app/traits` |

The framework core lives in the `Glowie\Core` namespace (the `glowieframework/glowie-core` package).

When autoloading classes, remember that class names and their namespaces must match the exact directory and file names. For example, the class `Glowie\Controllers\Admin\Users` must be in `app/controllers/Admin/Users.php`.

### Global classes and helpers
Some core classes and functions are loaded globally, so you can use them anywhere **without** a `use` statement:

- The `Env`, `Config`, `Babel` and `Util` classes.
- All the [helper functions](docs/%%version%%/extra/helpers), like `config()`, `env()`, `__()`, `request()`, `response()` and `view()`.

### Adding your own namespaces
To autoload a custom folder, add it to the `autoload.psr-4` section of your `composer.json`:

```json
"autoload": {
    "psr-4": {
        "Glowie\\Controllers\\": "app/controllers/",
        "App\\Support\\": "app/support/"
    }
}
```

Then regenerate the autoloader:

```plaintext
composer dump-autoload
```
