# Databases

[toc]

### Introduction
Almost every web application works with a database. Glowie makes it easy with a fluent [query builder](docs/%%version%%/forms-and-data/query-builder) called **Kraken**, an ORM based on [models](docs/%%version%%/forms-and-data/models), a [schema builder](docs/%%version%%/extra/skeleton) and [migrations](docs/%%version%%/extra/migrations).

All of them connect through [PDO](https://php.net/manual/en/book.pdo.php), and the following databases are supported:

| Database | Driver name | Default port | PHP extension |
| --- | --- | --- | --- |
| MySQL / MariaDB | `mysql` | 3306 | `pdo_mysql` |
| PostgreSQL | `pgsql` | 5432 | `pdo_pgsql` |
| SQLite | `sqlite` | - | `pdo_sqlite` |
| SQL Server | `sqlsrv` | 1433 | `pdo_sqlsrv` or `pdo_dblib` |

### Configuration
Database connections are configured in the `database` group of your [App configuration](docs/%%version%%/getting-started/app-configuration). Each connection has a name, and the `default` connection is used when no name is given. Its credentials are read from the `.env` file:

```plaintext
DB_DRIVER="mysql"
DB_HOST="127.0.0.1"
DB_USERNAME="root"
DB_PASSWORD="secret"
DB_DATABASE="glowie"
DB_PORT=3306
```

You can create as many connections as you need:

```php
'database' => [
    'default' => [
        'driver' => env('DB_DRIVER', 'mysql'),
        'host' => env('DB_HOST', '127.0.0.1'),
        'username' => env('DB_USERNAME', 'root'),
        'password' => env('DB_PASSWORD', ''),
        'db' => env('DB_DATABASE', 'glowie'),
        'port' => (int) env('DB_PORT', 3306),
        'charset' => 'utf8mb4',
        'strict' => false,
        'options' => []
    ],

    'reports' => [
        'driver' => 'pgsql',
        'host' => env('REPORTS_DB_HOST'),
        'username' => env('REPORTS_DB_USERNAME'),
        'password' => env('REPORTS_DB_PASSWORD'),
        'db' => 'reports',
        'port' => 5432
    ],

    'sqlite' => [
        'driver' => 'sqlite',
        'path' => storage_path('database.sqlite')
    ]
],
```

| Setting | Description |
| --- | --- |
| `driver` | `mysql`, `pgsql`, `sqlite` or `sqlsrv`. Defaults to `mysql`. |
| `host` | Database server hostname. Required, except for SQLite. |
| `username` / `password` | Database credentials. The username is required, except for SQLite. |
| `db` | Database name. Required, except for SQLite. |
| `port` | Server port. If empty, the driver default port is used. |
| `charset` | Connection charset. Defaults to `utf8`. |
| `strict` | Enables the MySQL strict mode. |
| `path` | Location of the database file (SQLite only). |
| `options` | Array of extra [PDO attributes](https://php.net/manual/en/pdo.setattribute.php). |

Connections are opened only when they are used for the first time.

### Testing the connection
To check if your application can connect to a database, use:

```plaintext
php firefly test-database
php firefly test-database --connection=reports
```

### Running queries
The `db()` helper returns a [Kraken](docs/%%version%%/forms-and-data/query-builder) instance. Set the table and build your query:

```php
$users = db()->table('users')->where('active', true)->fetchAll();

// Using another connection
$sales = db('reports')->table('sales')->fetchAll();
```

You can also create the instance yourself, passing the table and the connection name:

```php
use Glowie\Core\Database\Kraken;

$db = new Kraken('users', 'default');
```

### Raw SQL queries
To run a raw SQL query, use `query()`. By default, it returns an array with the resulting rows. Set the second parameter to `false` for queries that do not return rows.

```php
$rows = db()->query('SELECT * FROM users WHERE active = 1');
db()->query('TRUNCATE TABLE logs', false);
```

To run a query with parameters safely, use `prepared()` with PDO placeholders:

```php
$rows = db()->prepared('SELECT * FROM users WHERE email = ?', ['contact@example.com']);
$rows = db()->prepared('SELECT * FROM users WHERE id = :id', ['id' => 10]);
db()->prepared('UPDATE users SET name = ? WHERE id = ?', ['Glowie', 10], false);
```

> [!CAUTION]
> Never concatenate user input into raw queries. Use `prepared()` or the query builder, which escape values for you.

To escape values and identifiers manually, use `escape()` and `escapeIdentifier()`.

### Returned rows
Rows are returned as `DbRow` objects, which are [Elements](docs/%%version%%/forms-and-data/element). Access columns as properties:

```php
$user = db()->table('users')->where('id', 1)->fetchRow();
echo $user->name;
echo $user->get('email');
$columns = $user->getColumns(); // array with the column names
```

If you prefer associative arrays, call `asArray()` before fetching. To go back to objects, use `asElement()`.

```php
$user = db()->table('users')->asArray()->where('id', 1)->fetchRow();
echo $user['name'];
```

### Database transactions
Transactions run a group of queries as a single operation: if one of them fails, none of the changes are saved. Use `transaction()` with a function. If the function throws an exception, the transaction is rolled back and the exception is thrown again. Otherwise, it is committed.

```php
db()->transaction(function ($db) {
    $db->table('accounts')->where('id', 1)->update(['balance' => Kraken::raw('balance - 100')]);
    $db->table('accounts')->where('id', 2)->update(['balance' => Kraken::raw('balance + 100')]);
});
```

You can also control the transaction manually:

```php
$db = db();
$db->beginTransaction();

try {
    $db->table('orders')->insert(['user_id' => 1, 'total' => 100]);
    $db->table('stock')->where('product_id', 5)->update(['quantity' => Kraken::raw('quantity - 1')]);
    $db->commit();
} catch (Throwable $e) {
    $db->rollback();
    throw $e;
}
```

### Foreign key checks
To temporarily disable foreign key checks (MySQL and SQLite), for example while importing data, use:

```php
db()->disableFkChecks();
// ...
db()->enableFkChecks();
```

### Listening to queries
To log or debug all queries run by your application, register a listener with `Factory::listen()`. The function receives the connection name, the SQL query, the bindings, the duration in milliseconds and whether the query succeeded.

```php
use Glowie\Core\Database\Factory;

Factory::listen(function ($connection, $query, $bindings, $time, $success) {
    file_put_contents(storage_path('logs/queries.log'), "[$connection] ($time ms) $query" . PHP_EOL, FILE_APPEND);
});
```

### Errors and reconnection
If a query fails, a `Glowie\Core\Exception\QueryException` is thrown with the SQL query and the database error. Connection errors throw a `Glowie\Core\Exception\DatabaseException`.

If a MySQL connection is lost ("MySQL server has gone away"), Glowie reconnects and retries the query once. To reconnect manually, use `reconnect()`.
