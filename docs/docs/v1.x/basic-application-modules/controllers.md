# Controllers

[toc]

### Introduction
A controller is the heart of your application. It handles user requests and controls the flow of your app, connecting all its modules. This means rendering views, querying the database, running business logic and every other awesome feature.

Instead of defining all your request handling logic in the routes file, you organize it into controller classes. For example, a `Users` controller can group all the logic related to users: listing, showing, creating, updating and deleting them.

### Creating controllers
A controller is a PHP class in the `Glowie\Controllers` namespace, stored in the `app/controllers` folder.

From [Firefly](docs/%%version%%/extra/cli) CLI you can use the following command to create a new controller:

```plaintext
php firefly create-controller --name=Users
```

The controller file must have the **exact same name** as the controller class (`app/controllers/Users.php`).

This is the default snippet for a controller file:

```php
<?php

namespace Glowie\Controllers;

class Users extends BaseController
{

    public function init()
    {
        // Calls the BaseController init() method
        if (is_callable([parent::class, 'init'])) parent::init();
    }

    public function index()
    {
        // Create something awesome
    }
}
```

The public methods of a controller are called [actions](docs/%%version%%/basic-application-modules/actions). To make an action reachable, link it to a URL in your [routes](docs/%%version%%/basic-application-modules/routes) file:

```php
use Glowie\Controllers\Users;

Rails::addRoute('users', Users::class, 'index');
```

You can organize controllers in subfolders. Just remember to match the namespace with the folder:

```php
<?php

namespace Glowie\Controllers\Admin;

use Glowie\Controllers\BaseController;

class Dashboard extends BaseController
{
    // ...
}
```

### Resource controllers
If your controller handles a typical CRUD resource, use the `-resource` option to create it with all the resource actions (`index`, `show`, `create`, `store`, `edit`, `update` and `destroy`) already in place:

```plaintext
php firefly create-controller --name=Photos -resource
```

Then register all the routes at once with `Rails::addResource()`. See [Resource routes](docs/%%version%%/basic-application-modules/routes#resource-routes).

### The BaseController
`BaseController` is a default controller class located in `app/controllers/BaseController.php`, and every controller of your application extends it.

This means you can create methods and properties in this controller and reuse them in any other controller. This is useful for global logic or properties that must be available in your whole application, removing the need of rewriting code.

`BaseController` extends the `Glowie\Core\Http\Controller` class, which is the core class of Glowie controllers.

_Example_
```php
<?php

namespace Glowie\Controllers;

use Glowie\Core\Http\Controller;

class BaseController extends Controller
{

    public function init()
    {
        // Shares the logged user with all views
        $this->view->user = auth()->getUser();
    }

    protected function notify(string $message)
    {
        $this->session->setFlash('message', $message);
    }
}
```

### Controller properties
Every controller has the following properties available:

| Property | Description |
| --- | --- |
| `$this->request` | The current [Request](docs/%%version%%/basic-application-modules/request) instance. |
| `$this->response` | The current [Response](docs/%%version%%/basic-application-modules/response) instance. |
| `$this->get` | An [Element](docs/%%version%%/forms-and-data/element) with the GET (query string) parameters. |
| `$this->post` | An Element with the POST parameters. |
| `$this->params` | An Element with the [route parameters](docs/%%version%%/basic-application-modules/routes#route-parameters). |
| `$this->session` | The [Session](docs/%%version%%/forms-and-data/session) instance. |
| `$this->route` | The name of the current route. |
| `$this->view` | An Element with parameters shared with all views rendered by this controller. |
| `$this->alias` | The argument of the [route alias](docs/%%version%%/basic-application-modules/routes#aliases), if any. |

_Example_
```php
public function show()
{
    $id = $this->params->id;
    $page = $this->get->get('page', 1);
    $name = $this->post->name;
}
```

### Rendering views
Controllers have methods to render [views](docs/%%version%%/basic-application-modules/views) and [layouts](docs/%%version%%/basic-application-modules/layouts):

```php
// Renders app/views/users/index.phtml
$this->renderView('users/index', ['users' => $users]);

// Renders the "default" layout with the "users/index" view inside it
$this->renderLayout('default', 'users/index', ['users' => $users]);

// Renders a view with a private scope (it does not inherit the controller view parameters)
$this->renderPartial('users/card', ['user' => $user]);

// Renders a Skeltch string
$this->renderInline('<h1>Hello, {{ $this->name }}!</h1>', ['name' => 'Glowie']);
```

You can also use the `view()` and `layout()` helpers, which do the same:

```php
return layout('default', 'users/index', ['users' => $users]);
```

### Validating requests
Controllers have a `validate()` method to quickly validate the request data. If the validation fails, a **400 Bad Request** error is thrown automatically. See [Data validation](docs/%%version%%/forms-and-data/data-validation).

```php
public function store()
{
    $this->validate([
        'name' => ['required', 'max_length:100'],
        'email' => ['required', 'email']
    ]);

    // The data is valid
}
```

### Avoiding the constructor
You should not override the `__construct()` method in a controller, since the constructor is used for the core controller setup. Use the `init()` method instead. See [Actions](docs/%%version%%/basic-application-modules/actions#the-init-method).
