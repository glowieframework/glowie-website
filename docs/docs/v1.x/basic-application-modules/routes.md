# Routes

[toc]

### Introduction
A route defines how your application handles a URL typed by the user and which code runs for it.

All your application routes are defined in `app/config/Routes.php` and handled by the `Glowie\Core\Http\Rails` class.

```php
<?php

use Glowie\Core\Http\Rails;
use Glowie\Controllers\Main;

Rails::addRoute('/', Main::class, 'index');
```

### Creating routes
You can create a new route using the `Rails::addRoute()` method. The URI (what the user types in the URL, relative to the application folder) is the first parameter, and the remaining parameters are:

**controller**
The full classname of the controller this route will call. You can use `ControllerName::class` to get it properly (see examples below). If no controller is given, `Glowie\Controllers\Main` is used.

**action**
The controller action (method) this route will call. If no action is given, a **camelCase** version of the route URI is used.

**methods**
The HTTP methods this route accepts. Can be a single method or an array of methods (`get`, `post`, `put`, `patch`, `delete`, `head` or `options`). If the route is requested with another method, a **405 Method Not Allowed** error is returned. If no method is given, all methods are accepted.

**name**
The name used to reference this route in your application. If no name is given, a slug of the route URI is used (`blog/new` becomes `blog-new`).

_Example_
```php
use Glowie\Controllers\Main;
use Glowie\Controllers\Blog;

// myapp.com
Rails::addRoute('/', Main::class, 'index', [], 'home');

// myapp.com/blog
Rails::addRoute('blog', Blog::class, 'index');

// myapp.com/blog/new (only POST or PUT methods)
Rails::addRoute('blog/new', Blog::class, 'store', ['post', 'put'], 'blog-store');
```

> [!NOTE]
> If the controller or the action does not exist, Glowie throws an error when the route is requested.

> [!IMPORTANT]
> Routes are matched from first to last, so the first matching route wins. Route URIs and names are case-sensitive, so `blog` and `Blog` are different routes. Route names must be unique.

### Fluent route settings
Instead of passing all the parameters, you can chain methods after creating a route. They modify the last added route.

```php
Rails::addRoute('blog/new', Blog::class, 'store')
    ->methods(['post', 'put'])
    ->name('blog-store')
    ->middleware(ValidateCsrfToken::class);
```

| Method | Description |
| --- | --- |
| `name($name)` | Sets the route name. |
| `methods($methods)` | Sets the accepted HTTP methods. |
| `middleware($middleware)` | Adds one or more middlewares to the route. |
| `setDomain($domain)` | Restricts the route to a domain. |
| `setGroup($group)` | Sets the route group name. |

### Route parameters
If your route needs a dynamic parameter in a friendly URL (like an ID, name or slug), use `:parameter_name` in the URI. The route accepts **any value** (except slashes) in this segment.

_Example_
```php
use Glowie\Controllers\Blog;
use Glowie\Controllers\Products;

// myapp.com/blog/(post id)
Rails::addRoute('blog/:id', Blog::class, 'show');

// myapp.com/products/(category name)/(product id)
Rails::addRoute('products/:category/:id', Products::class, 'show');
```

In the controller or middleware, get the parameters using `$this->params`:

```php
$category = $this->params->category;
$id = $this->params->id;
```

Route parameters are also passed to the action as arguments, right after the request:

```php
public function show(Request $request, $category, $id)
{
    // ...
}
```

### Optional route parameters
Glowie does not support optional route parameters natively. To get the same result, create one route for each case, ordering them from the **most specific** to the less specific one. Remember to give each route a different name.

_Example_
```php
use Glowie\Controllers\Search;

// All parameters were filled
Rails::addRoute('search/:query/:page', Search::class, 'search', [], 'search-page');

// Only "query" was filled
Rails::addRoute('search/:query', Search::class, 'search', [], 'search-query');

// No parameters were filled
Rails::addRoute('search', Search::class, 'search');
```

### Anonymous routes
For simple routes, you don't need to create a controller. Use `Rails::addAnonymous()` with a function. The function receives a generic controller instance, the request and then the route parameters.

```php
use Glowie\Core\Http\Generic;
use Glowie\Core\Http\Request;

Rails::addAnonymous('hello/:name', function (Generic $controller, Request $request, $name) {
    echo "Hello, $name!";
});
```

The generic controller has the same properties and methods of a regular controller, like `$controller->params`, `$controller->renderView()` and `$controller->renderLayout()`.

The third and fourth parameters are the accepted methods and the route name.

### View routes
If a route only needs to render a view or layout, use `Rails::addView()` or `Rails::addLayout()`:

```php
// Renders app/views/about.phtml
Rails::addView('about', 'about', ['title' => 'About us']);

// Renders app/views/contact.phtml inside the "default" layout
Rails::addLayout('contact', 'default', 'contact', ['title' => 'Contact']);
```

### Redirect routes
To simply redirect a route to another URL, use `Rails::addRedirect()`. The first parameter is the URI, and the remaining parameters are:

**target**
The URL to redirect to.

**code**
The HTTP status code of the redirect. Defaults to the `other.default_redirect_code` setting (`302 Found`).

**methods**
The accepted HTTP methods, like in `Rails::addRoute()`.

**name**
The route name, like in `Rails::addRoute()`.

_Example_
```php
use Glowie\Core\Http\Response;

// myapp.com/blog
Rails::addRedirect('blog', 'https://myappblog.wordpress.com');

// Permanent redirect
Rails::addRedirect('old-page', url('new-page'), Response::HTTP_MOVED_PERMANENTLY);
```

### Protected routes
Routes can be protected by [middlewares](docs/%%version%%/basic-application-modules/middlewares). Use `Rails::addProtectedRoute()`. The second parameter is a middleware classname (or an array of them), and the remaining parameters are the same as `Rails::addRoute()`. If no middleware is given, `Glowie\Middlewares\Authenticate` is used.

```php
use Glowie\Controllers\Dashboard;
use Glowie\Middlewares\Authenticate;

Rails::addProtectedRoute('dashboard', Authenticate::class, Dashboard::class, 'index');
```

There is also a protected version of anonymous routes:

```php
Rails::addProtectedAnonymous('secret', function ($controller) {
    echo 'You are logged in!';
}, Authenticate::class);
```

### Mapping multiple routes
To create many routes at once, use `Rails::mapRoutes()`. It receives an associative array with the route URI as the key, and an array with the route **controller**, **action** and **name** as the value. The second parameter is the accepted methods for all of them.

_Example_
```php
use Glowie\Controllers\Blog;

Rails::mapRoutes([
    'blog/new' => [Blog::class, 'store', 'blog-store'],
    'blog/edit' => [Blog::class, 'update', 'blog-update'],
    'blog/delete' => [Blog::class, 'destroy', 'blog-destroy']
], ['post', 'put']);
```

`Rails::mapProtectedRoutes()` works the same way, receiving the middleware as the second parameter and the methods as the third.

### Resource routes
For a typical CRUD resource, `Rails::addResource()` creates all the routes at once. Pass the resource name and the controller:

```php
use Glowie\Controllers\Photos;

Rails::addResource('photos', Photos::class);
```

This creates the following routes:

| Method | URI | Action | Route name |
| --- | --- | --- | --- |
| GET | `photos` | `index` | `photos-index` |
| GET | `photos/create` | `create` | `photos-create` |
| POST | `photos` | `store` | `photos-store` |
| GET | `photos/:id` | `show` | `photos-show` |
| GET | `photos/:id/edit` | `edit` | `photos-edit` |
| PUT, PATCH | `photos/:id` | `update` | `photos-update` |
| DELETE | `photos/:id` | `destroy` | `photos-destroy` |

To skip some of them, pass an array of action names as the third parameter:

```php
Rails::addResource('photos', Photos::class, ['create', 'edit']);
```

> [!TIP]
> HTML forms only send GET and POST requests. To call the `update` and `destroy` routes from a form, send a hidden `_method` field with `PUT`, `PATCH` or `DELETE`. See [Request](docs/%%version%%/basic-application-modules/request#request-method).

Use `php firefly create-controller --name=Photos -resource` to create a controller with all these actions.

### Route groups
Groups let you share settings between many routes. Create them with a function that registers the routes inside it.

**Named groups**
`Rails::groupRoutes()` gives a group name to all routes inside it. Set the third parameter to `true` to also use the group name as a URI prefix.

```php
Rails::groupRoutes('admin', function () {
    Rails::addRoute('users', Admin::class, 'users'); // myapp.com/admin/users
    Rails::addRoute('settings', Admin::class, 'settings'); // myapp.com/admin/settings
}, true);
```

You can check if the current route belongs to a group with `Util::isCurrentGroup('admin')`, which is useful to highlight menu items.

**Middleware groups**
`Rails::protected()` applies one or more middlewares to all routes inside it:

```php
Rails::protected([Authenticate::class, RateLimiter::class], function () {
    Rails::addRoute('profile', Users::class, 'profile');
    Rails::addRoute('orders', Orders::class, 'index');
});
```

**Controller groups**
`Rails::controller()` sets the default controller of the routes inside it, so you can omit it:

```php
Rails::controller(Users::class, function () {
    Rails::addRoute('users', null, 'index');
    Rails::addRoute('users/:id', null, 'show');
});
```

**Domain groups**
`Rails::domain()` restricts the routes inside it to a specific hostname:

```php
Rails::domain('api.myapp.com', function () {
    Rails::addRoute('status', Api::class, 'status');
});
```

> [!NOTE]
> Groups cannot be nested. When a group function ends, its settings are reset.

### Global middlewares
To apply middlewares to **all** routes of your application, use `Rails::setGlobalMiddleware()`. Global middlewares run before the route middlewares.

```php
use Glowie\Middlewares\ValidateCsrfToken;

Rails::setGlobalMiddleware(ValidateCsrfToken::class);
```

### Aliases
Aliases are short names for controllers and middlewares, which make your routes file cleaner. Register them with `Rails::alias()`:

```php
use Glowie\Middlewares\Authenticate;
use Glowie\Middlewares\RateLimiter;

Rails::alias([
    'auth' => Authenticate::class,
    'throttle' => RateLimiter::class
]);

Rails::addRoute('profile', Users::class, 'profile')->middleware(['auth', 'throttle']);
```

An alias can receive an argument after a colon, like `auth:admin`. The argument is available in the controller or middleware as `$this->alias`:

```php
Rails::addRoute('admin', Admin::class, 'index')->middleware('auth:admin');

// In the middleware
public function handle()
{
    $guard = $this->alias; // "admin"
    return auth($guard)->check();
}
```

### Auto routing
Glowie can resolve routes automatically when no route matches the requested URI.

Auto routing is disabled by default. To enable it, in the routes file use:

```php
Rails::setAutoRouting(true);
```

With auto routing, URIs are parsed as `[controller]/[action]/[parameters...]`. The controller and action names are converted to **PascalCase** (controller) and **camelCase** (action). The controller can be named `Name` or `NameController`.

If no controller is given, `Glowie\Controllers\Main` is used. If no action is given, `index` is used.

_Example_
- `myapp.com` calls the `Main` controller with the `index()` action.
- `myapp.com/about` calls the `About` controller with the `index()` action.
- `myapp.com/about/contact` calls the `About` controller with the `contact()` action.
- `myapp.com/products/list-products/123/abc` calls the `Products` controller with the `listProducts()` action, and the remaining segments are stored in `$this->params`:

```php
echo $this->params->param1; // 123
echo $this->params->param2; // abc
```

If the controller or action is not found, a **404 Not Found** error is returned.

> [!WARNING]
> With auto routing, every public method of every controller can be reached by a URL. Use it with care.

### Generating URLs
Use the `route()` helper to get the URL of a named route. Pass the route parameters as an associative array. Parameters that are not part of the route are added to the query string.

```php
route('blog-show', ['id' => 10]); // https://myapp.com/blog/10
route('blog-show', ['id' => 10, 'ref' => 'home']); // https://myapp.com/blog/10?ref=home
```

> [!NOTE]
> If a required parameter is missing, an exception is thrown.

To get a URL relative to the application base URL, use the `url()` helper:

```php
url('blog/10'); // https://myapp.com/blog/10
```

In [Skeltch](docs/%%version%%/extra/skeltch) views, use `{ route('blog-show', ['id' => 10]) }` and `{ url('blog/10') }`.

### Getting route information
The `Rails` class has some useful methods to inspect the routes:

```php
Rails::getCurrentRoute(); // name of the current route
Rails::getCurrentGroup(); // group of the current route
Rails::getParams(); // Element with the current route parameters
Rails::getRoute('blog-show'); // settings of a route, or null
Rails::getAllRoutes(); // Collection with all routes
```

To check if the current route is a specific one, use `Util::isCurrentRoute('blog-show')`.

To list all your application routes from the console, use:

```plaintext
php firefly routes
```

You can order the list with `--order=name`, `--order=uri` or `--order=methods`.
