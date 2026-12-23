# CSRF & CORS

[toc]

### Introduction
**Cross-Site Request Forgery** (CSRF) is an attack where an untrusted website makes a request to your application on behalf of an authenticated user, exploiting their active session.

_Example:_ Your application has a route that changes the user's password, protected by an authentication middleware. If the user is logged in, a malicious website can send a request to this route from another source and change the password, since the session is already active.

Glowie has a built-in way to protect your application and ensure that requests really come from your own application.

### How it works
Glowie generates a unique random token for each user session. Every form or request that changes data must send this token, and the `ValidateCsrfToken` [middleware](docs/%%version%%/basic-application-modules/middlewares) checks it. A malicious website cannot know this token, so its requests are blocked with a **419 Page Expired** error.

The middleware also accepts requests whose `Sec-Fetch-Site` header is `same-origin` or `same-site`. Modern browsers send this header automatically, and other websites cannot fake it.

### Protecting forms
Include the token in your forms as a hidden field named `_token`. With [Skeltch](docs/%%version%%/extra/skeltch), use `{ csrf_field }`:

_Example_
**view**
```html
<form action="{ route('user-save') }" method="post">
    { csrf_field }

    <!-- your form fields ... -->
    <input type="password" name="password">
</form>
```

Without Skeltch, get the token with the `csrf_token()` helper (or `Util::csrfToken()`):

```html
<input type="hidden" name="_token" value="<?php echo csrf_token(); ?>">
```

Now, add the `ValidateCsrfToken` middleware to the route that processes this form. This middleware comes with every Glowie installation, in the `app/middlewares` folder.

_Example_
**Routes.php**
```php
use Glowie\Controllers\User;
use Glowie\Middlewares\ValidateCsrfToken;

Rails::addRoute('user/save', User::class, 'save', 'post')->middleware(ValidateCsrfToken::class);
```

When the route receives a request, the middleware compares the session token with the token received. If they match, the request continues. If not, it is blocked with a **419 Page Expired** error (or a JSON error, if the request expects JSON).

If your route has other middlewares, put `ValidateCsrfToken` first:

```php
use Glowie\Middlewares\Authenticate;
use Glowie\Middlewares\ValidateCsrfToken;

Rails::addProtectedRoute('user/save', [ValidateCsrfToken::class, Authenticate::class], User::class, 'save');
```

> [!TIP]
> The middleware only checks requests that can change data (POST, PUT, PATCH and DELETE). `GET`, `HEAD` and `OPTIONS` requests are always allowed, so you can apply it to a whole group of routes with `Rails::protected()`.

### Protecting AJAX requests
For AJAX requests, send the token in a header named `X-CSRF-TOKEN`. Store it in a `<meta>` tag in your layout:

```html
<meta name="csrf-token" content="{ csrf }">
```

Then read it with JavaScript and send it with your requests:

```js
const token = document.querySelector('meta[name="csrf-token"]').getAttribute('content');

fetch('/user/save', {
    method: 'POST',
    headers: {
        'X-CSRF-TOKEN': token,
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({ name: 'Glowie' })
});
```

If you are using jQuery, you can set up the header for all requests:

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

### Excluding URIs
Some routes must receive requests from other websites, like payment webhooks. To skip the CSRF check for them, add their URIs to the `$ignore` property of the middleware. Use `*` as a wildcard.

```php
class ValidateCsrfToken extends Middleware
{

    protected $ignore = [
        'webhooks/*'
    ];

    // ...
}
```

### Checking tokens manually
To validate a token yourself, use the `checkCsrfToken()` method of the request:

```php
if (!$this->request->checkCsrfToken($this->post->_token ?? '')) {
    abort(419);
}
```

### CORS
**Cross-Origin Resource Sharing** (CORS) defines which other websites can make requests to your application from a browser, like a frontend app hosted in another domain calling your API.

Glowie applies the CORS headers to every response automatically, based on the `cors` group of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'cors' => [
    'enabled' => true,
    'allowed_methods' => ['*'],
    'allowed_origins' => ['*'],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => 0,
    'allow_credentials' => true
],
```

| Setting | Header |
| --- | --- |
| `allowed_methods` | `Access-Control-Allow-Methods` |
| `allowed_origins` | `Access-Control-Allow-Origin` |
| `allowed_headers` | `Access-Control-Allow-Headers` |
| `exposed_headers` | `Access-Control-Expose-Headers` |
| `max_age` | `Access-Control-Max-Age` |
| `allow_credentials` | `Access-Control-Allow-Credentials` |

Browsers send a **preflight** `OPTIONS` request before some cross-origin requests. Glowie answers them automatically with a `204 No Content` response and the CORS headers, without reaching your routes. When there is a list of allowed origins, the request origin is checked against it.

> [!IMPORTANT]
> In production, replace the `*` wildcard in `allowed_origins` with the exact domains that can access your application, like `['https://app.example.com']`.

To disable the CORS headers, set `cors.enabled` to `false`.
