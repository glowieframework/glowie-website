# Helpers

[toc]

### Introduction
Glowie has a set of global helper functions to make common tasks faster. You can use them anywhere in your application: controllers, models, middlewares, views and commands, without importing anything.

```php
public function index()
{
    $name = request('name', 'Guest');
    return view('home', ['name' => $name]);
}
```

> [!TIP]
> Many helpers are shortcuts to methods of the [Util](docs/%%version%%/extra/util) class and other core classes. Check their pages for all the details.

### Configuration and paths

#### config()
Gets a value from your [app configuration](docs/%%version%%/getting-started/app-configuration). Accepts dot notation keys and a default value.

```php
$name = config('app_name');
$driver = config('database.default.driver', 'mysql');
```

#### env()
Gets a variable from your `.env` file, with an optional default value.

```php
$debug = env('APP_DEBUG', false);
```

#### app_path(), config_path(), public_path() and storage_path()
Return the full path of a folder in the file system, with an optional path appended.

| Helper | Folder |
| --- | --- |
| `app_path()` | `app` |
| `config_path()` | `app/config` |
| `public_path()` | `app/public` |
| `storage_path()` | `app/storage` |

```php
$file = storage_path('reports/2024.pdf');
$logo = public_path('assets/images/logo.png');
```

#### is_cli()
Returns `true` if the application is running in the command line.

```php
if (is_cli()) {
    // ...
}
```

#### app()
Gets or sets a shared state in the application container. Use it to share data between different parts of your application during the same request.

```php
// Sets a value
app('tenant', $tenant);

// Gets the value (returns null if not set)
$tenant = app('tenant');
```

### Debugging and logging

#### dd()
Dumps one or more variables and stops the script. See [Util::dump()](docs/%%version%%/extra/util).

```php
dd($user, $request);
```

#### logger()
Writes a message or an exception to the application error log, in the `app/storage/logs` folder. Nothing is written if logging is disabled in your app configuration. See [Error handling](docs/%%version%%/extra/error-handling).

```php
logger('Payment gateway is not responding.');

try {
    // ...
} catch (Exception $e) {
    logger($e);
}
```

### Translations and encryption

#### \_\_()
Gets a translated string from your [language files](docs/%%version%%/extra/internationalization). Accepts parameters to replace in the string, a language name and a default value.

```php
echo __('messages.welcome');
echo __('messages.hello', ['name' => 'John']);
echo __('messages.hello', ['name' => 'John'], 'pt-br');
echo __('messages.unknown', [], null, 'Default text');
```

#### encrypt() and decrypt()
Encrypt and decrypt a string with your application secret keys. See [Encryption](docs/%%version%%/extra/encryption).

```php
$encrypted = encrypt('secret data');
$data = decrypt($encrypted);
```

### URLs

#### url()
Returns the absolute URL of your application, with an optional path appended.

```php
url(); // https://example.com/
url('about'); // https://example.com/about
```

#### route()
Returns the URL of a named route. See [Generating URLs](docs/%%version%%/basic-application-modules/routes).

```php
route('products', ['id' => 10]);
```

#### asset()
Returns the URL of a file inside `app/public/assets`, with a version token to avoid browser cache problems.

```html
<link rel="stylesheet" href="{{ asset('css/style.css') }}">
```

### Requests and responses

#### request()
Without arguments, returns the current [Request](docs/%%version%%/basic-application-modules/request) instance. With a key, returns a value from the request data (route parameters, GET, POST and JSON body), with an optional default value.

```php
$email = request('email');
$page = request('page', 1);
$ip = request()->getIPAddress();
```

#### old()
Gets an input value sent in the previous request, when it was flashed with `withInputs()`. Useful to fill a form again after a validation error.

```html
<input type="text" name="name" value="{{ old('name') }}">
```

#### response()
Without arguments, returns the current [Response](docs/%%version%%/basic-application-modules/response) instance. With a body, sends it as the response. Arrays and objects are sent as JSON. You can also set the status code and the content type (defaults to `text/plain`).

```php
return response('Hello World');
return response(['status' => 'ok'], 201);
return response('<h1>Hi</h1>', 200, 'text/html');
return response()->setHeader('X-Custom', 'value');
```

#### redirect()
Redirects to a relative or full URL. You can pass the status code as the second argument.

```php
return redirect('login');
return redirect('https://example.com', 301);
```

#### to_route()
Redirects to a named route, with optional parameters and status code.

```php
return to_route('products', ['id' => 10]);
```

#### back()
Redirects to the previous URL. If it is not available, redirects to the fallback URL (defaults to the app root).

```php
return back();
return back(null, route('home'));
```

#### abort()
Stops the request and throws an HTTP exception with a status code and an optional message. The error is handled by your Error controller. See [Error handling](docs/%%version%%/extra/error-handling).

```php
abort(404);
abort(403, 'You are not allowed here.');
```

#### view() and layout()
Render a [view](docs/%%version%%/basic-application-modules/views) or a [layout](docs/%%version%%/basic-application-modules/layouts) using the current controller. They are the same as `$this->renderView()` and `$this->renderLayout()`.

```php
return view('products/list', ['products' => $products]);
return layout('default', 'products/list', ['products' => $products]);
```

### Session, cookies and security

#### session()
Without arguments, returns a new [Session](docs/%%version%%/forms-and-data/session) instance. With a key, returns a value from the session, with an optional default value.

```php
$userId = session('user_id');
session()->set('theme', 'dark');
```

#### cookies()
Without arguments, returns a new [Cookies](docs/%%version%%/forms-and-data/cookies) instance. With a key, returns a value from the cookies, with an optional default value.

```php
$theme = cookies('theme', 'light');
cookies()->set('theme', 'dark');
```

#### csrf_token()
Returns the CSRF token of the current session. See [CSRF & CORS](docs/%%version%%/forms-and-data/csrf-protection).

```html
<meta name="csrf-token" content="{{ csrf_token() }}">
```

#### auth() and auth_token()
Return a new [Authenticator](docs/%%version%%/extra/authentication) (session based) or Authorizator (token based) instance. You can pass the guard name (defaults to `default`).

```php
if (auth()->check()) {
    $user = auth()->getUser();
}

$token = auth_token('api')->login($email, $password);
```

### Data and services

#### db()
Creates a new [Query Builder](docs/%%version%%/forms-and-data/query-builder) instance. You can pass the database connection name (defaults to `default`).

```php
$users = db()->table('users')->where('active', true)->fetchAll();
$logs = db('logs')->table('access')->fetchAll();
```

#### cache()
Without arguments, returns a new [Cache](docs/%%version%%/extra/cache) instance. With a key, returns a value from the cache, with an optional default value.

```php
$total = cache('total_users', 0);
cache()->set('total_users', 150, 3600);
```

#### collect()
Creates a new [Collection](docs/%%version%%/extra/collections) from an array. Set the second argument to `true` to convert nested arrays into Collections too.

```php
$numbers = collect([1, 2, 3])->map(fn($n) => $n * 2);
```

#### element()
Creates a new [Element](docs/%%version%%/forms-and-data/element) from an associative array. Set the second argument to `true` to convert nested arrays into Elements too.

```php
$user = element(['name' => 'John', 'email' => 'john@example.com']);
echo $user->name;
```

#### validator()
Creates a new [Validator](docs/%%version%%/forms-and-data/data-validation) instance.

```php
$valid = validator()->validate($email, ['required', 'email']);
```

#### uploader()
Creates a new [Uploader](docs/%%version%%/extra/file-uploads) instance. You can pass the target directory, relative to `app/public` (defaults to `uploads`).

```php
$file = uploader('uploads/avatars')->uploadSingle('avatar');
```

#### http()
Creates a new [HTTP client](docs/%%version%%/extra/http-requests) instance, with optional custom headers.

```php
$response = http(['Accept' => 'application/json'])->get('https://api.example.com/users');
```

#### dispatch()
Adds a job to the [queue](docs/%%version%%/extra/queues). The arguments are the job class name, the data, the queue name (defaults to `default`) and an optional delay in seconds or a `DateTime`.

```php
use Glowie\Jobs\SendMail;

dispatch(SendMail::class, ['email' => 'john@example.com', 'subject' => 'Hi', 'message' => 'Hello!']);
dispatch(SendMail::class, $data, 'emails', 60);
```

### Dates

#### now() and today()
`now()` returns a `DateTime` with the current date and time. `today()` returns a `DateTime` with the current date at midnight.

```php
echo now()->format('Y-m-d H:i:s');
echo today()->modify('+1 day')->format('Y-m-d');
```

### Flow control

#### is_empty() and filled()
`is_empty()` checks if a variable is empty, and `filled()` checks if it is not. Unlike the PHP `empty()` function, `0`, `'0'` and `false` are not empty, while strings with only spaces are.

```php
is_empty(0); // false
is_empty('  '); // true
filled($request->name); // true if a name was sent
```

#### retry()
Runs a function until it succeeds or the number of attempts is reached. The third argument is the delay between each try, in milliseconds.

```php
$data = retry(3, fn() => http()->get('https://api.example.com/status'), 200);
```

#### when() and unless()
`when()` returns a value only when the condition is `true`, and `unless()` only when it is `false`. Otherwise, they return `null`. If the value is a function (strings are never called), it is called with the condition and its result is returned.

```php
$discount = when($user->isPremium, 10);
$message = unless($cart->isEmpty, fn() => 'You have items in your cart.');
```

#### rescue()
Runs a function and returns its result. If an exception is thrown, returns the default value instead. You can also pass a function to handle the exception, and its result is returned.

```php
$rate = rescue(fn() => $api->getExchangeRate(), 1.0);

$rate = rescue(fn() => $api->getExchangeRate(), null, function ($e) {
    logger($e);
    return 1.0;
});
```
