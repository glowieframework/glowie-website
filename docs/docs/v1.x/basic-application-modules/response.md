# Response

[toc]

### Introduction
The `Glowie\Core\Http\Response` class handles what your application sends back to the user: the status code, headers, body and redirects.

You can get the response instance in controllers and middlewares with `$this->response`, or anywhere with the `response()` helper. Most methods return the instance itself, so they can be chained.

```php
$this->response
    ->setStatusCode(Response::HTTP_CREATED)
    ->setHeader('X-Custom', 'value')
    ->setJson(['status' => true]);
```

### The response helper
The quickest way to send a response is the `response()` helper. It receives the body, the status code and the content type. Arrays and objects are automatically converted to JSON.

```php
use Glowie\Core\Http\Response;

// Plain text
return response('Hello world!');

// HTML
return response('<h1>Hello world!</h1>', Response::HTTP_OK, Response::CONTENT_HTML);

// JSON
return response(['status' => true, 'data' => $users]);

// JSON with a status code
return response(['status' => false, 'error' => 'Not found'], Response::HTTP_NOT_FOUND);
```

Without parameters, `response()` returns the response instance.

### Setting the status code
To set the response HTTP status code, use `setStatusCode()`. You can use the `HTTP_*` constants of the `Response` class.

```php
use Glowie\Core\Http\Response;

$this->response->setStatusCode(Response::HTTP_NOT_FOUND);
```

Available constants:

| Constant | Code | Constant | Code |
| --- | --- | --- | --- |
| `HTTP_OK` | 200 | `HTTP_METHOD_NOT_ALLOWED` | 405 |
| `HTTP_CREATED` | 201 | `HTTP_NOT_ACCEPTABLE` | 406 |
| `HTTP_ACCEPTED` | 202 | `HTTP_REQUEST_TIMEOUT` | 408 |
| `HTTP_NO_CONTENT` | 204 | `HTTP_CONFLICT` | 409 |
| `HTTP_PARTIAL_CONTENT` | 206 | `HTTP_GONE` | 410 |
| `HTTP_MOVED_PERMANENTLY` | 301 | `HTTP_CONTENT_TOO_LARGE` | 413 |
| `HTTP_FOUND` | 302 | `HTTP_PAGE_EXPIRED` | 419 |
| `HTTP_SEE_OTHER` | 303 | `HTTP_UNPROCESSABLE_ENTITY` | 422 |
| `HTTP_NOT_MODIFIED` | 304 | `HTTP_TOO_MANY_REQUESTS` | 429 |
| `HTTP_TEMPORARY_REDIRECT` | 307 | `HTTP_REQUEST_HEADER_FIELDS_TOO_LARGE` | 431 |
| `HTTP_PERMANENT_REDIRECT` | 308 | `HTTP_UNAVAILABLE_FOR_LEGAL_REASONS` | 451 |
| `HTTP_BAD_REQUEST` | 400 | `HTTP_INTERNAL_SERVER_ERROR` | 500 |
| `HTTP_UNAUTHORIZED` | 401 | `HTTP_NOT_IMPLEMENTED` | 501 |
| `HTTP_FORBIDDEN` | 403 | `HTTP_BAD_GATEWAY` | 502 |
| `HTTP_NOT_FOUND` | 404 | `HTTP_SERVICE_UNAVAILABLE` | 503 |
| | | `HTTP_GATEWAY_TIMEOUT` | 504 |

There are also shortcuts for common status codes:

```php
$this->response->success(); // 200
$this->response->created(); // 201
$this->response->badRequest(); // 400
$this->response->unauthorized(); // 401
$this->response->deny(); // 403
$this->response->notFound(); // 404
$this->response->expired(); // 419
$this->response->rateLimit(); // 429
$this->response->fail(); // 500
```

To get the current status code, use `getStatusCode()`.

> [!TIP]
> Setting the status code only changes the response code. To stop the request and show your [error page](docs/%%version%%/extra/error-handling), use `abort(404)` instead.

### Setting the response body
Setting the body **replaces** any content already printed in the current request.

```php
use Glowie\Core\Http\Response;

// Plain text (default) or any other content type
$this->response->setBody('Hello world!');
$this->response->setBody('<h1>Hello</h1>', Response::CONTENT_HTML);

// JSON (arrays, Elements, Collections and other objects)
$this->response->setJson(['status' => true]);

// XML, with an optional root element name
$this->response->setXML(['user' => ['name' => 'Glowie']], 'response');

// Sends a file, detecting its content type
$this->response->setFile(storage_path('reports/report.pdf'));
```

Content type constants: `CONTENT_HTML`, `CONTENT_PLAIN`, `CONTENT_JSON`, `CONTENT_XML` and `CONTENT_BINARY`.

### File downloads
To force the browser to download the file instead of displaying it, set the download filename before sending it:

```php
return $this->response
    ->setDownload('report.pdf')
    ->setFile(storage_path('reports/2025.pdf'));
```

### Setting the response headers
```php
// Sets a header (replaces it if it already exists)
$this->response->setHeader('X-Custom-Header', 'value');

// Appends a value to a header without replacing it
$this->response->appendHeader('Set-Cookie', 'name=value');

// Arrays become comma-separated values
$this->response->setHeader('Allow', ['GET', 'POST']);

// Gets all the headers set so far, as a Collection
$headers = $this->response->getHeaders();
```

Shortcuts:

```php
$this->response->setContentType('application/pdf');
$this->response->setAuthorization('username', 'password'); // Basic authorization
$this->response->setBearer($token); // Bearer authorization
$this->response->disableCache(); // Cache-Control: no-store
```

### Redirecting
To redirect the user to another URL, use `redirect()`. The second parameter is the status code, which defaults to the `other.default_redirect_code` setting (`302 Found`).

```php
use Glowie\Core\Http\Response;

return $this->response->redirect('https://glowie.gabrielsilva.dev.br');
return $this->response->redirect(url('login'), Response::HTTP_MOVED_PERMANENTLY);
```

Other redirect methods:

```php
// Redirects to a path relative to the application base URL
return $this->response->redirectBase('dashboard');

// Redirects to a named route
return $this->response->redirectRoute('products-show', ['id' => 10]);

// Redirects back to the previous page, with an optional fallback URL
return $this->response->redirectBack();
```

And their helpers:

```php
return redirect(url('login'));
return to_route('products-show', ['id' => 10]);
return back();
```

> [!IMPORTANT]
> A redirect does not stop the execution of your code. Always `return` right after a redirect.

### Flashing data
You can attach [flash data](docs/%%version%%/forms-and-data/session#flash-data) to a response, usually before a redirect. Flash data is stored in the session and removed as soon as it is read.

```php
// Flashes any key
return back()->withFlash('status', 'pending');

// Flashes a "message" key
return to_route('posts-index')->withMessage('Post created!');

// Flashes an "error" key
return back()->withError('Invalid credentials.');

// Flashes the request data (or only some fields), so the form can be filled again
return back()->withInputs(['name', 'email'])->withError('Please check the form.');
```

In the next request, read them from the session, or use `old()` for the inputs:

```php
$message = session()->getFlash('message');
$name = request()->old('name');
```

```html
{% $message = session()->getFlash('message') %}
{ if($message) }
    <div class="alert">{{ $message }}</div>
{ /if }

<input name="name" value="{ old('name') }">
```

### CORS
Cross-Origin Resource Sharing headers are applied automatically to every response, based on the `cors` group of your [App configuration](docs/%%version%%/getting-started/app-configuration). Preflight `OPTIONS` requests receive a `204 No Content` response right away. See [CSRF & CORS](docs/%%version%%/forms-and-data/csrf-protection#cors).
