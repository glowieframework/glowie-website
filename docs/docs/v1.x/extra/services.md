# Services

[toc]

### Introduction
As your application grows, your controllers can become big and hard to maintain. **Services** are classes where you put the business logic of your application, like creating an order, calculating prices or integrating with an external API. This keeps your controllers small, and lets you reuse the same logic in many controllers, commands and jobs.

Services are stored in the `app/services` folder, inside the `Glowie\Services` namespace.

### Creating services
Create a new service with Firefly:

```plaintext
php firefly create-service --name=OrderService
```

This creates the `app/services/OrderService.php` file:

```php
namespace Glowie\Services;

use Glowie\Core\Service;

class OrderService extends Service
{
    // Create something awesome
}
```

Now, add your methods to the class:

```php
namespace Glowie\Services;

use Glowie\Core\Service;
use Glowie\Models\Orders;

class OrderService extends Service
{
    public function create(array $items)
    {
        $total = collect($items)->sum('price');

        // Returns the ID of the new order
        return (new Orders())->create([
            'user_id' => auth()->getUserId(),
            'items' => json_encode($items),
            'total' => $total
        ]);
    }
}
```

### Using services
Create an instance of the service, or use the static `make()` method:

```php
namespace Glowie\Controllers;

use Glowie\Services\OrderService;

class Orders extends BaseController
{
    public function store()
    {
        $orderId = OrderService::make()->create($this->post->items);
        return to_route('orders.show', ['id' => $orderId]);
    }
}
```

### Request data in services
Just like in controllers, services have properties with data from the current request:

| Property | Description |
| --- | --- |
| `$this->get` | An [Element](docs/%%version%%/forms-and-data/element) with the GET (query string) parameters. |
| `$this->post` | An Element with the POST parameters. |
| `$this->params` | An Element with the [route parameters](docs/%%version%%/basic-application-modules/routes). |
| `$this->request` | The current [Request](docs/%%version%%/basic-application-modules/request) instance. |
| `$this->route` | The name of the current route. |
| `$this->session` | A [Session](docs/%%version%%/forms-and-data/session) instance. |

_Example_
```php
class ProductService extends Service
{
    public function search()
    {
        return db()->table('products')
            ->where('name', 'LIKE', '%' . $this->get->get('q', '') . '%')
            ->fetchAll();
    }
}
```

> [!NOTE]
> When the service runs in the command line (like in a command or a [job](docs/%%version%%/extra/queues)), there is no request. The `get`, `post`, `request` and `session` properties are empty Elements.

> [!TIP]
> To make your services easier to reuse, prefer receiving the data as method arguments instead of reading it from the request directly.
