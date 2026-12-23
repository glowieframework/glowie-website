# Retrieving data

[toc]

### Introduction
Every request to your application can carry data: query string parameters, form fields, JSON bodies, route parameters and files. This page shows the most common ways to read them. For all the request features, see [Request](docs/%%version%%/basic-application-modules/request).

### Data properties
In a controller or middleware, there are three main properties to retrieve request data:

- `$this->get` - parameters sent in the query string (GET).
- `$this->post` - parameters sent in the request body (POST).
- `$this->params` - parameters from dynamic route segments (see [Routes](docs/%%version%%/basic-application-modules/routes#route-parameters)).

All of them are [Elements](docs/%%version%%/forms-and-data/element), so you can use all the Element methods with them.

_Example 1_
**view**
```html
<form method="post" action="{ route('login') }">
    { csrf_field }
    <input type="text" name="user" value="glowie">
    <input type="password" name="password" value="123">
    <button type="submit">Login</button>
</form>
```

**controller**
```php
public function login()
{
    $user = $this->post->user; // "glowie"
    $password = $this->post->password; // "123"
}
```

_Example 2_
```php
// The user typed myapp.com/search?query=products&page=1
$query = $this->get->query; // "products"
$page = $this->get->page; // "1"
```

### Default values and checks
Since these properties are Elements, you can get default values or check if a field exists:

```php
// The user typed myapp.com/search?query=products
$page = $this->get->get('page', 1); // 1, the default value
$isSearching = $this->get->has('query'); // true
```

### Retrieving from any source
The `Request` instance merges the route parameters, GET parameters, POST parameters and JSON body. Use it when you don't care where the data comes from:

```php
$name = $this->request->get('name');
$name = request()->get('name');
$items = request()->get('items', []);
$active = request()->getBool('active');
```

### Arrays and nested data
Form fields with brackets become arrays. Use dot notation to get nested values:

```html
<input name="address[city]">
<input name="tags[]">
<input name="tags[]">
```

```php
$city = $this->request->get('address.city');
$tags = $this->request->get('tags', []);
```

### JSON requests
When the request body is JSON (like requests sent by `fetch()` or mobile apps), its data is merged into the request and also available through `getJson()`:

```php
// Body: {"user": {"name": "Glowie"}}
$name = $this->request->get('user.name');
$name = $this->request->getJson('user.name');
```

### Uploaded files
Files are not part of the request data. Use `getFile()` or `getFiles()`:

```php
$avatar = $this->request->getFile('avatar');
```

See [File uploads](docs/%%version%%/extra/file-uploads) to validate and save them.

### Old input
When a form fails validation, it is a good practice to fill it again with the data the user sent. Flash the inputs with `withInputs()` and read them with `old()`:

```php
public function store()
{
    if (!$this->request->validate(['email' => ['required', 'email']])) {
        return back()->withInputs()->withError('Invalid email.');
    }
}
```

```html
<input type="email" name="email" value="{ old('email') }">
```
