# Util

[toc]

### Introduction
The `Util` class has a set of static methods to help you with common tasks, like working with arrays and strings, generating URLs, tokens and UUIDs, and more.

`Util` is a global class, so you can use it anywhere in your application without importing a namespace. It is also available inside your views.

```php
$slug = Util::slug('Hello World'); // hello-world
```

> [!TIP]
> Many of these methods also have a shorter [helper function](docs/%%version%%/extra/helpers), like `url()`, `route()`, `asset()`, `dd()` and `retry()`.

### Application

#### getVersion()
Returns the current version of the Glowie core.

```php
Util::getVersion(); // 1.12.0
```

#### isCLI()
Returns `true` if the application is running in the command line (like in a [Firefly](docs/%%version%%/extra/cli) command), or `false` otherwise.

```php
if (Util::isCLI()) {
    // ...
}
```

#### dump()
Dumps one or more variables in a human-readable way and stops the script. In the browser, the result is shown in a page with a `500` status code. In the command line, it is printed in the console. Same as the `dd()` helper.

```php
Util::dump($user, $posts);
```

> [!NOTE]
> If `APP_DEBUG` is disabled, the dump content is not shown in the browser. A generic error page is shown instead.

#### retry()
Runs a function until it succeeds (does not throw an exception) or the number of attempts is reached. The third argument is the delay between each try, in milliseconds (defaults to `100`). If all the attempts fail, the last exception is thrown. Same as the `retry()` helper.

```php
$response = Util::retry(3, function () {
    return http()->get('https://api.example.com/users');
}, 500);
```

### URLs

#### baseUrl()
Returns the absolute URL of your application, with an optional path appended. Same as the `url()` helper.

```php
Util::baseUrl(); // https://example.com/
Util::baseUrl('products/list'); // https://example.com/products/list
```

#### baseUrlDomain()
Returns the absolute URL of your application for a custom domain or subdomain. If the domain does not have the protocol, the current one is used.

```php
Util::baseUrlDomain('admin.example.com', 'dashboard'); // https://admin.example.com/dashboard
```

#### location()
Returns the real location of your application in the file system, with an optional path appended.

```php
Util::location('storage/logs');
```

#### route()
Returns the URL of a [named route](docs/%%version%%/basic-application-modules/routes). Route parameters are passed in an associative array (or by position). Extra parameters that are not part of the route are added to the query string. Same as the `route()` helper.

```php
// Route: products/:id
Util::route('products', ['id' => 10]); // https://example.com/products/10
Util::route('products', ['id' => 10, 'tab' => 'reviews']); // https://example.com/products/10?tab=reviews
```

> [!WARNING]
> An `Exception` is thrown if the route does not exist or if a required parameter is missing.

#### isCurrentRoute()
Checks if the name of the current route matches a string.

```html
<a href="{ route('home') }" class="{{ Util::isCurrentRoute('home') ? 'active' : '' }}">Home</a>
```

#### isCurrentGroup()
Checks if the current route belongs to a [route group](docs/%%version%%/basic-application-modules/routes).

```php
if (Util::isCurrentGroup('admin')) {
    // ...
}
```

#### asset()
Returns the URL of a file inside the `app/public/assets` folder. A version token based on the file modification time is added to the URL, so browsers load the new version of the file when it changes. Same as the `asset()` helper.

```php
Util::asset('css/style.css'); // https://example.com/assets/css/style.css?assetVersion=9f1b...
```

You can change the token parameter name in the second argument. If the file does not exist, a `FileException` is thrown.

### Arrays

#### orderArray()
Sorts a multidimensional array by a key. Use `SORT_ASC` (default) or `SORT_DESC` as the order.

```php
$users = [
    ['name' => 'John', 'age' => 30],
    ['name' => 'Jane', 'age' => 25]
];

Util::orderArray($users, 'age'); // Jane, John
Util::orderArray($users, 'age', SORT_DESC); // John, Jane
```

#### filterArray()
Filters a multidimensional array, keeping only the items where a key matches a value. You can also pass an associative array to match many keys. Set the last argument to `true` to compare the types too. The original keys are kept.

```php
Util::filterArray($users, 'age', 30);
Util::filterArray($users, ['name' => 'John', 'age' => 30]);
Util::filterArray($users, 'age', '30', true); // strict comparison
```

#### searchArray()
Returns the first item of a multidimensional array where a key matches a value, or an empty array if nothing is found.

```php
Util::searchArray($users, 'name', 'Jane'); // ['name' => 'Jane', 'age' => 25]
```

#### dotArray()
Flattens a multidimensional array into a single level array with keys in dot notation.

```php
Util::dotArray(['user' => ['name' => 'John', 'address' => ['city' => 'Paris']]]);
// ['user.name' => 'John', 'user.address.city' => 'Paris']
```

#### undotArray()
The opposite of `dotArray()`. Converts an array with keys in dot notation into a multidimensional array.

```php
Util::undotArray(['user.name' => 'John']); // ['user' => ['name' => 'John']]
```

#### recursiveGet()
Gets a value from an array, object or Collection using dot notation. Returns the default value (third argument) if the key does not exist.

```php
$data = ['user' => ['address' => ['city' => 'Paris']]];

Util::recursiveGet($data, 'user.address.city'); // Paris
Util::recursiveGet($data, 'user.phone', 'none'); // none
```

#### arraySet()
Sets a value in a multidimensional array using dot notation. The array is changed by reference.

```php
$data = [];
Util::arraySet($data, 'user.name', 'John'); // ['user' => ['name' => 'John']]
```

#### arrayDelete()
Removes a key from a multidimensional array using dot notation. The array is changed by reference.

```php
Util::arrayDelete($data, 'user.name');
```

#### isAssociativeArray()
Checks if a value is an associative array (with non-sequential keys).

```php
Util::isAssociativeArray(['name' => 'John']); // true
Util::isAssociativeArray(['a', 'b']); // false
```

#### isMultidimensionalArray()
Checks if an array has at least one array inside it.

```php
Util::isMultidimensionalArray([['a'], ['b']]); // true
```

#### randomArray()
Returns a random item from an array.

```php
Util::randomArray(['red', 'green', 'blue']);
```

#### paginateArray()
Paginates an array. The arguments are the array, the current page (defaults to `1`), the number of results per page (defaults to `25`) and an optional range of pages for the `pages` list. It returns an [Element](docs/%%version%%/forms-and-data/element) with the same structure of the [Query Builder pagination](docs/%%version%%/forms-and-data/query-builder):

```php
$result = Util::paginateArray($items, 2, 10, 5);
```

| Property | Description |
| --- | --- |
| `page` | Current page number. |
| `is_valid` | `true` if the current page has results. |
| `data` | Array with the results of the current page. |
| `pages` | Array of Elements with `label` (page number) and `active` (if it is the current page). |
| `from` | Number of the first result in the page. |
| `to` | Number of the last result in the page. |
| `total_pages` | Total number of pages. |
| `previous_page` | Previous page number, or `null` on the first page. |
| `next_page` | Next page number, or `null` on the last page. |
| `results_per_page` | Number of results per page. |
| `total_results` | Total number of items in the array. |
| `range` | The pages range used. |

#### cssArray()
Builds a list of CSS classes based on conditions. The key is the class name and the value is a boolean expression. Items without a key are always added.

```html
<div class="{{ Util::cssArray(['card', 'active' => $isActive, 'disabled' => !$enabled]) }}"></div>
```

### Strings

#### startsWith() and endsWith()
Check if a string starts or ends with a substring. You can also pass an array of substrings, and the method returns `true` if any of them matches.

```php
Util::startsWith('https://example.com', ['http://', 'https://']); // true
Util::endsWith('photo.jpg', '.png'); // false
```

#### stringContains()
Checks if a string contains a substring.

```php
Util::stringContains('Hello World', 'World'); // true
```

#### replaceFirst() and replaceLast()
Replace the first or the last occurrence of a substring.

```php
Util::replaceFirst('a-b-c', '-', '+'); // a+b-c
Util::replaceLast('a-b-c', '-', '+'); // a-b+c
```

#### limitString()
Limits the number of characters of a string. If the string is longer than the limit, it is cut and the ending (third argument, defaults to `...`) is added.

```php
Util::limitString('The quick brown fox', 9); // The quick...
```

#### limitStringWords()
Limits the number of words of a string. If the string has more words than the limit, it is cut and the ending (third argument, defaults to `...`) is added.

```php
Util::limitStringWords('The quick brown fox', 2); // The quick...
Util::limitStringWords('The quick', 5); // The quick
```

#### maskString()
Replaces part of a string with a character. The arguments are the string, the mask character, the start index and the length. Leave the length empty to mask until the end. A negative index starts from the end of the string.

```php
Util::maskString('4111111111111111', '*', 0, 12); // ************1111
Util::maskString('john@example.com', '*', 1, 3); // j***@example.com
```

#### stripAccents()
Replaces accented characters with their non-accented versions.

```php
Util::stripAccents('Olá, você'); // Ola, voce
```

#### slug()
Converts a string into a URL slug. Accents are removed and invalid characters are deleted. You can set the separator (defaults to `-`) and, with the third argument, replace invalid characters with the separator instead of removing them.

```php
Util::slug('Hello World!'); // hello-world
Util::slug('Hello World', '_'); // hello_world
```

#### Case conversion
Convert a string into a naming convention.

```php
Util::kebabCase('helloWorld'); // hello-world
Util::snakeCase('helloWorld'); // hello_world
Util::camelCase('hello world'); // helloWorld
Util::pascalCase('hello world'); // HelloWorld
```

#### pluralize() and singularize()
Convert an English word into its plural or singular form, using simple rules.

```php
Util::pluralize('category'); // categories
Util::pluralize('box'); // boxes
Util::singularize('users'); // user
```

> [!NOTE]
> These methods only cover regular English words. Irregular words like `person` or `child` are not converted correctly. `pluralize()` also considers that words ending in `s` are already plural, so `bus` stays `bus`.

### JSON

#### isJson()
Checks if a value is a valid JSON string.

```php
Util::isJson('{"name":"John"}'); // true
Util::isJson('Hello'); // false
```

#### jsonEncode()
Converts a value into JSON. By default, unicode characters and slashes are not escaped. If the value has a `toJson()` method (like Elements, Collections and Models), it is used.

```php
Util::jsonEncode(['url' => 'https://example.com']); // {"url":"https://example.com"}
Util::jsonEncode($data, JSON_PRETTY_PRINT);
```

### Security and tokens

#### encryptString() and decryptString()
Encrypt and decrypt a string with AES-256-CBC and an HMAC signature, using the `APP_KEY` and `APP_TOKEN` of your application. Same as the `encrypt()` and `decrypt()` helpers. See [Encryption](docs/%%version%%/extra/encryption) to learn more.

```php
$encrypted = Util::encryptString('secret data');
$decrypted = Util::decryptString($encrypted); // secret data
```

#### csrfToken()
Returns the CSRF token of the current session, creating a new one if it does not exist. Same as the `csrf_token()` helper. See [CSRF & CORS](docs/%%version%%/forms-and-data/csrf-protection).

```php
$token = Util::csrfToken();
```

#### randomToken()
Generates a cryptographically secure random token in hexadecimal. The length defaults to `32` characters.

```php
Util::randomToken(); // 9f86d081884c7d659a2feaa0c55ad015
Util::randomToken(64);
```

#### uniqueToken()
Generates a cryptographically secure 32 characters token. Same as `randomToken(32)`.

```php
Util::uniqueToken();
```

#### uuid() and orderedUuid()
`uuid()` generates a random UUID (version 4). `orderedUuid()` generates a time-ordered UUID (version 7), which is good to use as a database primary key because it can be sorted by creation time.

```php
Util::uuid(); // 1b4e28ba-2fa1-4d2b-883f-0016d3cca427
Util::orderedUuid(); // 018f3a2c-5b1e-7a3d-9c4e-2f1a6b8d9e0f
```

#### randomString() and randomNumber()
Generate a random string or number with a given length, using a cryptographically secure generator. In `randomString()`, choose which characters to use: letters (default), numbers and special characters. In `randomNumber()`, set the second argument to `true` to get an integer instead of a string. Numbers never start with `0`.

```php
Util::randomString(8); // aKfBgcPh
Util::randomString(12, true, true, true);
Util::randomNumber(6); // 482915
```

### Files

#### getFiles()
Returns a list of files in a folder and all its subfolders that match a pattern, like the PHP `glob()` function.

```php
$files = Util::getFiles(storage_path('reports/*.pdf'));
```

#### sanitizeFilename()
Removes directory traversal sequences (like `../`) from a filename. Use it before opening a file with a name sent by the user.

```php
$name = Util::sanitizeFilename($this->get->file); // "../../.env" becomes ".env"
```

### Variables and classes

#### isEmpty()
Checks if a variable is empty. Unlike the PHP `empty()` function, `0`, `'0'` and `false` are **not** considered empty, while strings with only spaces are. Same as the `is_empty()` helper.

```php
Util::isEmpty(0); // false
Util::isEmpty('   '); // true
Util::isEmpty([]); // true
```

#### getSize()
Returns the size of a variable, based on its type:

- **Arrays and countable objects:** the number of items.
- **Numbers:** the number itself.
- **File paths:** the file size in kilobytes.
- **Strings:** the text length.
- **Other values:** `0`.

```php
Util::getSize([1, 2, 3]); // 3
Util::getSize('Hello'); // 5
```

#### classname()
Returns the name of a class without its namespace. You can pass a class name or an object.

```php
Util::classname(\Glowie\Models\Users::class); // Users
Util::classname($user); // Users
```

#### usesTrait()
Checks if a class (or one of its parents) uses a trait.

```php
Util::usesTrait($model, \Glowie\Core\Traits\ElementTrait::class); // true
```
