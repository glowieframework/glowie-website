# Request

[toc]

### Introduction
The `Glowie\Core\Http\Request` class gives you an object-oriented way to work with the current HTTP request: its data, headers, files, URL and method.

You can get the request instance in several ways:

```php
// In controllers and middlewares
$this->request;

// As the first argument of actions and middleware methods
public function store(Request $request) { }

// Anywhere, using the helper
request();
```

### Retrieving request data
The request instance works as an [Element](docs/%%version%%/forms-and-data/element) with the data of the **route parameters**, the **GET** parameters, the **POST** parameters and the **JSON body** merged into a single place. If the same key exists in more than one source, the latter wins (JSON over POST over GET over route parameters).

_Example_
```php
// The user sent the "name" field
$name = $this->request->name;
$name = $this->request->get('name');

// With a default value
$page = $this->request->get('page', 1);

// Nested data using dot notation
$city = $this->request->get('address.city');

// Gets all data as an array
$data = $this->request->toArray();

// Gets only some fields
$credentials = $this->request->toCollection()->only(['email', 'password'])->toArray();

// Checks if a field exists
if ($this->request->has('email')) {
    // ...
}
```

See [Retrieving data](docs/%%version%%/forms-and-data/retrieving-data) for more examples.

**Typed values**
To get a value already converted to a type, use:

```php
$active = $this->request->getBool('active'); // "1", "true", "on" and "yes" become true
$age = $this->request->getInt('age'); // integer, or false if invalid
$price = $this->request->getFloat('price'); // float, or false if invalid
```

**Data from a specific source**
To get data from a single source, use the methods below. Each one returns an Element.

```php
$this->request->fromGet(); // query string parameters
$this->request->fromPost(); // POST parameters
$this->request->fromRoute(); // route parameters
$this->request->fromServer(); // $_SERVER variables
$this->request->fromBody(); // raw body parsed as form data (useful for PUT requests)
```

**JSON body**
If the request body is a JSON string, get it with `getJson()`. Without parameters, it returns an Element with the whole JSON data.

```php
$data = $this->request->getJson();
$email = $this->request->getJson('user.email', 'default@example.com');
```

**Raw body**
To get the raw request body as a string, use `getBody()`.

**Old input**
Values flashed with the `withInputs()` [response](docs/%%version%%/basic-application-modules/response#flashing-data) method are available in the next request with `old()`:

```php
$name = $this->request->old('name', '');
```

### Retrieving uploaded files
To get the files sent in a field, use `getFile()` (first file) or `getFiles()` (array of files). They return `UploadedFile` instances, or `null` if no file was sent.

```php
$file = $this->request->getFile('avatar');
echo $file->original_name;
```

To validate and save uploaded files, see [File uploads](docs/%%version%%/extra/file-uploads).

### Retrieving request details
```php
$this->request->getURL(); // https://myapp.com/products?page=2
$this->request->getURI(); // products (relative to the application folder)
$this->request->getHostname(); // myapp.com
$this->request->getHostname(true); // https://myapp.com
$this->request->getQueryString(); // page=2
$this->request->getPort(); // 443
$this->request->getIPAddress(); // the client IP address
$this->request->getPreviousUrl(); // the previous URL
```

`getPreviousUrl()` uses the `Referer` header. If it is not present, it uses the last URL visited by the user, tracked in the session.

To check if the current URI matches a pattern, use `match()`. Use `*` as a wildcard. You can also pass an array of patterns.

```php
if ($this->request->match('admin/*')) {
    // ...
}
```

### Request method
To get the request HTTP method, use `getMethod()`. It returns the method in uppercase, like `GET` or `POST`.

There are also shortcuts to check the method:

```php
$this->request->isGet();
$this->request->isPost();
$this->request->isPut();
$this->request->isPatch();
$this->request->isDelete();
$this->request->isHead();
$this->request->isOptions();
```

HTML forms can only send GET and POST requests. To send a `PUT`, `PATCH`, `DELETE`, `HEAD` or `OPTIONS` request from a form, use the POST method with a hidden `_method` field. Glowie uses this field as the request method, so it will match your routes accordingly.

```html
<form method="post" action="{ route('posts-update', ['id' => $post->id]) }">
    <input type="hidden" name="_method" value="PUT">
    <!-- ... -->
</form>
```

### Working with request headers
```php
// Gets a header (case-insensitive), with an optional default value
$token = $this->request->getHeader('X-Api-Token', '');

// Checks if a header exists
$this->request->hasHeader('X-Api-Token');

// Gets all headers as a Collection
$headers = $this->request->getHeaders();

// Shortcuts
$this->request->getContentType();
$this->request->getUserAgent();
$this->request->getAccept();
```

### Checking request characteristics
| Method | Returns `true` if |
| --- | --- |
| `isAjax()` | The request has the `X-Requested-With: XMLHttpRequest` header. |
| `isJson()` | The request body is JSON. |
| `acceptsJson()` | The request is AJAX or accepts `application/json`. |
| `isSecure()` | The request was made through HTTPS. |
| `isLocal()` | The request comes from localhost. |
| `isMobile()` | The user agent is a mobile device. |

_Example_
```php
public function index()
{
    if ($this->request->acceptsJson()) {
        return response(['status' => true]);
    }

    return view('index');
}
```

### Validating request data
The request has methods to validate its own data. See [Data validation](docs/%%version%%/forms-and-data/data-validation).

```php
$isValid = $this->request->validate([
    'email' => ['required', 'email'],
    'password' => ['required', 'min_length:8']
]);

if (!$isValid) {
    $errors = $this->request->getValidator()->getErrors();
}
```

To check a CSRF token, use `checkCsrfToken($token)`. See [CSRF protection](docs/%%version%%/forms-and-data/csrf-protection).
