# Actions

[toc]

### Introduction
Actions are the public methods of a controller. Each action handles a specific request of your application.

_Example_: You have a `Products` controller, responsible for the product catalog of an e-commerce website. Within this controller you need specific actions for each feature, like `index()`, `show()`, `store()`, `update()` and `destroy()`.

### Creating actions
To create an action, create a new **public method** in the controller class, then link it to a [route](docs/%%version%%/basic-application-modules/routes).

_Example_
```php
<?php

namespace Glowie\Controllers;

class Products extends BaseController
{

    public function index()
    {
        // Lists the products
    }

    public function show()
    {
        // Shows a product
    }
}
```

### Action parameters
Every action receives the current [Request](docs/%%version%%/basic-application-modules/request) as the first argument, followed by the route parameters in the order they appear in the URI. This means you can get route parameters directly as arguments.

_Example_
```php
use Glowie\Core\Http\Request;

// Route: Rails::addRoute('products/:category/:id', Products::class, 'show');

public function show(Request $request, $category, $id)
{
    $category; // the category typed in the URL
    $id; // the ID typed in the URL
}
```

All of them are optional, so you can declare only what you need, or keep using `$this->request` and `$this->params`:

```php
public function show()
{
    $id = $this->params->id;
}
```

### Returning responses
The output of an action is sent to the browser. You can echo content, render a view or set the response body.

```php
// Renders a view inside a layout
public function index()
{
    return layout('default', 'products/index', [
        'products' => \Glowie\Models\Products::make()->all()
    ]);
}

// Returns a JSON response (arrays and objects are converted to JSON)
public function api()
{
    return response(['status' => true, 'data' => []]);
}

// Redirects the user
public function old()
{
    return to_route('products-index');
}
```

See [Response](docs/%%version%%/basic-application-modules/response) for all the available options.

### The init() method
Every controller can have an optional `init()` method. If it exists, it is called before the action of the current request runs. It receives the same parameters as the action.

Use it to create common logic for the whole controller, instead of using the constructor.

> [!NOTE]
> You should not use the `__construct()` method in a controller. Always use `init()` instead. The constructor is reserved for the core controller setup.

_Example_
```php
<?php

namespace Glowie\Controllers;

class Products extends BaseController
{

    public function init()
    {
        if (is_callable([parent::class, 'init'])) parent::init();
        $this->view->categories = \Glowie\Models\Categories::make()->all();
    }

    public function index()
    {
        // init() was called before this method
    }
}
```

> [!IMPORTANT]
> If you have an `init()` method in the `BaseController`, don't forget to call `parent::init()` inside the `init()` method of your other controllers. This ensures the `BaseController` method will also run.

### Stopping with an error
To stop the action and send an HTTP error to the user, use the `abort()` helper with the status code. The request is sent to your [Error controller](docs/%%version%%/extra/error-handling).

```php
public function show($request, $id)
{
    $product = \Glowie\Models\Products::make()->find($id);
    if (!$product) abort(404);

    // ...
}
```
