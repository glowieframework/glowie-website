# Encryption

[toc]

### Introduction
Glowie can encrypt and decrypt strings using the **AES-256-CBC** cipher, through PHP's OpenSSL extension. Each value is encrypted with a random initialization vector and signed with an HMAC, so the same input gives a different result every time, and changed or corrupted values are rejected. Use it to store sensitive data, like API tokens or personal information, in a form that cannot be read without your application keys.

### Configuration
Encryption uses two secret values from your `.env` file: `APP_KEY` and `APP_TOKEN`. They are created when you run `php firefly init`. To generate new values, use:

```plaintext
php firefly generate-keys
```

> [!CAUTION]
> Never share or commit your `.env` file. If you change `APP_KEY` or `APP_TOKEN`, all the data encrypted with the old values (including encrypted cookies, session values and user logins) cannot be decrypted anymore.

### Encrypting and decrypting
Use the `encrypt()` and `decrypt()` helpers. `encrypt()` returns the encrypted string, and `decrypt()` returns the original string. Both return `false` if the operation fails. `decrypt()` also returns `false` if the value was changed or the wrong keys were used.

```php
$encrypted = encrypt('my secret data');

$data = decrypt($encrypted); // my secret data
```

The same methods are available in the [Util](docs/%%version%%/extra/util) class, as `Util::encryptString()` and `Util::decryptString()`.

#### Custom token
By default, the `APP_TOKEN` is used. You can use a different token as the third argument, to encrypt some data with its own secret. The same token must be used to decrypt it.

```php
$encrypted = encrypt($data, 'sha256', 'my-custom-token');
$data = decrypt($encrypted, 'sha256', 'my-custom-token');
```

The second argument is the hashing algorithm used to create the encryption and signature keys from your secrets (defaults to `sha256`). It must be one of the algorithms listed by PHP's `hash_hmac_algos()` function, and must also be the same to decrypt.

> [!WARNING]
> An `Exception` is thrown if the hashing algorithm is invalid or if `APP_KEY` or `APP_TOKEN` are not set.

### Encryption in other features
Many features of Glowie have built-in encryption:

| Feature | How to use |
| --- | --- |
| [Session](docs/%%version%%/forms-and-data/session) | `$this->session->setEncrypted('key', $value)` and `getEncrypted('key')`. |
| [Cookies](docs/%%version%%/forms-and-data/cookies) | `cookies()->setEncrypted('key', $value)` and `getEncrypted('key')`. |
| [Models](docs/%%version%%/forms-and-data/models) | The `encrypted` mutator encrypts a field when saving, and the `encrypted` cast decrypts it when reading. |
| [Environment](docs/%%version%%/getting-started/app-configuration) | `php firefly encrypt-env` creates an encrypted copy of your `.env` file. |

_Example: encrypted model field_
```php
class Users extends Model
{
    protected $_mutators = [
        'api_token' => 'encrypted'
    ];

    protected $_casts = [
        'api_token' => 'encrypted'
    ];
}
```

### Hashing passwords
Encryption is reversible: anyone with your keys can decrypt the data. **Passwords must never be encrypted.** Use a one-way hash instead, with PHP's `password_hash()` and `password_verify()` functions, or the `password` mutator of [Models](docs/%%version%%/forms-and-data/models).

```php
$hash = password_hash($password, PASSWORD_DEFAULT);

if (password_verify($password, $hash)) {
    // Password is correct
}
```

The [Authentication](docs/%%version%%/extra/authentication) tools already check passwords hashed this way.

> [!NOTE]
> Since the same value gives a different result each time it is encrypted, you cannot search the database for an encrypted value (like `where('token', encrypt($token))`). Store a hash of the value in another column if you need to search it.

#### Upgrading from older versions
Values start with the `g1:` prefix. Values encrypted by older Glowie versions (without the prefix) can still be decrypted, and are encrypted in the new format the next time they are saved.
