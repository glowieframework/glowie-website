# Cookies

[toc]

### Introduction
Cookies are small pieces of data stored in the user's browser and sent back to your application on every request. Use them to remember preferences, like the theme or the language, between visits.

> [!WARNING]
> Users can read and change cookies. Never store sensitive data in plain cookies. Use [encrypted cookies](#encrypted-cookies) or the [session](docs/%%version%%/forms-and-data/session) instead.

### Cookies configuration
The cookie settings are in the `cookies` group of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'cookies' => [
    'secure' => false, // only send cookies through HTTPS
    'restrict' => true // prevent JavaScript from reading cookies (HttpOnly)
],
```

### Accessing cookies
Use the `cookies()` helper, or create an instance of `Glowie\Core\Http\Cookies`:

```php
use Glowie\Core\Http\Cookies;

$cookies = cookies();
$cookies = Cookies::make();
```

### Storing cookies
To store a cookie, use `set()`. The first parameter is the cookie name, the second is its value, and the third is the expiration time in seconds (one day by default).

```php
use Glowie\Core\Http\Cookies;

cookies()->set('theme', 'dark');
cookies()->set('theme', 'dark', Cookies::EXPIRES_DAY * 365);

// Sets many cookies at once
cookies()->set(['theme' => 'dark', 'language' => 'en']);
```

Available constants: `Cookies::EXPIRES_MINUTE`, `Cookies::EXPIRES_HOUR`, `Cookies::EXPIRES_DAY` and `Cookies::EXPIRES_NEVER`. Cookies set with `Cookies::EXPIRES_NEVER` (or `null`) are kept for 5 years.

Cookies are available to the whole application (path `/`).

### Retrieving cookies
To retrieve a cookie, use `get()`, with an optional default value:

```php
$theme = cookies()->get('theme', 'light');
$theme = cookies()->theme;
```

### Checking for cookies
```php
cookies()->has('theme');
cookies()->missing('theme');
```

### Removing cookies
```php
// Removes a cookie
cookies()->remove('theme');

// Removes many cookies
cookies()->remove(['theme', 'language']);

// Removes all cookies
cookies()->flush();
```

### Encrypted cookies
To store a value encrypted with your application secret keys, use `setEncrypted()` and `getEncrypted()`. The user can still see the cookie, but cannot read its value.

```php
cookies()->setEncrypted('user_preferences', json_encode($preferences));
$preferences = json_decode(cookies()->getEncrypted('user_preferences', '{}'), true);
```

See [Encryption](docs/%%version%%/extra/encryption) for more information.

### Converting cookies
```php
$array = cookies()->toArray();
$collection = cookies()->toCollection();
$json = cookies()->toJson();
```

Cookies can also be validated with `validate()`, like any [Element](docs/%%version%%/forms-and-data/data-validation).
