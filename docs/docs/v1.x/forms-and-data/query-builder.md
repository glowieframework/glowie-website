# Query Builder

[toc]

### Introduction
**Kraken** is the Glowie query builder. It gives you a fluent way to create and run database queries, and it works with all the supported [databases](docs/%%version%%/forms-and-data/databases). All values are escaped automatically, protecting your application against SQL injection.

### Creating a Kraken instance
Use the `db()` helper and set the table, or create a new instance of `Glowie\Core\Database\Kraken`, passing the table name and the connection name (`default` if omitted):

```php
use Glowie\Core\Database\Kraken;

$query = db()->table('users');
$query = db('reports')->table('sales');
$query = new Kraken('users');
$query = new Kraken('sales', 'reports');
```

Most methods return the instance itself, so you can chain them. After a query runs, the builder is cleared and can be reused.

> [!TIP]
> [Models](docs/%%version%%/forms-and-data/models) extend Kraken, so every method on this page also works with them.

### Retrieving results
**All rows**
`fetchAll()` returns a [Collection](docs/%%version%%/extra/collections) with all the resulting rows:

```php
$users = db()->table('users')->fetchAll();

foreach ($users as $user) {
    echo $user->name;
}
```

**A single row**
`fetchRow()` returns the first row, or `null` if nothing was found:

```php
$user = db()->table('users')->where('email', 'contact@example.com')->fetchRow();
```

Rows are `DbRow` objects ([Elements](docs/%%version%%/forms-and-data/element)). To get associative arrays instead, call `asArray()` before fetching.

### Select
By default, all columns are selected. To choose the columns, use `select()` with a column name, a comma-separated list of columns or an array of column names. `addSelect()` adds columns to the existing selection.

```php
db()->table('users')->select('name')->fetchAll();
db()->table('users')->select('id, name, email')->fetchAll();
db()->table('users')->select(['id', 'name', 'email AS contact'])->fetchAll();
db()->table('users')->select('id')->addSelect('name')->fetchAll();

// Only distinct rows
db()->table('users')->select('country')->distinct()->fetchAll();
```

For raw expressions, use `rawSelect()` and `addRawSelect()`, or wrap a value with `Kraken::raw()`:

```php
db()->table('orders')->rawSelect('COUNT(*) AS total, status')->groupBy('status')->fetchAll();
db()->table('orders')->select(['id', Kraken::raw('total * 1.1 AS total_with_tax')])->fetchAll();
```

To select the result of a subquery, use `selectSub()` or `addSelectSub()`:

```php
$lastOrder = db()->table('orders')->select('MAX(created_at)')->rawWhere('orders.user_id = users.id');

db()->table('users')->select('name')->addSelectSub('last_order', $lastOrder)->fetchAll();
```

### From
The table is usually set in the constructor or with `table()`. You can also use `from()`, `rawFrom()` or a subquery with `fromSub()`:

```php
db()->from('users')->fetchAll();
db()->fromSub('active_users', db()->table('users')->where('active', true))->fetchAll();
```

### Where clauses
Use `where()` with the column, the operator and the value. If you omit the operator, `=` is used.

```php
db()->table('users')->where('active', true)->fetchAll();
db()->table('users')->where('age', '>=', 18)->fetchAll();
db()->table('users')->where('name', 'LIKE', 'Glow%')->fetchAll();
```

Multiple `where()` calls are joined with `AND`. To use `OR`, use `orWhere()`:

```php
db()->table('users')
    ->where('role', 'admin')
    ->orWhere('role', 'editor')
    ->fetchAll();
```

You can pass many conditions at once as an array:

```php
db()->table('users')->where([
    ['active', true],
    ['age', '>=', 18]
])->fetchAll();
```

**Special values**
- An array value creates an `IN` condition: `where('id', [1, 2, 3])`.
- A `null` value creates an `IS NULL` condition: `where('deleted_at', null)`.
- `BETWEEN` accepts an array: `where('age', 'BETWEEN', [18, 30])`.

**Grouping conditions**
Pass a function to group conditions inside parentheses:

```php
// SELECT * FROM users WHERE active = 1 AND (role = 'admin' OR role = 'editor')
db()->table('users')
    ->where('active', true)
    ->where(function ($query) {
        $query->where('role', 'admin')->orWhere('role', 'editor');
    })
    ->fetchAll();
```

**Other where methods**
All of them also have an `or` version, like `orWhereIn()`.

```php
->whereIn('id', [1, 2, 3])
->whereNotIn('status', ['banned', 'deleted'])
->whereBetween('price', 10, 100)
->whereNotBetween('price', 10, 100)
->whereNull('deleted_at')
->whereNotNull('email_verified_at')
->whereColumn('updated_at', '>', 'created_at') // compares two columns
->rawWhere('YEAR(created_at) = 2025') // raw SQL condition
```

**Date conditions**

```php
->whereDate('created_at', '2025-01-31')
->whereDay('created_at', 31)
->whereMonth('created_at', 1)
->whereYear('created_at', '>=', 2024)
->whereTime('created_at', '12:00:00')
->whereHour('created_at', 12)
->whereMinute('created_at', 30)
->whereSecond('created_at', 0)
```

**Subquery conditions**

```php
$admins = db()->table('roles')->select('user_id')->where('name', 'admin');

->whereInSub('id', $admins)
->whereNotInSub('id', $admins)
->whereSub('total', '>', db()->table('orders')->select('AVG(total)'))
->whereExistsSub(db()->table('orders')->rawWhere('orders.user_id = users.id'))
->whereNotExistsSub($query)
```

### Joins
Use `join()` (or `innerJoin()`), `leftJoin()`, `rightJoin()` and `fullJoin()`, passing the table and the columns to compare:

```php
db()->table('users')
    ->select(['users.name', 'orders.total'])
    ->join('orders', 'orders.user_id', 'users.id')
    ->fetchAll();

db()->table('users')
    ->leftJoin('profiles', 'profiles.user_id', '=', 'users.id')
    ->fetchAll();
```

For joins with many conditions, pass a function and use `on()` and `orOn()`:

```php
db()->table('users')
    ->join('orders', function ($query) {
        $query->on('orders.user_id', 'users.id')->on('orders.status', 'paid');
    })
    ->fetchAll();
```

For raw joins, use `rawJoin('LEFT JOIN ...')`.

### Grouping
```php
db()->table('orders')
    ->select(['status', Kraken::raw('COUNT(*) AS total')])
    ->groupBy('status')
    ->having('total', '>', 10)
    ->fetchAll();
```

`having()` accepts the same parameters as `where()`, and there are also `orHaving()`, `rawHaving()`, `havingIn()`, `havingNotIn()`, `havingBetween()`, `havingNotBetween()`, `havingNull()` and `havingNotNull()` (with their `or` versions). For raw grouping, use `rawGroupBy()`.

### Ordering
```php
->orderBy('name') // ascending
->orderBy('created_at', 'DESC')
->orderByDesc('created_at')
->orderBy('last_name')->orderBy('first_name') // multiple columns
->orderBy(['last_name', 'first_name']) // multiple columns, same direction
->orderBy(['created_at' => 'DESC', 'name' => 'ASC']) // multiple columns and directions
->orderBy('deleted_at', 'DESC NULLS LAST') // NULLS FIRST/LAST (PostgreSQL and SQLite)
->orderByRandom() // random order (RAND(), RANDOM() or NEWID(), depending on the driver)
->rawOrderBy('FIELD(status, "active", "pending")')
```

### Limit and offset
`limit()` with one parameter limits the number of rows. With two parameters, the first is the offset and the second is the limit.

```php
->limit(10) // first 10 rows
->limit(20, 10) // 10 rows, skipping the first 20
->limit(10)->offset(20) // same as above
```

### Unions
```php
$first = db()->table('users')->select('name')->where('role', 'admin');

db()->table('customers')->select('name')->union($first)->fetchAll();
db()->table('customers')->select('name')->unionAll($first)->fetchAll();
```

For raw unions, use `rawUnion()` and `rawUnionAll()`.

### Conditional clauses
To apply a clause only when a condition is true, use `when()`. The optional third parameter runs when the condition is false. `unless()` does the opposite.

```php
$search = $this->get->search;

db()->table('products')
    ->when(!empty($search), function ($query) use ($search) {
        $query->where('name', 'LIKE', "%$search%");
    })
    ->fetchAll();
```

### Aggregates
```php
$total = db()->table('users')->count();
$total = db()->table('users')->where('active', true)->count('id');
$sum = db()->table('orders')->sum('total');
$max = db()->table('orders')->max('total');
$min = db()->table('orders')->min('total');
$avg = db()->table('orders')->avg('total');

$exists = db()->table('users')->where('email', $email)->exists();
$doesntExist = db()->table('users')->where('email', $email)->doesntExist();
```

### Inserting
Use `insert()` with an associative array of columns and values. To insert many rows at once, pass an array of arrays.

```php
db()->table('users')->insert([
    'name' => 'Glowie',
    'email' => 'contact@example.com'
]);

db()->table('users')->insert([
    ['name' => 'First', 'email' => 'first@example.com'],
    ['name' => 'Second', 'email' => 'second@example.com']
]);

$id = db()->table('users')->lastInsertId();
```

Other insert methods:

```php
// Ignores rows that would cause errors, like duplicate keys (INSERT IGNORE)
db()->table('users')->insertIgnore($data);

// Replaces rows with the same primary or unique key (REPLACE)
db()->table('users')->replace($data);

// Inserts, or updates the given columns if the row already exists (ON DUPLICATE KEY UPDATE)
db()->table('stats')->upsert(['day' => '2025-01-31', 'visits' => 1], ['visits' => Kraken::raw('visits + 1')]);
```

### Updating
Use `update()` with the columns and values to change:

```php
db()->table('users')->where('id', 1)->update(['name' => 'New name']);

// Raw expressions
db()->table('posts')->where('id', 1)->update(['views' => Kraken::raw('views + 1')]);

$changed = db()->table('users')->affectedRows();
```

### Deleting
```php
db()->table('users')->where('id', 1)->delete();
```

### Safe mode
To protect you from accidents, Kraken does not run an `update()` or `delete()` without a `where()` clause. An exception is thrown instead. If you really want to change all rows, disable the safe mode first:

```php
db()->table('logs')->withoutSafeUpdateDeletes()->delete();
```

Use `withSafeUpdateDeletes()` to enable it again.

### Pagination
`paginate()` returns the rows of a page and the pagination details. Pass the current page, the number of results per page (25 by default) and, optionally, how many page links to show.

```php
$page = $this->request->getInt('page') ?: 1;
$result = db()->table('posts')->orderByDesc('created_at')->paginate($page, 10, 5);
```

The result is an [Element](docs/%%version%%/forms-and-data/element) with:

| Key | Description |
| --- | --- |
| `data` | Collection with the rows of the current page. |
| `page` | Current page. |
| `is_valid` | Whether the page has results. |
| `pages` | Collection of page links, each with `label` and `active`. |
| `from` / `to` | Position of the first and last results of the page. |
| `total_pages` | Total number of pages. |
| `previous_page` / `next_page` | Previous and next page numbers, or `null`. |
| `results_per_page` | Results per page. |
| `total_results` | Total number of results. |
| `range` | The range of page links. |

```html
{ foreach($this->result->data as $post) }
    <h2>{{ $post->title }}</h2>
{ /foreach }

<nav>
    { foreach($this->result->pages as $link) }
        <a href="?page={{ $link->label }}" class="{ class(['active' => $link->active]) }">{{ $link->label }}</a>
    { /foreach }
</nav>
```

### Chunking results
To process a large number of rows without loading all of them into memory, use `chunk()`. The function receives a Collection with each chunk. Return `false` to stop.

```php
db()->table('users')->orderBy('id')->chunk(500, function ($users) {
    foreach ($users as $user) {
        // ...
    }
});
```

### Locking
```php
->lockForUpdate() // SELECT ... FOR UPDATE
->sharedLock() // SELECT ... FOR SHARE
```

Use them inside a [transaction](docs/%%version%%/forms-and-data/databases#database-transactions).

### Debugging queries
To see the SQL query built so far, without running it, use `getQuery()`:

```php
echo db()->table('users')->where('active', true)->getQuery();
// SELECT * FROM `users` WHERE `active` = '1'
```

To reset the builder, use `clearQuery()`.
