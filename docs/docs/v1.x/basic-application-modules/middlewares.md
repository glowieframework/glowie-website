# Middlewares

[toc]

### Introduction
A middleware protects routes and filters the incoming requests of your application. Before the controller action is called, the middleware runs some checks to ensure the request is allowed, and then tells the Glowie router whether it should continue or not.

_Example:_ Authentication. You have an admin page that only logged users can access. A middleware can check if the user is logged in before entering these restricted areas. If they are not, the user is sent to the login page.

Basically, a middleware is an "extra layer" between the route and the controller.

### Built-in middlewares
A new Glowie project already comes with the following middlewares in `app/middlewares`:

| Middleware | Description |
| --- | --- |
| `Authenticate` | Checks if the user is logged in with [session authentication](docs/%%version%%/extra/authentication). Returns a **401 Unauthorized** error otherwise. |
| `AuthenticateApi` | Checks if the request has a valid [JWT token](docs/%%version%%/extra/authentication#api-authentication), from the `Authorization: Bearer` header or a `token` parameter. |
| `RateLimiter` | Limits each IP address to 30 requests per minute, using the [cache](docs/%%version%%/extra/cache). Returns a **429 Too Many Requests** error otherwise. |
| `ValidateCsrfToken` | Validates the [CSRF token](docs/%%version%%/forms-and-data/csrf-protection) of the request. Returns a **419 Page Expired** error otherwise. |

They are regular application files, so you can change them as you need. When the request expects JSON, they return a JSON error instead of an error page.

### Creating a middleware
A middleware is a PHP class in the `Glowie\Middlewares` namespace, stored in the `app/middlewares` folder.

From [Firefly](docs/%%version%%/extra/cli) CLI you can use the following command to create a new middleware:

```plaintext
php firefly create-middleware --name=CheckAge
```

The middleware file must have the **exact same name** as the middleware class.

This is the default snippet for a middleware file:

```php
<?php

namespace Glowie\Middlewares;

use Glowie\Core\Http\Middleware;

class CheckAge extends Middleware
{

    public function init()
    {
        //
    }

    public function handle()
    {
        // Create something awesome
    }

    public function success()
    {
        //
    }

    public function fail()
    {
        //
    }
}
```

Only the `handle()` method is required. The other methods are optional and can be removed.

### Assigning middlewares to routes
There are several ways to protect a route with a middleware in your [routes](docs/%%version%%/basic-application-modules/routes) file:

```php
use Glowie\Controllers\Admin;
use Glowie\Middlewares\Authenticate;
use Glowie\Middlewares\RateLimiter;

// Using a protected route
Rails::addProtectedRoute('admin', Authenticate::class, Admin::class, 'index');

// Using the fluent "middleware" method
Rails::addRoute('admin/users', Admin::class, 'users')->middleware(Authenticate::class);

// Protecting a group of routes
Rails::protected(Authenticate::class, function () {
    Rails::addRoute('admin/settings', Admin::class, 'settings');
    Rails::addRoute('admin/reports', Admin::class, 'reports');
});
```

In `Rails::addProtectedRoute()`, if no middleware is given, `Glowie\Middlewares\Authenticate` is used.

**Multiple middlewares**
To assign multiple middlewares to a route, pass an array of classnames. They run in the same order as in the array, and the execution stops at the first one that fails.

```php
Rails::addProtectedRoute('admin', [RateLimiter::class, Authenticate::class], Admin::class, 'index');
```

**Global middlewares**
To run a middleware on every route of your application, use `Rails::setGlobalMiddleware()`. Global middlewares run before the route middlewares.

```php
Rails::setGlobalMiddleware(RateLimiter::class);
```

**Aliases**
You can register short names for your middlewares, and even pass an argument to them. See [Aliases](docs/%%version%%/basic-application-modules/routes#aliases).

```php
Rails::alias('auth', Authenticate::class);
Rails::addRoute('admin', Admin::class, 'index')->middleware('auth:admin');
```

### Middleware handler
Every middleware class **must have** a public `handle()` method. This is where the middleware checks run when the protected route is called.

This method must return `true` or `false`, telling the router whether it should continue or not.

_Example_
```php
<?php

namespace Glowie\Middlewares;

use Glowie\Core\Http\Middleware;

class CheckApiKey extends Middleware
{

    public function handle()
    {
        // Continues to the controller if the "X-Api-Key" header is valid
        return $this->request->getHeader('X-Api-Key') === config('services.api_key');
    }
}
```

Like controller actions, `init()`, `handle()`, `success()` and `fail()` receive the [Request](docs/%%version%%/basic-application-modules/request) as the first argument, followed by the route parameters.

```php
public function handle(Request $request, $id)
{
    return Posts::make()->find($id)->user_id === auth()->getUserId();
}
```

### Middleware initializer
If the middleware has a public `init()` method, it is called right before `handle()`. Use it to prepare anything the middleware needs.

### Middleware success
If `handle()` returns `true`, the request is sent to the next middleware or to the controller. If you want to run something before that, create an optional public `success()` method.

_Example_
```php
public function success()
{
    $this->session->set('last_access', now());
}
```

### Middleware fail
If `handle()` returns `false`, the execution stops and a **403 Forbidden** error is sent to your [Error controller](docs/%%version%%/extra/error-handling).

To change this behavior, create a public `fail()` method. It replaces the default 403 error, so you decide what happens: redirect the user, return a JSON response or throw another error.

_Example_
```php
public function fail()
{
    // Returns a JSON error for API requests
    if ($this->request->acceptsJson()) {
        return response(['status' => false, 'error' => 'Unauthorized'], Response::HTTP_UNAUTHORIZED);
    }

    // Redirects other requests to the login page
    return to_route('login');
}
```

You can also stop the request with any error code using `abort()`:

```php
public function fail()
{
    abort(401);
}
```

### Ignoring URIs
When a middleware is applied to many routes (like a global middleware), you may want to skip it for some URIs. Set the `$ignore` property with an array of URI patterns. Use `*` as a wildcard.

```php
class ValidateCsrfToken extends Middleware
{

    protected $ignore = [
        'webhooks/*',
        'api/payments/callback'
    ];

    // ...
}
```

### Middleware properties
Inside a middleware, the following properties are available:

| Property | Description |
| --- | --- |
| `$this->request` | The current [Request](docs/%%version%%/basic-application-modules/request) instance. |
| `$this->response` | The current [Response](docs/%%version%%/basic-application-modules/response) instance. |
| `$this->controller` | The controller instance that will handle the request. |
| `$this->get` | An [Element](docs/%%version%%/forms-and-data/element) with the GET parameters. |
| `$this->post` | An Element with the POST parameters. |
| `$this->params` | An Element with the route parameters. |
| `$this->session` | The [Session](docs/%%version%%/forms-and-data/session) instance. |
| `$this->route` | The name of the current route. |
| `$this->alias` | The argument of the alias, if any. |

Middlewares also have a `validate()` method that works like the one in [controllers](docs/%%version%%/basic-application-modules/controllers#validating-requests): it throws a **400 Bad Request** error if the request data is invalid.

### Request lifecycle
For a protected route, the order of execution is:

1. The controller is created.
2. For each middleware (global middlewares first): `init()`, then `handle()`, then `success()` or `fail()`.
3. The controller `init()` method.
4. The controller action.
