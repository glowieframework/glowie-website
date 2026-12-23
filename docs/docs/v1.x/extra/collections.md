# Collections

[toc]

### Introduction
The `Glowie\Core\Collection` class is a wrapper for arrays. It has many useful methods to filter, sort, transform and validate data, and you can chain them together.

```php
$names = collect(['john', 'jane', 'bob'])
    ->filter(fn($name) => $name !== 'bob')
    ->map(fn($name) => ucfirst($name))
    ->implode(', '); // John, Jane
```

Many parts of Glowie return Collections. For example, the [Query Builder](docs/%%version%%/forms-and-data/query-builder) `fetchAll()` method and [Models](docs/%%version%%/forms-and-data/models) return results as Collections.

> [!NOTE]
> Collections are very similar to [Elements](docs/%%version%%/forms-and-data/element). Use Elements for a single object with properties (like a user), and Collections for lists of items.

### Creating Collections
Use the `collect()` helper, the static `make()` method or create a new instance. Set the second argument to `true` to convert nested arrays into Collections too.

```php
use Glowie\Core\Collection;

$collection = collect([1, 2, 3]);
$collection = Collection::make([1, 2, 3]);
$collection = new Collection(['user' => ['name' => 'John']], true);
```

### Accessing data
Collections can be used like arrays. You can read, set and remove items with brackets, loop through them with `foreach` and count them with `count()`. Keys in dot notation are supported.

```php
$user = collect(['name' => 'John', 'address' => ['city' => 'Paris']]);

echo $user['name']; // John
echo $user['address.city']; // Paris
$user['age'] = 30;
unset($user['age']);

foreach ($user as $key => $value) {
    // ...
}

echo count($user); // 2
```

When converted to a string, the Collection is serialized as JSON.

#### get()
Gets the value of a key, with an optional default value. Accepts dot notation keys.

```php
$collection->get('address.city', 'Unknown');
```

#### set()
Sets the value of a key. Accepts dot notation keys. Set the third argument to `true` to use the key as it is, ignoring the dots. You can also pass an array (or another Collection) to merge many values at once.

```php
$collection->set('address.city', 'London');
$collection->set('file.name', 'photo.jpg', true); // key is "file.name"
$collection->set(['name' => 'Jane', 'age' => 25]);
```

#### remove()
Removes a key, or an array of keys. Accepts dot notation keys. Set the second argument to `true` to ignore the dots.

```php
$collection->remove('age');
$collection->remove(['name', 'address.city']);
```

#### only()
Keeps only the given keys and removes all the others.

```php
$collection->only(['name', 'email']);
```

> [!WARNING]
> `set()`, `remove()`, `only()`, `push()`, `unshift()`, `shift()`, `pop()`, `flush()` and `each()` change the original Collection. All the other methods that return a Collection return a **new** Collection, and the original stays the same.

#### has(), hasAll() and missing()
`has()` checks if a key exists, `hasAll()` checks if all the keys exist and `missing()` checks if a key does not exist. You can pass a single key or an array of keys. Accepts dot notation keys.

```php
$collection->has('name'); // true
$collection->has(['name', 'phone']); // true if any of them exists
$collection->hasAll(['name', 'phone']); // true if all of them exist
$collection->missing('phone'); // true
```

> [!NOTE]
> Keys with a `null` value are treated as missing.

#### first(), last(), firstKey() and lastKey()
Get the first or last value or key of the Collection, with an optional default value if it is empty.

```php
$collection = collect(['a' => 1, 'b' => 2, 'c' => 3]);

$collection->first(); // 1
$collection->last(); // 3
$collection->firstKey(); // a
$collection->lastKey(); // c
```

#### keys() and values()
`keys()` returns a new Collection with the keys. `values()` returns a new Collection with the values and sequential numeric keys.

```php
collect(['a' => 1, 'b' => 2])->keys(); // ['a', 'b']
collect(['a' => 1, 'b' => 2])->values(); // [1, 2]
```

#### random()
Returns a random item.

```php
collect([1, 2, 3])->random();
```

### Adding and removing items

```php
$collection = collect([2, 3]);

$collection->push(4); // [2, 3, 4]
$collection->unshift(1); // [1, 2, 3, 4]
$collection->pop(); // returns 4
$collection->shift(); // returns 1
$collection->flush(); // removes all items
```

#### merge()
Merges the Collection with an array or another Collection.

```php
collect(['a' => 1])->merge(['b' => 2]); // ['a' => 1, 'b' => 2]
```

### Searching

#### contains() and containsStrict()
Check if the Collection has a value. `containsStrict()` also compares the types.

```php
collect([1, 2, 3])->contains('2'); // true
collect([1, 2, 3])->containsStrict('2'); // false
```

#### searchKey()
Returns the key of a value, or `false` if not found. Set the second argument to `true` to compare the types.

```php
collect(['a' => 'red', 'b' => 'blue'])->searchKey('blue'); // b
```

#### find()
Returns the first item where the function returns `true`, or `null`. The function receives the value and the key.

```php
$user = $users->find(fn($user) => $user['email'] === 'john@example.com');
```

#### search()
Returns the first item of a multidimensional Collection where a key matches a value, or an empty array.

```php
$users->search('email', 'john@example.com');
```

#### some() and every()
`some()` checks if at least one item passes the test, and `every()` checks if all items pass.

```php
collect([1, 2, 3])->some(fn($n) => $n > 2); // true
collect([1, 2, 3])->every(fn($n) => $n > 2); // false
```

### Filtering

#### filter() and reject()
`filter()` keeps the items where the function returns `true`. `reject()` keeps the items where it returns `false`. The function receives the value and the key. The original keys are kept, so use `values()` if you need sequential keys again.

```php
$even = collect([1, 2, 3, 4])->filter(fn($n) => $n % 2 === 0); // [1 => 2, 3 => 4]
$odd = collect([1, 2, 3, 4])->reject(fn($n) => $n % 2 === 0)->values(); // [1, 3]
```

#### filterBy()
Keeps the items of a multidimensional Collection where a key matches a value. You can also pass an associative array to match many keys, and set the last argument to `true` to compare the types.

```php
$admins = $users->filterBy('role', 'admin');
$activeAdmins = $users->filterBy(['role' => 'admin', 'active' => 1]);
```

#### unique() and uniqueBy()
`unique()` removes duplicate values. `uniqueBy()` removes items of a multidimensional Collection with a duplicate value in a key.

```php
collect([1, 1, 2, 3, 3])->unique(); // [1, 2, 3]
$users->uniqueBy('email');
```

#### slice() and take()
`slice()` returns a portion of the Collection from an offset, with an optional length. `take()` returns the first items, or the last items if the number is negative. Set the last argument to `true` to keep the keys.

```php
collect([1, 2, 3, 4, 5])->slice(2); // [3, 4, 5]
collect([1, 2, 3, 4, 5])->slice(1, 2); // [2, 3]
collect([1, 2, 3, 4, 5])->take(3); // [1, 2, 3]
collect([1, 2, 3, 4, 5])->take(-2); // [4, 5]
```

#### diff(), diffAssoc() and diffKeys()
Return the items that are not in another Collection, comparing the values, the keys and values, or only the keys. The second argument is an optional comparison function.

```php
collect([1, 2, 3, 4])->diff(collect([2, 4])); // [0 => 1, 2 => 3]
collect(['a' => 1, 'b' => 2])->diffKeys(collect(['a' => 9])); // ['b' => 2]
```

### Sorting

#### sort() and sortKeys()
`sort()` sorts the values and `sortKeys()` sorts by the keys. Use `SORT_ASC` (default) or `SORT_DESC`. In `sort()`, set the second argument to `true` to keep the keys.

```php
collect([3, 1, 2])->sort(); // [1, 2, 3]
collect([3, 1, 2])->sort(SORT_DESC); // [3, 2, 1]
collect(['b' => 1, 'a' => 2])->sortKeys(); // ['a' => 2, 'b' => 1]
```

#### orderBy()
Sorts a multidimensional Collection by a key.

```php
$users->orderBy('name');
$users->orderBy('created_at', SORT_DESC);
```

#### reverse() and shuffle()
`reverse()` reverses the order of the items (set the argument to `true` to keep the keys). `shuffle()` puts the items in a random order.

```php
collect([1, 2, 3])->reverse(); // [3, 2, 1]
collect([1, 2, 3])->shuffle();
```

### Transforming

#### map()
Calls a function for each item and returns a new Collection with the results. The function receives the value.

```php
collect([1, 2, 3])->map(fn($n) => $n * 10); // [10, 20, 30]
```

#### each()
Calls a function for each item. The function receives the value and the key. Return `false` to stop the loop. If the function receives the value by reference, you can change the items of the original Collection.

```php
$users->each(function ($user, $key) {
    echo $user['name'];
});

$prices->each(function (&$price) {
    $price = $price * 1.1;
});
```

#### reduce()
Reduces the Collection to a single value. The function receives the accumulator and the current value.

```php
collect([1, 2, 3])->reduce(fn($total, $n) => $total + $n, 0); // 6
```

#### sum()
Sums all the values, or the values of a key in a multidimensional Collection.

```php
collect([1, 2, 3])->sum(); // 6
$orders->sum('total');
```

#### column()
Returns the values of a key from a multidimensional Collection. The second argument is an optional key to use as the index.

```php
$users->column('email'); // ['john@example.com', 'jane@example.com']
$users->column('name', 'id'); // [1 => 'John', 2 => 'Jane']
```

#### keyBy()
Uses the value of a key as the key of each item. Accepts dot notation keys.

```php
$users->keyBy('id'); // [1 => [...], 2 => [...]]
```

#### groupBy()
Groups the items by the value of a key. Works with arrays and objects.

```php
$users->groupBy('role'); // ['admin' => [...], 'user' => [...]]
```

#### chunk()
Splits the Collection into smaller Collections with the given size.

```php
collect([1, 2, 3, 4, 5])->chunk(2); // [[1, 2], [3, 4], [5]]
```

#### combine()
Uses the values of the Collection as keys and the values of another Collection as values.

```php
collect(['name', 'age'])->combine(collect(['John', 30])); // ['name' => 'John', 'age' => 30]
```

#### flatten() and unflatten()
`flatten()` converts a multidimensional Collection into a single level with keys in dot notation. `unflatten()` does the opposite.

```php
collect(['user' => ['name' => 'John']])->flatten(); // ['user.name' => 'John']
collect(['user.name' => 'John'])->unflatten(); // ['user' => ['name' => 'John']]
```

#### changeKeyCase()
Changes all keys to lowercase (`CASE_LOWER`, default) or uppercase (`CASE_UPPER`).

```php
collect(['Name' => 'John'])->changeKeyCase(CASE_UPPER); // ['NAME' => 'John']
```

#### implode()
Joins the values into a string with a separator.

```php
collect(['a', 'b', 'c'])->implode(', '); // a, b, c
```

### Conditional calls
`when()` calls a function only if the condition is `true`, and `unless()` only if it is `false`. The function receives the Collection. You can also pass a third function to call in the opposite case. Both return the Collection itself.

```php
$collection->when($request->has('tag'), function ($collection) use ($request) {
    $collection->push($request->tag);
});
```

### Pagination
`paginate()` returns an Element with the pagination data of the Collection. The arguments are the current page, the number of results per page and an optional pages range. The `data` and `pages` properties are Collections. See [Util::paginateArray()](docs/%%version%%/extra/util) for all the returned properties.

```php
$page = $posts->paginate(2, 10);

foreach ($page->data as $post) {
    // ...
}
```

### Checking the Collection

```php
$collection->isEmpty();
$collection->isNotEmpty();
$collection->isAssociative(); // has non-sequential keys
$collection->isMultidimensional(); // has arrays inside
```

### Converting

```php
$collection->toArray(); // array
$collection->toJson(); // JSON string
$collection->toJson(JSON_PRETTY_PRINT);
$collection->toElement(); // Element
$collection->dump(); // dumps the data and stops the script
```

Collections can also be returned directly as JSON with `json_encode()` or the `response()` helper.

### Validation
Collections can validate their data with the [Validator](docs/%%version%%/forms-and-data/data-validation).

`validate()` validates each key with its own rules. The arguments are the rules, `$bail` (stop validating a field after the first error), `$bailAll` (stop validating all fields after the first error) and custom error messages.

```php
$data = collect(['name' => 'John', 'email' => 'invalid']);

if (!$data->validate([
    'name' => ['required'],
    'email' => ['required', 'email']
], false, false)) {
    $errors = $data->getValidator()->getErrors();
}
```

`validateAll()` validates all the values with the same rules:

```php
$emails = collect(['john@example.com', 'jane@example.com']);
$emails->validateAll(['required', 'email']); // true
```

Use `getValidator()` to get the Validator instance, with the errors of the last validation.
