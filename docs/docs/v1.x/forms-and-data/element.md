# Element

[toc]

### Introduction
Element is a generic Glowie object used to store and handle data. Basically everything data-related in Glowie uses an `Element`: the request data, route parameters, view parameters, database rows and models all share the same methods described here.

### Creating an Element
To create an Element, create a new instance of the `Glowie\Core\Element` class, or use the `element()` helper. You can pass an associative array with the initial data.

_Example_
```php
use Glowie\Core\Element;

$element = new Element();
$element = Element::make(['name' => 'Glowie', 'version' => 1]);
$element = element(['name' => 'Glowie']);
```

By default, only the first level of the array becomes the Element data. To convert nested associative arrays into Elements too, set the second parameter to `true`:

```php
$element = element(['user' => ['name' => 'Glowie']], true);
echo $element->user->name; // Glowie
```

### Storing data
To store data in the Element, use `set()`. The first parameter is the key, and the second parameter is its value. Values can be of any type.

_Example_
```php
$element->set('name', 'Glowie');

// Dot notation creates nested arrays
$element->set('address.city', 'Sao Paulo');

// Sets many values at once
$element->set(['name' => 'Glowie', 'version' => 1]);
```

To store a key that contains dots without creating nested arrays, set the third parameter to `true`.

You can also use magic properties or array syntax:

```php
$element->name = 'Glowie';
$element['name'] = 'Glowie';
```

### Retrieving data
To retrieve data, use `get()` with the key. The second parameter is an optional default value, returned if the key does not exist.

_Example_
```php
$name = $element->get('name');
$city = $element->get('address.city');
$age = $element->get('age', 18); // 18 if "age" does not exist
```

Magic properties and array syntax also work, returning `null` if the key does not exist:

```php
$name = $element->name;
$name = $element['name'];
```

To get all the keys, use `keys()`.

### Checking for data
To check if a key exists (and is not `null`), use `has()`. To check if it does not exist, use `missing()`. Both accept dot notation and arrays of keys.

```php
$element->has('name'); // true
$element->missing('age'); // true
isset($element->name); // true

// Returns true if any of the keys exists
$element->has(['name', 'age']);

// Returns true if any of the keys is missing
$element->missing(['name', 'age']);
```

### Removing data
```php
// Removes a key
$element->remove('name');
unset($element->name);

// Removes many keys
$element->remove(['name', 'version']);

// Keeps only some keys and removes everything else
$element->only(['name', 'email']);

// Removes all data
$element->flush();
```

> [!WARNING]
> `only()` changes the Element itself. If you need a filtered copy, convert it first: `$element->toCollection()->only(['name'])`.

### Iterating and counting
Elements can be used in `foreach` loops and with `count()`:

```php
foreach ($element as $key => $value) {
    echo "$key: $value";
}

echo count($element);
```

### Converting data
```php
$array = $element->toArray();
$collection = $element->toCollection(); // see Collections
$json = $element->toJson();
echo $element; // prints as JSON
```

To dump the Element content for debugging (and stop the execution), use `$element->dump()`.

### Validating data
Elements can validate their own data. See [Data validation](docs/%%version%%/forms-and-data/data-validation).

```php
$element = element(['email' => 'contact@example.com']);

if ($element->validate(['email' => ['required', 'email']])) {
    // Valid
} else {
    $errors = $element->getValidator()->getErrors();
}
```
