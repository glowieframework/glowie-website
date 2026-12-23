# Cache

[toc]

### Introduction
Some tasks in your application can be slow, like heavy database queries or requests to external APIs. With the **Cache**, you can store the results of these tasks for some time and use them again in the next requests, making your application faster.

Glowie's Cache stores any PHP value (strings, numbers, arrays, objects...) that can be serialized, with an optional expiration time.

### Configuration
The cache settings are in the `cache` section of the `app/config/Config.php` file:

```php
'cache' => [

    // Cache driver ("file" or "database")
    'driver' => 'file',

    // Cache table name
    'table' => 'cache',

    // Cache file path (for "file" driver only)
    'path' => storage_path('cache/cache.db'),

    // Cache database connection (for "database" driver only)
    'connection' => 'default'

],
```

#### File driver
The `file` driver is the default. It stores the cache in a SQLite database file, set in the `path` setting. The file and the cache table are created automatically when you use the cache for the first time.

> [!IMPORTANT]
> The `file` driver requires the `pdo_sqlite` PHP extension, and the `app/storage/cache` folder must be writable.

#### Database driver
The `database` driver stores the cache in a table of one of your [database connections](docs/%%version%%/forms-and-data/databases), set in the `connection` setting. This is a good choice when your application runs in more than one server.

Before using it, create the cache table. Firefly can create the migration for you:

```plaintext
php firefly create-cache-migration
php firefly migrate
```

### Storing values
Use the `cache()` helper without arguments to get a Cache instance, or create a new instance of `Glowie\Core\Tools\Cache`. Then, use `set()` with the key, the value and the expiration time in seconds. If you do not set an expiration time, the value never expires.

```php
use Glowie\Core\Tools\Cache;

cache()->set('total_users', 150, 3600);

$cache = new Cache();
$cache->set('settings', ['theme' => 'dark']); // never expires
```

You can use these constants as the expiration time:

| Constant | Time |
| --- | --- |
| `Cache::EXPIRES_MINUTE` | 1 minute (60 seconds) |
| `Cache::EXPIRES_HOUR` | 1 hour (3600 seconds) |
| `Cache::EXPIRES_DAY` | 1 day (86400 seconds) |
| `Cache::EXPIRES_NEVER` | Never expires (`null`) |

```php
cache()->set('rates', $rates, Cache::EXPIRES_HOUR);
cache()->set('rates', $rates, Cache::EXPIRES_DAY * 7); // 1 week
```

To store many values at once, pass an associative array. All the values use the same expiration time.

```php
cache()->set([
    'total_users' => 150,
    'total_posts' => 1200
], Cache::EXPIRES_HOUR);
```

Setting a key that already exists replaces its value and expiration time. You can also set values as properties, but they never expire:

```php
cache()->total_users = 150;
```

### Retrieving values
Use `get()` with the key and an optional default value, returned if the key does not exist or is expired. You can also use the `cache()` helper with the key, or read the value as a property.

```php
$total = cache()->get('total_users', 0);

$total = cache('total_users', 0);

$total = cache()->total_users;
```

#### Caching the result of a task
A common pattern is to check if a value is in the cache. If not, run the slow task and store its result:

```php
public function index()
{
    $products = cache('featured_products');

    if (is_null($products)) {
        $products = db()->table('products')->where('featured', true)->fetchAll()->toArray();
        cache()->set('featured_products', $products, Cache::EXPIRES_HOUR);
    }

    return view('home', ['products' => $products]);
}
```

#### Checking if a key exists
`has()` checks if a key exists and is not expired. `missing()` checks the opposite. You can pass an array of keys: `has()` returns `true` if **any** of them exists, and `missing()` returns `true` if any of them is missing.

```php
if (cache()->has('total_users')) {
    // ...
}

if (cache()->missing(['rates', 'settings'])) {
    // ...
}

isset(cache()->total_users);
```

#### Expiration time
`getExpiration()` returns the Unix timestamp when a key expires. It returns `null` if the key does not exist, and `0` if it never expires.

```php
$timestamp = cache()->getExpiration('total_users');
```

### Incrementing and decrementing
Use `increment()` and `decrement()` to change a numeric value. The amount defaults to `1`. The expiration time does not change. These methods return `false` if the key does not exist or its value is not numeric.

```php
cache()->increment('page_views');
cache()->increment('page_views', 10);
cache()->decrement('stock', 2);
```

### Removing values
`remove()` removes a key or an array of keys. `only()` removes all the keys, except the given ones. You can also use `unset()`.

```php
cache()->remove('total_users');
cache()->remove(['rates', 'settings']);
cache()->only(['settings']);

unset(cache()->total_users);
```

Expired values are not returned, but they stay stored until you remove them. Use `purge()` to delete all the expired values, and `flush()` to delete everything from the cache.

```php
cache()->purge();
cache()->flush();
```

> [!TIP]
> You can run `purge()` regularly with the [Task scheduler](docs/%%version%%/extra/task-scheduling) to keep your cache small.

### Getting all the data
`toArray()` returns all the values that are not expired, with their keys. `toCollection()` returns them as a [Collection](docs/%%version%%/extra/collections), `toJson()` returns them as a JSON string, and `dump()` dumps them and stops the script.

```php
$data = cache()->toArray();
$collection = cache()->toCollection();
echo cache()->toJson();
cache()->dump();
```

### Validating cache data
Just like [Collections](docs/%%version%%/extra/collections), the Cache has the `validate()`, `validateAll()` and `getValidator()` methods to validate its values with the [Validator](docs/%%version%%/forms-and-data/data-validation).

```php
$cache = cache();

if (!$cache->validate(['total_users' => ['required', 'numeric']])) {
    $errors = $cache->getValidator()->getErrors();
}
```

> [!NOTE]
> The `cache()` helper creates a new instance every time it is called, so store the instance in a variable to read the validation errors later.
