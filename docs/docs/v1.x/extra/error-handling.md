# Error handling

[toc]

### Introduction
Glowie handles two kinds of errors:

- **HTTP errors**, like 404 Not Found or 403 Forbidden, which are sent to your `Error` controller so you can show custom pages.
- **Exceptions and PHP errors** in your code, which are logged and displayed in a detailed error page (in development) or a generic 500 page (in production).

### Error reporting settings
Error reporting is configured in the `error_reporting` group of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'error_reporting' => [
    'level' => env('APP_DEBUG', true) ? E_ALL : 0,
    'logging' => true,
    'path' => storage_path('logs'),
    'ignore_deprecations' => true
],
```

When `APP_DEBUG` is `true` in your `.env` file, any uncaught exception shows a detailed page with the error message, the code where it happened, the stack trace and the request data. When it is `false`, a generic **500 Server Error** page is shown instead.

> [!CAUTION]
> Always set `APP_DEBUG=false` in production. The detailed error page exposes your code and data.

PHP warnings and notices are converted to exceptions, so they are never silently ignored. Deprecation warnings are ignored when `ignore_deprecations` is `true`.

### Logging
When `logging` is enabled, every uncaught exception is written to a log file in the `path` folder (`app/storage/logs` by default). One file is created per day, named like `2025-01-31.log`.

To log errors or messages yourself, use the `logger()` helper. It accepts an exception or a string:

```php
try {
    $this->processPayment();
} catch (Throwable $e) {
    logger($e);
    return back()->withError('Payment failed.');
}

logger('Something unexpected happened.');
```

To delete all log files, use:

```plaintext
php firefly clear-logs
```

### HTTP errors
To stop the request with an HTTP error, use the `abort()` helper with the status code. You can also pass a custom message.

```php
abort(404);
abort(403);
abort(503, 'Down for maintenance');
```

`abort()` throws a `Glowie\Core\Exception\HttpException`, which can be thrown from anywhere: controllers, middlewares or models.

Glowie also raises HTTP errors automatically:

| Code | When |
| --- | --- |
| 400 Bad Request | The `validate()` method of a controller or middleware fails. |
| 403 Forbidden | A middleware fails and has no `fail()` method. |
| 404 Not Found | No route matches the request. |
| 405 Method Not Allowed | The route exists, but does not accept the request method. |
| 503 Service Unavailable | The application is under [maintenance mode](docs/%%version%%/extra/maintenance-mode). |

The built-in middlewares also use 401 (`Authenticate`), 419 (`ValidateCsrfToken`) and 429 (`RateLimiter`).

### The Error controller
HTTP errors are sent to the `Glowie\Controllers\Error` controller (`app/controllers/Error.php`), which comes with every Glowie installation. You can also name it `ErrorController`.

It works like any other [controller](docs/%%version%%/basic-application-modules/controllers), with the difference that it is called automatically when an HTTP error happens. The status code is already set in the response when it runs.

Each error calls a method named after the error message, in camelCase:

| Code | Method |
| --- | --- |
| 400 | `badRequest()` |
| 401 | `unauthorized()` |
| 403 | `forbidden()` |
| 404 | `notFound()` |
| 405 | `methodNotAllowed()` |
| 408 | `requestTimeout()` |
| 409 | `conflict()` |
| 419 | `pageExpired()` |
| 422 | `unprocessableEntity()` |
| 429 | `tooManyRequests()` |
| 500 | `internalServerError()` |
| 503 | `serviceUnavailable()` |

If the method does not exist, Glowie shows a default error page with the code and the message. If the request expects JSON, a JSON response is sent instead:

```json
{
    "status": false,
    "error": {
        "code": 404,
        "message": "Not Found"
    }
}
```

_Example_
```php
<?php

namespace Glowie\Controllers;

class Error extends BaseController
{

    public function init()
    {
        if (is_callable([parent::class, 'init'])) parent::init();
    }

    public function notFound()
    {
        if ($this->request->acceptsJson()) {
            return response(['status' => false, 'error' => 'Not found']);
        }

        return layout('default', 'errors/404', [
            'title' => 'Page not found'
        ]);
    }

    public function forbidden()
    {
        return layout('default', 'errors/403', [
            'title' => 'Access denied'
        ]);
    }
}
```

> [!NOTE]
> When you call `abort()` with a custom message, the method name is created from **your message**. For example, `abort(503, 'Down for maintenance')` calls `downForMaintenance()`, and if it does not exist, the default page shows your message. Without a custom message, the default HTTP message is used.

### Translating the default error pages
The default error page reads its messages from your [language files](docs/%%version%%/extra/internationalization), in the `errors` group, using the message in snake_case as the key:

```php
'errors' => [
    'not_found' => 'The page you are looking for does not exist.',
    'forbidden' => 'You do not have permission to access this page.',
    'method_not_allowed' => 'Method not allowed.',
    'service_unavailable' => 'We will be back soon!'
],
```

If a key does not exist, the default English message is shown.

### Exceptions
Glowie throws specific exceptions that you can catch in your code. All of them are in the `Glowie\Core\Exception` namespace:

| Exception | Thrown when |
| --- | --- |
| `HttpException` | An HTTP error is raised (`abort()`). |
| `QueryException` | A database query fails. |
| `DatabaseException` | A database connection fails. |
| `RoutingException` | A route, controller or action is invalid. |
| `FileException` | A file or folder is missing or not writable. |
| `RequestException` | An [HTTP request](docs/%%version%%/extra/http-requests) fails with `throwOnError()`. |
| `QueueException` | A queue operation fails. |
| `ConsoleException` | A Firefly command fails. |
| `PluginException` | A plugin cannot be loaded. |

```php
use Glowie\Core\Exception\QueryException;

try {
    db()->table('users')->insert($data);
} catch (QueryException $e) {
    logger($e);
    echo $e->getQuery();
}
```
