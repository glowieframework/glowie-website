# Session

[toc]

### Introduction
HTTP is a stateless protocol: each request knows nothing about the previous ones. Sessions store information about the user across multiple requests, like the logged user, a shopping cart or messages to show in the next page.

Glowie uses the native PHP sessions, with secure settings applied automatically. Session data is stored in files on the server, and only the session ID is sent to the browser in a cookie.

### Session configuration
The session settings are in the `session` group of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'session' => [
    'name' => 'app_session',
    'lifetime' => 120,
    'gc_cleaning' => 50,
    'path' => storage_path('session'),
    'secure' => false,
    'restrict' => true,
    'same_site' => true
],
```

> [!IMPORTANT]
> The session path must exist and be writable by the web server user.

To delete all session files, use `php firefly clear-session`. This logs out all your users.

### Accessing the session
In controllers and middlewares, use `$this->session`. Anywhere else, use the `session()` helper. Both return the same `Glowie\Core\Http\Session` instance.

```php
$this->session->set('name', 'Glowie');
session()->set('name', 'Glowie');
```

### Storing session data
To store data in the session, use `set()`. The first parameter is the key, and the second is the value. Values can be of any serializable type.

_Example_
```php
$this->session->set('name', 'Glowie');

// Dot notation creates nested arrays
$this->session->set('cart.items', [1, 2, 3]);

// Sets many values at once
$this->session->set(['name' => 'Glowie', 'theme' => 'dark']);
```

Magic properties also work: `$this->session->name = 'Glowie';`.

### Retrieving session data
To retrieve data, use `get()`. The second parameter is an optional default value.

_Example_
```php
$name = $this->session->get('name');
$items = $this->session->get('cart.items', []);
$name = $this->session->name;
```

### Checking for session data
```php
$this->session->has('name'); // true if the key exists
$this->session->missing('name'); // true if the key does not exist
isset($this->session->name);
```

### Removing session data
```php
// Removes a key
$this->session->remove('name');

// Removes many keys
$this->session->remove(['name', 'cart.items']);

// Keeps only some keys
$this->session->only(['user_id']);

// Removes all session data
$this->session->flush();
```

### Flash data
Sometimes you need to store data to use it only once, usually in the next request, like a success message after saving a form. This is called **flash data**.

To store flash data, use `setFlash()`. To retrieve it, use `getFlash()`, with an optional default value. As soon as the data is retrieved, it is deleted from the session.

_Example_
```php
$this->session->setFlash('message', 'Profile updated!');

// In the next request
$message = $this->session->getFlash('message'); // "Profile updated!"
$message = $this->session->getFlash('message'); // null, already deleted
```

You can also flash data directly in a response, using `withFlash()`, `withMessage()`, `withError()` and `withInputs()`. See [Response](docs/%%version%%/basic-application-modules/response#flashing-data).

```php
return back()->withMessage('Profile updated!');
```

### Encrypted data
To store sensitive values encrypted with your application keys, use `setEncrypted()` and `getEncrypted()`. Only strings can be encrypted.

```php
$this->session->setEncrypted('api_token', $token);
$token = $this->session->getEncrypted('api_token');
```

### Session ID
```php
$id = $this->session->getId();

// Generates a new session ID, keeping the data
$newId = $this->session->regenerateId();
```

> [!TIP]
> Regenerate the session ID whenever the user privileges change, like after login, to prevent session fixation attacks. The [Authenticator](docs/%%version%%/extra/authentication) already does this for you.

### Persisting the session
By default, the session cookie expires when the browser is closed. To keep the session alive for longer (like a "remember me" option), use `persist()`, passing the expiration time in seconds. You can use the `Cookies` constants.

```php
use Glowie\Core\Http\Cookies;

$this->session->persist(Cookies::EXPIRES_DAY * 30);
```

To remove the persistent cookie and clear the session, use `flushPersistent()`.

> [!NOTE]
> The session files are still deleted by the garbage collector after `session.lifetime` seconds without use. Increase this setting if you persist sessions for long periods.

### Converting session data
```php
$array = $this->session->toArray();
$collection = $this->session->toCollection();
$json = $this->session->toJson();
```
