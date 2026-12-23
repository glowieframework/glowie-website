# Maintenance mode

[toc]

### Introduction
When you are updating your application, running migrations or fixing a problem, you may want to block access to it for a while. In **maintenance mode**, all requests receive a `503 Service Unavailable` response, while you can still access the application with a secret bypass key.

### Configuration
The maintenance settings are in the `maintenance` section of the `app/config/Config.php` file, and come from your `.env` file:

```php
'maintenance' => [

    // Enable maintenance mode
    'enabled' => env('APP_MAINTENANCE', false),

    // Maintenance mode bypass key
    'bypass_key' => env('MAINTENANCE_KEY')

],
```

```plaintext
APP_MAINTENANCE=false
MAINTENANCE_KEY="d41d8cd98f00b204e9800998ecf8427e"
```

The bypass key is created when you run `php firefly init` or `php firefly generate-keys`.

> [!WARNING]
> The bypass key is required. If maintenance mode is enabled and `MAINTENANCE_KEY` is empty, an exception is thrown.

### Enabling maintenance mode
Use the `down` command. It sets `APP_MAINTENANCE=true` in your `.env` file and prints the bypass key:

```plaintext
php firefly down
```

You can also set the `APP_MAINTENANCE` variable in your `.env` file manually.

### Disabling maintenance mode
Use the `up` command to put the application back online. It sets `APP_MAINTENANCE=false` in your `.env` file:

```plaintext
php firefly up
```

> [!NOTE]
> The `down` and `up` commands change the `.env` file, so it must be writable. If you use an encrypted environment file, set the `APP_MAINTENANCE` variable and encrypt the file again.

### Bypassing maintenance mode
To access the application while it is in maintenance mode, visit a URL with the bypass key as the path:

```plaintext
https://example.com/d41d8cd98f00b204e9800998ecf8427e
```

Glowie saves the key in a cookie named `glowie_maintenance_key` and redirects you to the home page. While this cookie is in your browser, you can use the application normally. Other visitors still see the maintenance page.

> [!TIP]
> Keep the bypass key secret, and generate a new one with `php firefly generate-keys` if it leaks. Note that this command also changes your `APP_KEY` and `APP_TOKEN`.

### Customizing the maintenance page
In maintenance mode, requests are sent to the `serviceUnavailable()` method of your Error controller, with the `503` status code. Create this method to show your own page:

_app/controllers/Error.php_
```php
public function serviceUnavailable()
{
    return $this->renderView('errors/maintenance');
}
```

If the method does not exist, the default error page is shown. See [Error handling](docs/%%version%%/extra/error-handling) to learn more.

> [!NOTE]
> Firefly commands, the queue and the [Task scheduler](docs/%%version%%/extra/task-scheduling) keep working in maintenance mode. It only blocks web requests.
