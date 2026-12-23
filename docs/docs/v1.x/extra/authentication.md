# Authentication

[toc]

### Introduction
Glowie has built-in tools to authenticate the users of your application:

- The **Authenticator** handles session-based authentication, for traditional web applications.
- The **Authorizator** handles token-based authentication with [JSON Web Tokens](https://jwt.io) (JWT), for APIs, mobile apps and SPAs.

Both of them check the user credentials against a [model](docs/%%version%%/forms-and-data/models), and passwords are verified with PHP `password_verify()`.

### Configuration
Authentication is configured in the `auth` group of your [App configuration](docs/%%version%%/getting-started/app-configuration). Each key is a **guard**: a set of settings that tells Glowie where to find your users.

```php
'auth' => [

    'default' => [
        'model' => \Glowie\Models\Users::class,
        'user_field' => 'email',
        'password_field' => 'password'
    ],

    'admin' => [
        'model' => \Glowie\Models\Admins::class,
        'user_field' => 'username',
        'password_field' => 'password'
    ],

],
```

| Setting | Description |
| --- | --- |
| `model` | Classname of the model with the users. |
| `user_field` | Column used as the login (like `email` or `username`). |
| `password_field` | Column with the password hash. |

The `default` guard is used when no guard name is given.

### Preparing the users table
A new Glowie project already comes with a `Users` model and migrations to create and populate the `users` table. To create the table, run:

```plaintext
php firefly migrate
```

Passwords must be stored as hashes created by `password_hash()`. The `Users` model already does it for you with the `password` [mutator](docs/%%version%%/forms-and-data/models#mutators):

```php
use Glowie\Models\Users;

Users::make()->create([
    'name' => 'Glowie',
    'email' => 'contact@example.com',
    'password' => 'secret' // hashed automatically
]);
```

> [!IMPORTANT]
> The password column must be retrieved by the model. If you use the `$_fields` property to hide columns, do not remove the password field from it, or create a separate guard model.

### Session authentication
Use the `auth()` helper to get an Authenticator instance. Pass a guard name to use another guard.

```php
$auth = auth();
$auth = auth('admin');
```

You can also create the instance with `new Glowie\Core\Tools\Authenticator('admin')` or `Authenticator::make('admin')`.

#### Logging in
Use `login()` with the user login and password. It returns `true` on success or `false` on failure. On success, the user ID is stored encrypted in the [session](docs/%%version%%/forms-and-data/session), and the session ID is regenerated.

```php
public function login()
{
    $auth = auth();

    if ($auth->login($this->post->email, $this->post->password)) {
        return to_route('dashboard');
    }

    return back()->withInputs(['email'])->withError('Invalid credentials.');
}
```

**Extra conditions**
The third parameter adds conditions to the user query. Pass an associative array, or a function that receives the model, the user login and the password (by reference):

```php
// Only active users can log in
$auth->login($email, $password, ['active' => true]);

$auth->login($email, $password, function ($model, $user, $password) {
    $model->where('banned', false)->whereNotNull('email_verified_at');
});
```

**Login errors**
After a failed login, `getError()` tells what went wrong:

```php
use Glowie\Core\Tools\Authenticator;

$auth = auth();

if (!$auth->login($email, $password)) {
    switch ($auth->getError()) {
        case Authenticator::ERR_EMPTY_DATA:
            // Login or password are empty
            break;
        case Authenticator::ERR_NO_USER:
            // User not found
            break;
        case Authenticator::ERR_WRONG_PASSWORD:
            // Wrong password
            break;
    }
}
```

> [!NOTE]
> Keep the instance in a variable to read the error, since each call to `auth()` returns a new instance.

> [!TIP]
> For security reasons, show the same message to the user for "user not found" and "wrong password".

**Logging in for a single request**
`loginOnce()` checks the credentials and authenticates the user only for the current request, without storing anything in the session.

**HTTP Basic authentication**
`loginBasic()` reads the credentials from the `Authorization: Basic` header. `getBasic()` returns them as an Element with `user` and `password`, or `null`.

```php
if (!auth()->loginBasic([], true)) {
    response()->setHeader('WWW-Authenticate', 'Basic realm="Restricted"');
    abort(401);
}
```

#### Remember me
By default, the user stays logged in until the browser is closed. To keep them logged in for longer, call `remember()` after the login, with the duration in seconds:

```php
use Glowie\Core\Http\Cookies;

if ($auth->login($email, $password)) {
    if ($this->post->remember) $auth->remember(Cookies::EXPIRES_DAY * 30);
    return to_route('dashboard');
}
```

#### Retrieving the logged user
```php
// Checks if there is a logged user
if (auth()->check()) {
    // ...
}

// Gets the user model instance, or null
$user = auth()->getUser();
echo $user->name;

// Gets the user primary key, or null
$id = auth()->getUserId();

// Reloads the user data from the database
auth()->refresh();
```

In [Skeltch](docs/%%version%%/extra/skeltch) views:

```html
{ auth }
    Hello, {{ auth()->getUser()->name }}!
{ /auth }

{ guest }
    <a href="{ route('login') }">Login</a>
{ /guest }
```

#### Logging out
`logout()` removes the user from the session and regenerates the session ID:

```php
public function logout()
{
    auth()->logout();
    return to_route('home');
}
```

#### Logging in as another user
`impersonate()` logs in a user by their login, **without** checking the password. Use it for "log in as" features in admin panels, or after a social login. `impersonateOnce()` does it only for the current request.

```php
auth()->impersonate('customer@example.com');
```

> [!CAUTION]
> Never call `impersonate()` with data sent by users without checking their permissions first.

#### Protecting routes
Use the `Authenticate` [middleware](docs/%%version%%/basic-application-modules/middlewares), which comes with every Glowie installation. If the user is not logged in, it returns a **401 Unauthorized** error (or a JSON error).

```php
use Glowie\Middlewares\Authenticate;

Rails::addProtectedRoute('dashboard', Authenticate::class, Dashboard::class, 'index');

Rails::protected(Authenticate::class, function () {
    Rails::addRoute('profile', Users::class, 'profile');
    Rails::addRoute('orders', Orders::class, 'index');
});
```

To redirect guests to the login page instead, change the `fail()` method of the middleware:

```php
public function fail()
{
    return to_route('login');
}
```

To protect routes with another guard, change the `AUTH_GUARD` constant of the middleware, or create a copy of it.

### API authentication
For APIs, use the `auth_token()` helper to get an Authorizator instance. It works with JSON Web Tokens signed with your application key, so nothing is stored on the server.

```php
$auth = auth_token();
$auth = auth_token('admin');
```

#### Generating tokens
`login()` checks the credentials and returns a JWT token on success, or `false` on failure. The fourth parameter is the token lifetime in seconds (one day by default). Use `null` for a token that never expires.

```php
use Glowie\Core\Tools\Authorizator;

public function login()
{
    $auth = auth_token();
    $token = $auth->login($this->request->email, $this->request->password, [], Authorizator::EXPIRES_HOUR * 12);

    if (!$token) {
        return response(['status' => false, 'error' => 'Invalid credentials'], 401);
    }

    return response(['status' => true, 'token' => $token]);
}
```

The conditions parameter and `getError()` work like in the Authenticator. There is also the `Authorizator::ERR_INVALID_TOKEN` error.

#### Authorizing requests
Clients send the token in the `Authorization: Bearer` header. Use `authorize()` with the token, or `authorizeBearer()` to read it from the header:

```php
$auth = auth_token();

if ($auth->authorizeBearer()) {
    $user = $auth->getUser();
}
```

`getBearer()` returns the token from the header, and `getToken()` returns it from a request parameter (named `token` by default).

The `AuthenticateApi` middleware, which comes with every Glowie installation, does all of this for you:

```php
use Glowie\Middlewares\AuthenticateApi;

Rails::protected(AuthenticateApi::class, function () {
    Rails::addRoute('api/profile', Api::class, 'profile');
});
```

Inside the protected routes, get the user with `auth_token()->getUser()`.

#### Renewing tokens
`renew()` validates a token and returns a new one, with a new expiration time:

```php
$newToken = auth_token()->renew($oldToken, Authorizator::EXPIRES_DAY);
```

#### Other methods
```php
$auth->check(); // checks if a user was authorized in this request
$auth->getUserId(); // the user primary key
$auth->refresh(); // reloads the user data
$auth->logout(); // forgets the user in this request
```

> [!NOTE]
> JWT tokens cannot be revoked before they expire, since nothing is stored on the server. Use short expiration times and `renew()`.

#### Custom JWT tokens
You can also use the Authorizator to create and read your own JWT tokens:

```php
$auth = auth_token();

// Creates a token with a payload, expiration, custom headers and algorithm (HS256, HS384 or HS512)
$token = $auth->generateJwt(['order_id' => 10], Authorizator::EXPIRES_HOUR, ['purpose' => 'download'], 'HS256');

// Validates the signature, expiration and custom headers
$isValid = $auth->validateJwt($token, ['purpose' => 'download']);

// Decodes the payload into an Element (null if invalid)
$payload = $auth->decodeJwt($token, true, ['purpose' => 'download']);
echo $payload->order_id;

// Gets the token headers
$headers = $auth->getJwtHeaders($token);
```

### Switching between session and token
`toAuthorizator()` makes the user logged in the session available in the Authorizator, and `toAuthenticator()` logs the user authorized by a token into the session.

```php
// User logged by session can now be used by APIs in this request
auth()->toAuthorizator();

// User authorized by token is now logged in the session
auth_token()->toAuthenticator();
```
