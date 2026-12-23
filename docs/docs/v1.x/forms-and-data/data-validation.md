# Data validation

[toc]

### Introduction
Glowie has a powerful `Validator` class to validate forms and any other data. You can validate request data directly in controllers, or create a validator instance to validate anything you need.

### Quick start
The fastest way to validate the request data is the `validate()` method of a controller. Pass an associative array with the field names as keys and an array of rules as values. If the validation fails, a **400 Bad Request** error is thrown.

```php
public function store()
{
    $this->validate([
        'name' => ['required', 'string', 'max_length:100'],
        'email' => ['required', 'email', 'unique:users,email'],
        'age' => ['nullable', 'integer', 'min:18']
    ]);

    // The data is valid, continue...
}
```

If you prefer to handle the failure yourself, use the `validate()` method of the request, which returns `true` or `false`:

```php
public function store()
{
    $isValid = $this->request->validate([
        'email' => ['required', 'email'],
        'password' => ['required', 'min_length:8']
    ]);

    if (!$isValid) {
        $errors = $this->request->getValidator()->getErrors();
        return back()->withInputs()->withFlash('errors', $errors->toArray());
    }
}
```

> [!NOTE]
> Rules are always given as an array, like `['required', 'email']`. A single rule can also be given as a string, like `'required'`.

The same `validate()` method is available in [Elements](docs/%%version%%/forms-and-data/element), [Sessions](docs/%%version%%/forms-and-data/session), [Cookies](docs/%%version%%/forms-and-data/cookies), [Collections](docs/%%version%%/extra/collections) and [Models](docs/%%version%%/forms-and-data/models).

### Creating a validator
To validate any data, create a new instance of `Glowie\Core\Tools\Validator` or use the `validator()` helper:

```php
use Glowie\Core\Tools\Validator;

$validator = new Validator();
$validator = Validator::make();
$validator = validator();
```

### Validating a single item
To validate a single value, use `validate()`. Pass the value as the first parameter and the rules as the second.

The third parameter is the `bail` option. If `true` (default), the validation stops at the first failed rule. If `false`, all rules are checked and all failures are returned.

This method returns `true` if the value is valid or `false` if not.

_Example_
```php
$isValid = $validator->validate('myemail@example.com', ['required', 'string', 'email']); // true
```

### Validating multiple items
To validate many values with the same rules, use `validateMultiple()`. Pass an array of values as the first parameter and the rules as the second.

The third parameter is the `bail` option, described above. The fourth parameter is the `bailAll` option: if `true` (default), the validation stops at the first item that fails. If `false`, all items are validated.

_Example_
```php
$isValid = $validator->validateMultiple(['myemail@example.com', 'test'], ['required', 'email']); // false
```

### Validating form fields
To validate many fields with specific rules for each one, use `validateFields()`. Pass an associative array (or an Element) with the data as the first parameter, and an associative array with the rules of each field as the second.

The third and fourth parameters are the `bail` and `bailAll` options. In this method, `bailAll` stops the validation at the first **field** that fails. Set it to `false` to get the errors of all fields, which is usually what you want in forms.

The fifth parameter is an array of custom error messages (see [Error messages](#error-messages)).

_Example_
```php
$data = [
    'name' => 'Glowie',
    'address' => ''
];

$rules = [
    'name' => ['required', 'string'],
    'address' => ['required']
];

$isValid = $validator->validateFields($data, $rules); // false
```

### Validating arrays
To validate items inside arrays, use dot notation in the field name. Use `*` to validate every item of an array.

```php
$data = [
    'tags' => ['php', 'glowie', ''],
    'items' => [
        ['name' => 'Keyboard', 'quantity' => 1],
        ['name' => '', 'quantity' => 0]
    ]
];

$isValid = $validator->validateFields($data, [
    'tags.*' => ['required', 'alpha'],
    'items.*.name' => ['required'],
    'items.*.quantity' => ['integer', 'min:1']
], true, false);
```

Errors are stored using the full path of each item, like `items.1.name`, and also using the wildcard field name.

### Retrieving validation errors
After a validation, get the failures with `getErrors()`. It returns a [Collection](docs/%%version%%/extra/collections) with the field names as keys and arrays of failed rule names as values.

_Example_
```php
$data = [
    'name' => 'Glowie',
    'email' => ''
];

$rules = [
    'name' => ['required'],
    'email' => ['required', 'email']
];

$validator->validateFields($data, $rules, false, false);

$errors = $validator->getErrors()->toArray();
// ['email' => ['required', 'email']]

$emailErrors = $validator->getErrors()->get('email', []);
// ['required', 'email']
```

To check for errors, use `hasErrors()`. Without parameters it checks if there is any error. You can pass a field name and, optionally, a rule name:

```php
$validator->hasErrors(); // true
$validator->hasErrors('email'); // true
$validator->hasErrors('email', 'required'); // true
$validator->hasErrors('name'); // false
```

### Error messages
To get human-readable error messages, use `getMessages()`. It returns a Collection with a list of messages for each field. You can pass a language name to get the messages in a specific language.

```php
$messages = $validator->getMessages();

// All messages of all fields, as a Collection
$messages->all();

// Messages of a single field, as a Collection
$messages->get('email');
```

Messages are read from your [language files](docs/%%version%%/extra/internationalization), in the `validation` group, using the rule name as the key. Use `:field` in the message to print the field name. If there is no message for a rule, a default message in English is used, like `The email field failed the email validation rule.`

_Example: app/languages/en.php_
```php
return [
    'validation' => [
        'required' => 'The :field field is required.',
        'email' => 'The :field field must be a valid email address.',
        'min_length' => 'The :field field is too short.',
        'unique' => 'This :field is already in use.'
    ]
];
```

You can also give custom messages for specific fields and rules in the last parameter of `validateFields()` (or of the `validate()` methods of controllers, requests and Elements), using `field.rule` as the key:

```php
$validator->validateFields($data, $rules, true, false, [
    'email.required' => 'Please tell us your email.',
    'email.unique' => 'This email is already registered.'
]);
```

### Available rules
Rules with parameters use a colon after the rule name, like `min:8`. When a rule receives many parameters, separate them with commas, like `between:1,10`.

#### Presence

**required**
The value must not be `null` or empty. Empty strings (after trimming) and empty arrays fail.

**nullable**
If the value is `null` or empty, the remaining rules are skipped. Also available as `optional` and `sometimes`.

```php
'phone' => ['nullable', 'regex:/^[0-9]{10,11}$/']
```

**required_with**`:field1,field2`
The value is required only if **any** of the other fields is present and not empty.

**required_with_all**`:field1,field2`
The value is required only if **all** of the other fields are present and not empty.

**required_without**`:field1,field2`
The value is required only if **any** of the other fields is missing or empty.

**required_without_all**`:field1,field2`
The value is required only if **all** of the other fields are missing or empty.

#### Size

**min**`:value`
The value size must be equal to or bigger than the given value. For numbers, the value itself is checked. For strings, the length. For arrays, the number of items. For file paths, the file size in kilobytes.

**max**`:value`
The value size must be equal to or less than the given value (sizes are checked like in `min`).

**size**`:value`
The value size must be exactly the given value.

**between**`:min,max`
The value size must be between the two given values.

**min_length**`:value`
The string length must be equal to or bigger than the given value.

**max_length**`:value`
The string length must be equal to or less than the given value.

**length**`:value`
The string length must be exactly the given value.

**between_length**`:min,max`
The string length must be between the two given values.

#### Format

**email**
The value must be a valid email address.

**url**
The value must be a valid URL.

**ip**
The value must be a valid IP address.

**mac_address**
The value must be a valid MAC address.

**uuid**
The value must be a valid UUID.

**alpha**
The value must contain only letters (`a-z`, `A-Z`).

**alpha_numeric**
The value must contain only letters and numbers.

**alpha_dash**
The value must contain only letters, numbers, dashes and underscores.

**regex**`:pattern`
The value must match a regular expression, like `regex:/^[A-Z]{3}$/`.

**json**
The value must be a valid JSON string.

**starts_with**`:value`
The string must start with the given value.

**ends_with**`:value`
The string must end with the given value.

#### Types

**string**
The value must be a string.

**numeric**
The value must be a number or a numeric string.

**numeric_strict**
The value must be an `int` or `float` (numeric strings fail).

**integer**
The value must be an integer or an integer string.

**integer_strict**
The value must be an `int`.

**float**
The value must be a number or a numeric string.

**float_strict**
The value must be a `float`.

**boolean**
The value must be a boolean-like value (`true`, `false`, `1`, `0`, `"yes"`, `"no"`, `"on"`, `"off"`).

**boolean_strict**
The value must be a `bool`.

**true**
The value must be a truthy value (`true`, `1`, `"yes"`, `"on"`). Useful for "accept the terms" checkboxes.

**false**
The value must be a falsy value (`false`, `0`, `"no"`, `"off"`).

**array**
The value must be an array.

**indexed**
The value must be an indexed (non-associative) array.

**assoc**
The value must be an associative array.

**object**
The value must be an object.

#### Dates

**date**
The value must be a valid date string.

**before**`:date`
The date must be before the given date, like `before:2030-01-01` or `before:tomorrow`.

**after**`:date`
The date must be after the given date, like `after:today`.

#### Values

**in**`:value1,value2`
The value must be one of the given values.

**in_strict**`:value1,value2`
Same as `in`, using strict comparison.

**not_in**`:value1,value2`
The value must not be one of the given values.

**not_in_strict**`:value1,value2`
Same as `not_in`, using strict comparison.

**value**`:value`
The value must be equal to the given value.

**value_strict**`:value`
Same as `value`, using strict comparison.

**not**`:value`
The value must not be equal to the given value.

**not_strict**`:value`
Same as `not`, using strict comparison.

**empty**
The value must be empty.

#### Field comparison

**same**`:field`
The value must be equal to the value of another field. Useful for password confirmation.

```php
'password_confirmation' => ['required', 'same:password']
```

**same_strict**`:field`
Same as `same`, using strict comparison.

**different**`:field`
The value must be different from the value of another field.

**different_strict**`:field`
Same as `different`, using strict comparison.

#### Database

**exists**`:table,column`
The value must exist in a database table column. If the column is omitted, `id` is used.

**unique**`:table,column`
The value must **not** exist in a database table column. If the column is omitted, `id` is used.

Both rules accept a connection name before the table (`exists:external.users,email`) or a model classname (`unique:Glowie\Models\Users,email`). When using a model, its primary key is used if the column is omitted.

```php
'email' => ['required', 'email', 'unique:users,email'],
'category_id' => ['required', 'exists:categories']
```

#### Files and paths

**file**
The value must be the path of an existing file.

**not_file**
The value must not be the path of an existing file.

**directory**
The value must be the path of an existing directory.

**not_directory**
The value must not be the path of an existing directory.

**writable**
The path must be a writable file or directory.

**upload**
The value must be a file uploaded through HTTP POST (its temporary path).

**mime**`:type1,type2`
The file must match one of the given MIME types. You can use wildcards, like `mime:image/*`.

**not_mime**`:type1,type2`
The file must not match any of the given MIME types.

> [!TIP]
> To validate uploaded files, the [Uploader](docs/%%version%%/extra/file-uploads) is usually a better choice, since it already checks extensions, MIME types and sizes.

### Custom rules
You can create your own rules with `Validator::setCustomRule()`. The rule is available in all validator instances.

The first parameter is the rule name, and the second is a function that receives the value and the rule parameters (as a string, or `null`), and returns `true` if the value is valid.

_Example_
```php
use Glowie\Core\Tools\Validator;

Validator::setCustomRule('even', function ($value) {
    return $value % 2 == 0;
});

Validator::setCustomRule('divisible', function ($value, $params) {
    return $value % (int)$params == 0;
});

$validator->validate(8, ['even']); // true
$validator->validate(9, ['divisible:3']); // true
```

Use the rule name directly, or with the `custom:` prefix (`custom:even`). Parameters are only passed when the rule name is used directly. Rule names are not case-sensitive. Register your custom rules in a [plugin](docs/%%version%%/extra/plugins) or in the `init()` method of your `BaseController`.

#### Static methods as rules
You can also use a static method of any class as a rule, with the `Class::method` syntax. The method receives the value and the parameters, like custom rules.

```php
namespace App\Rules;

class Documents
{
    public static function cpf($value, $params = null)
    {
        // ...
        return true;
    }
}
```

```php
$validator->validate($cpf, ['required', 'App\Rules\Documents::cpf']);
```

#### Functions as rules
For a one-time check, pass a function directly in the rules array. It receives the value and must return `false` if the value is invalid. The error is reported with the `callable` rule name.

```php
$validator->validate($username, [
    'required',
    fn($value) => !in_array($value, ['admin', 'root'])
]);
```
