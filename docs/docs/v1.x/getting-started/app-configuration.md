# App configuration

[toc]

### Introduction
After installing Glowie, you should configure your application before starting. Glowie configuration is split into two layers:

- The **environment config** (`.env`), with settings and secrets that change from one environment to another.
- The **config file** (`app/config/Config.php`), with general settings shared between all environments.

### Environment config
In the root folder of your project there is a `.env` file. This is where the settings for the current environment are stored. Each environment (your machine, staging, production...) should have its own `.env` file, as some settings change from one to another.

If the file does not exist yet, copy `.env.example` to `.env`, or let [Firefly](docs/%%version%%/extra/cli) do it for you (it also generates the secret keys):

```plaintext
php firefly init
```

> [!IMPORTANT]
> This is the **only** file where you should store your application sensitive data, like database passwords and encryption keys. You should not commit this file to your application source control.

The file uses a simple `KEY=value` syntax. Lines starting with `#` are comments.

```plaintext
# Current environment name and URL
APP_ENV="development"
APP_URL="http://127.0.0.1"
APP_DEBUG=true
```

Values are parsed as follows:

- `true` and `false` become booleans, and `null` becomes `null`.
- Values wrapped in single or double quotes have the quotes removed.
- Anything else is returned as a string. Cast numbers when needed, like `(int) env('DB_PORT')`.

If a variable is already defined in the server environment (for example, set by Docker or your hosting panel), the server value takes precedence over the `.env` file.

#### Default environment variables

| Key | Description |
| --- | --- |
| `APP_ENV` | Current environment name. Use `development` locally to enable [dev plugins](docs/%%version%%/extra/plugins). |
| `APP_URL` | Your application URL. Used when generating URLs from the CLI. |
| `APP_DEBUG` | Shows detailed error pages when `true`. **Always** set it to `false` in production. |
| `APP_MAINTENANCE` | Puts the application under [maintenance mode](docs/%%version%%/extra/maintenance-mode). |
| `APP_KEY` / `APP_TOKEN` | Secret keys used by [encryption](docs/%%version%%/extra/encryption), sessions and authentication. |
| `MAINTENANCE_KEY` | Secret key to bypass the maintenance mode. |
| `DB_DRIVER` | Default database driver: `mysql`, `pgsql`, `sqlite` or `sqlsrv`. |
| `DB_HOST`, `DB_PORT` | Database server address and port. |
| `DB_USERNAME`, `DB_PASSWORD` | Database credentials. |
| `DB_DATABASE` | Database name. |

#### Retrieving environment variables
Anywhere in your application you can retrieve an environment variable using the `env()` helper, passing the key you want to retrieve. You can pass an optional default value as the second parameter, which is returned if the key does not exist.

_Example_
```php
$debug = env('APP_DEBUG', false);
```

The same can be done with the `Env` class, which is available globally (no `use` statement needed):

```php
$debug = Env::get('APP_DEBUG', false);

// Checks if a variable exists
if (Env::has('APP_KEY')) {
    // ...
}

// Checks if a variable does not exist
if (Env::missing('APP_KEY')) {
    // ...
}

// Sets a variable during runtime (it is not saved to the file)
Env::set('MY_VAR', 'value');
```

> [!TIP]
> Avoid calling `env()` directly in your controllers or models. Read environment variables inside your config file and use `config()` in your code instead. This keeps all settings in one place.

#### Encrypting the environment file
If you need to store your environment file in source control or share it safely, you can encrypt it. This creates an `.env.encrypted` file and prints the decryption key:

```plaintext
php firefly encrypt-env
```

You can also choose the key with `--key=YOUR_KEY`. To restore the `.env` file from the encrypted one, run:

```plaintext
php firefly decrypt-env --key=YOUR_KEY
```

> [!CAUTION]
> Store the decryption key safely. Without it, the encrypted file cannot be recovered.

### Config file
Your application general configuration file is stored in `app/config/Config.php`. These settings are shared between all environments.

The config file returns a multi-dimensional array. Each "group" of settings is another associative array, with the key being the setting name and the value the setting itself. Settings are retrieved using dot notation, like `session.lifetime`.

> [!WARNING]
> Sensitive data should never be stored directly in the config file. Read it from the environment config with `env()` instead.

#### Application

**app_name**
Your application name. It is also used as a prefix for some internal session keys.

**env**
Current environment name, read from `APP_ENV`. When it is `development`, the `dev_plugins` are loaded.

#### Maintenance

**maintenance.enabled**
Enables the application [maintenance mode](docs/%%version%%/extra/maintenance-mode).

**maintenance.bypass_key**
Secret key to bypass the maintenance mode and access the application during downtime.

#### Skeltch

**skeltch.enabled**
Enables the [Skeltch](docs/%%version%%/extra/skeltch) templating engine to compile your application views.

**skeltch.cache**
Enables compiled views caching. This is highly recommended in a production environment.

**skeltch.path**
Path where the compiled views are stored.

#### Error reporting

**error_reporting.level**
The PHP error reporting level. By default it is `E_ALL` when `APP_DEBUG` is `true`, and `0` otherwise. When it is `0`, a generic error page is shown instead of the error details.

**error_reporting.logging**
Enables or disables error logging.

**error_reporting.path**
Folder where the error log files are stored. One file is created per day, named like `2025-01-31.log`.

**error_reporting.ignore_deprecations**
Ignores PHP deprecation warnings.

See [Error handling](docs/%%version%%/extra/error-handling) for more information.

#### Session

**session.name**
Name of the session cookie.

**session.lifetime**
Maximum amount of time (in seconds) to keep unused session files.

**session.gc_cleaning**
Number of requests after which the garbage collector runs and deletes expired session files.

**session.path**
Path where the session files are stored.

> [!CAUTION]
> The session path must not be publicly accessible, since it contains sensitive data from your users.

**session.secure**
Only sends the session cookie through secure connections (HTTPS).

**session.restrict**
Prevents client-side scripts (like JavaScript) from reading the session cookie (`HttpOnly`).

**session.same_site**
When `true`, the session cookie uses `SameSite=Strict`. When `false`, `SameSite=Lax` is used.

#### Cookies

**cookies.secure**
Only sends cookies through secure connections (HTTPS).

**cookies.restrict**
Prevents client-side scripts (like JavaScript) from reading the cookies (`HttpOnly`).

#### Secret keys

**secret.app_key**
Key used by the encryption functions. Generated by `php firefly generate-keys`.

**secret.app_token**
Token used by the encryption functions, along with the app key.

> [!WARNING]
> Changing these keys invalidates all encrypted data, including encrypted cookies, sessions and user logins.

#### Database

**database**
The database connections available for your application. Each connection name is a key, and its settings are an associative array. The `default` connection is used when no connection name is given.

- **driver** - Database driver: `mysql`, `pgsql`, `sqlite` or `sqlsrv`.
- **host** - Database server hostname.
- **username** - Username to connect to the database.
- **password** - Password to authenticate the user.
- **db** - Database name.
- **port** - Database server port.
- **charset** - Connection charset.
- **strict** - Enables MySQL strict mode (MySQL only).
- **path** - Database file location (SQLite only).
- **options** - Array of extra [PDO options](https://php.net/manual/en/pdo.setattribute.php).

_Example_
```php
'database' => [
    'default' => [
        'driver' => env('DB_DRIVER', 'mysql'),
        'host' => env('DB_HOST', '127.0.0.1'),
        'username' => env('DB_USERNAME', 'root'),
        'password' => env('DB_PASSWORD', ''),
        'db' => env('DB_DATABASE', 'glowie'),
        'port' => (int) env('DB_PORT', 3306),
        'charset' => 'utf8mb4',
        'strict' => false,
        'options' => []
    ],

    'sqlite' => [
        'driver' => 'sqlite',
        'path' => storage_path('database.sqlite'),
        'options' => []
    ]
]
```

See [Databases](docs/%%version%%/forms-and-data/databases) for more information.

#### Authentication

**auth**
The authentication guards. Each guard name is a key with the following settings:

- **model** - Classname of the users model.
- **user_field** - Name of the field used as the username (like `email`).
- **password_field** - Name of the field with the password hash.

See [Authentication](docs/%%version%%/extra/authentication).

#### Migrations

**migrations.table**
Name of the table used to track the applied database migrations. See [Migrations](docs/%%version%%/extra/migrations).

#### Queue

**queue.connection**
Database connection used by the queue.

**queue.table**
Name of the queue jobs table.

**queue.max_attempts**
Maximum number of attempts to run a failed job.

**queue.keep_log**
Time (in seconds) to keep successful jobs in the queue table.

See [Queues](docs/%%version%%/extra/queues).

#### Cache

**cache.driver**
Cache driver, `file` or `database`.

**cache.table**
Name of the cache table.

**cache.path**
Location of the cache file (`file` driver only).

**cache.connection**
Database connection name (`database` driver only).

See [Cache](docs/%%version%%/extra/cache).

#### CORS

**cors.enabled**
Enables the Cross-Origin Resource Sharing (CORS) headers.

**cors.allowed_methods**
Array of allowed methods. Use `*` for all.

**cors.allowed_origins**
Array of allowed origins. Use `*` for all.

**cors.allowed_headers**
Array of allowed headers. Use `*` for all.

**cors.exposed_headers**
Array of headers exposed to the browser.

**cors.max_age**
Preflight request cache time, in seconds.

**cors.allow_credentials**
Allows credentials (like cookies) to be exposed.

See [CSRF & CORS](docs/%%version%%/forms-and-data/csrf-protection).

#### Plugins

**plugins**
Array of classnames of your application plugins.

**dev_plugins**
Array of classnames of plugins that are loaded only when `env` is `development`, like the [Debugger](docs/%%version%%/plugins/debugger).

See [Plugins](docs/%%version%%/extra/plugins).

#### Sandbox

**sandbox.alias**
Array of class aliases available in the Firefly Sandbox REPL. See [CLI](docs/%%version%%/extra/cli).

#### Other settings

**other.url**
Your application URL. Since there is no request in the CLI, this URL is used to generate links from commands, jobs and scheduled tasks.

**other.language**
Default language used in [internationalization](docs/%%version%%/extra/internationalization).

**other.timezone**
Default timezone used by PHP date functions. Must be a valid [PHP timezone](https://php.net/manual/en/timezones.php).

**other.default_redirect_code**
Default HTTP status code used in redirects. Defaults to `302 Found`.

### Custom configuration
If you want to work with additional settings, add a new key to the configuration array.

_Example_
```php
'payments' => [
    'gateway' => 'stripe',
    'api_key' => env('PAYMENTS_API_KEY')
]
```

To retrieve a setting anywhere in your application, use the `config()` helper with dot notation. You can pass an optional default value as the second parameter.

_Example_
```php
$gateway = config('payments.gateway'); // returns "stripe"
$currency = config('payments.currency', 'USD'); // returns "USD"
```

The `Config` class is also available globally:

```php
$gateway = Config::get('payments.gateway');

// Checks if a setting exists
$exists = Config::has('payments.gateway');

// Checks if a setting does not exist
$missing = Config::missing('payments.currency');

// Sets a setting during runtime (it is not saved to the file)
Config::set('payments.currency', 'EUR');
```

### Splitting the config file
Any other `.php` file inside `app/config` (except `Routes.php`) is also loaded and merged into the configuration. The file must return an array.

_Example: app/config/Payments.php_
```php
<?php

return [
    'payments' => [
        'gateway' => 'stripe',
        'api_key' => env('PAYMENTS_API_KEY')
    ]
];
```

> [!NOTE]
> Extra files are merged by their top-level keys. If an extra file has a key that also exists in `Config.php` (like `database`), the whole group is **replaced**, not merged.
