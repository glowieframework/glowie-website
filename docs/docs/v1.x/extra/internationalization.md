# Internationalization

[toc]

### Introduction
Glowie has a simple, yet powerful, way to build multi-language applications. Your texts are stored in language files, one for each language, and retrieved by a key. Translations are handled by the `Babel` class, which is available globally.

### Creating a language file
Language files are stored in the `app/languages` folder. Create a PHP file named after the language, like `en.php` or `pt-br.php`.

From [Firefly](docs/%%version%%/extra/cli) CLI you can use the following command to create a new language file:

```plaintext
php firefly create-language --name=pt-br
```

The file must return an associative array with your strings. You can group them in nested arrays.

_Example: app/languages/en.php_
```php
<?php

return [

    'welcome' => 'Welcome to my app!',

    'menu' => [
        'home' => 'Home',
        'about' => 'About us'
    ],

    'greeting' => 'Hello, :name! You have :count new messages.'

];
```

_Example: app/languages/pt-br.php_
```php
<?php

return [

    'welcome' => 'Bem-vindo ao meu app!',

    'menu' => [
        'home' => 'Início',
        'about' => 'Sobre nós'
    ],

    'greeting' => 'Olá, :name! Você tem :count novas mensagens.'

];
```

### Default language
The default language is set in the `other.language` setting of your [App configuration](docs/%%version%%/getting-started/app-configuration). It must match the name of a language file.

```php
'other' => [
    'language' => 'en',
    // ...
]
```

### Retrieving strings
Use the `__()` helper with the string key. Nested keys use dot notation.

```php
echo __('welcome'); // Welcome to my app!
echo __('menu.home'); // Home
```

In [Skeltch](docs/%%version%%/extra/skeltch) views, use `{ translate('menu.home') }` or `{{ __('menu.home') }}`.

You can also use `Babel::get()`, which receives the same parameters.

If the key does not exist, an empty string is returned. Pass a default value as the fourth parameter to change it:

```php
echo __('missing.key', [], null, 'Default text');
```

### Parameters
Strings can have placeholders starting with a colon, like `:name`. Pass the values as an associative array in the second parameter:

```php
echo __('greeting', ['name' => 'Glowie', 'count' => 3]);
// Hello, Glowie! You have 3 new messages.
```

To print a literal placeholder without replacing it, escape it with a backslash, like `\:name`.

### Changing the language
To get a string in a specific language, pass the language name as the third parameter:

```php
echo __('welcome', [], 'pt-br'); // Bem-vindo ao meu app!
```

To change the language for the rest of the request, use `Babel::setActiveLanguage()`. To get the current language, use `Babel::getActiveLanguage()`.

```php
Babel::setActiveLanguage('pt-br');
echo __('welcome'); // Bem-vindo ao meu app!

echo Babel::getActiveLanguage(); // pt-br
```

The active language is not saved between requests. A common approach is to store the user preference in the [session](docs/%%version%%/forms-and-data/session) or a [cookie](docs/%%version%%/forms-and-data/cookies), and set it in a [middleware](docs/%%version%%/basic-application-modules/middlewares) or in the `init()` method of your `BaseController`:

```php
public function init()
{
    $language = cookies()->get('language', config('other.language'));
    Babel::setActiveLanguage($language);
}
```

### Framework messages
Some framework features also read strings from your language files:

- The `errors` group is used by the default [error pages](docs/%%version%%/extra/error-handling#translating-the-default-error-pages) and the built-in middlewares.
- The `validation` group is used by the [validation messages](docs/%%version%%/forms-and-data/data-validation#error-messages).
