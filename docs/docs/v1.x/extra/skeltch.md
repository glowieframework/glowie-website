# Skeltch

[toc]

### Introduction
Skeltch is the templating engine of Glowie views. With Skeltch you reduce the amount of PHP code in your views and make them a lot prettier and easier to understand.

Skeltch compiles your views into plain PHP code, so there is no performance loss after the first compilation.

```html
<h1>{{ $this->title }}</h1>

{ if($this->user) }
    <p>Welcome back, {{ $this->user->name }}!</p>
{ else }
    <a href="{ route('login') }">Login</a>
{ /if }

<ul>
    { foreach($this->posts as $post) }
        <li>{{ $post->title }}</li>
    { /foreach }
</ul>
```

### Enabling Skeltch
Skeltch is enabled by default. Its settings are in the `skeltch` group of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'skeltch' => [
    'enabled' => true,
    'cache' => true,
    'path' => storage_path('cache')
],
```

If you set `enabled` to `false`, your views are rendered as plain PHP files.

### Caching and performance
If `cache` is enabled, Skeltch only compiles a view when it has not been compiled yet or when the view file is changed. The compiled views are stored in the `path` folder (`app/storage/cache` by default), which must be writable.

We highly recommend leaving caching on in production, since it boosts your application performance significantly. If you disable it, views are compiled on every request.

To clear the compiled views, use:

```plaintext
php firefly clear-cache
```

### Syntax overview
All Skeltch tags are written between **one pair of curly braces**, like `{ if($condition) }`. Spaces inside the braces are optional, so `{if($condition)}` also works.

Echoes are the exception and use **two pairs** of curly braces, like `{{ $this->name }}`.

### Displaying data
To display a variable or the result of any PHP expression, put it between two pairs of curly braces.

_Example_
**controller**
```php
$this->renderView('index', ['name' => 'Glowie']);
```

**index view**
```html
<h2>Hello, {{ $this->name }}</h2>
<!-- Prints "Hello, Glowie" -->

<p>{{ strtoupper($this->name) }}</p>
<p>{{ Util::getVersion() }}</p>
```

This is a shortcut to `echo`, so any expression that returns a printable value can be used.

The content is escaped with `htmlspecialchars()` to prevent XSS attacks. If you need to print raw HTML, use two exclamation marks after and before the braces.

_Example_
```html
<div>{{!! $this->post->html_content !!}}</div>
```

> [!CAUTION]
> Never print untrusted user content with the raw syntax. It can expose your application to XSS attacks.

### Bypassing Skeltch compilation
Some frontend frameworks (like Vue or Alpine) also use curly braces, which may conflict with Skeltch. To prevent an expression from being compiled, put an `@` before it.

_Example_
```html
Hello, @{{ name }}
```

Skeltch removes the `@` symbol, and the rest of the expression is left untouched for your frontend framework.

### Conditionals
Conditionals are written like this:

```html
{ if($condition) }
    <!-- Your code here -->
{ elseif($otherCondition) }
    <!-- Your code here -->
{ else }
    <!-- Your code here -->
{ /if }
```

You can use any valid PHP expression between the parentheses. `{ else if() }` is also accepted.

### Checkers
There are shortcuts for checking variables:

```html
{ isset($this->name) }
    <!-- The variable is set -->
{ /isset }

{ notset($this->name) }
    <!-- The variable is not set -->
{ /notset }

{ empty($this->items) }
    <!-- The variable is not set or is empty -->
{ /empty }

{ notempty($this->items) }
    <!-- The variable is set and not empty -->
{ /notempty }
```

You can combine checkers with `{ else }` and `{ elseif() }`:

```html
{ empty($this->name) }
    <b>Your name is empty!</b>
{ elseif($this->name == 'Gabriel') }
    <b>You have a beautiful name, huh?</b>
{ else }
    <b>Hello, {{ $this->name }}</b>
{ /empty }
```

### Authentication checks
To show content only to logged users or only to guests, use `auth` and `guest`. You can pass an [authentication guard](docs/%%version%%/extra/authentication) name.

```html
{ auth }
    <a href="{ route('logout') }">Logout</a>
{ /auth }

{ guest }
    <a href="{ route('login') }">Login</a>
{ /guest }

{ auth('admin') }
    <a href="{ route('admin') }">Admin panel</a>
{ /auth }
```

### Environment checks
To render content only in a specific environment (the `env` config, read from `APP_ENV`), use `env`:

```html
{ env('production') }
    <script src="analytics.js"></script>
{ /env }
```

### Language checks
To render content only when a specific language is active, use `lang`:

```html
{ lang('pt-br') }
    <p>Conteúdo em português</p>
{ /lang }
```

### Session checks
To render content only if a [session](docs/%%version%%/forms-and-data/session) key exists, use `session`. Inside it, the value is available in the `$value` variable.

```html
{ session('message') }
    <div class="alert">{{ $value }}</div>
{ /session }
```

### Loops
Use any of the following loops:

```html
{ for($i = 0; $i < 10; $i++) }
    <!-- Your code here -->
{ /for }

{ foreach($this->items as $key => $value) }
    <!-- Your code here -->
{ /foreach }

{ while($condition) }
    <!-- Your code here -->
{ /while }

{ switch($this->status) }
    { case('active') }
        <span>Active</span>
        { break }
    { default }
        <span>Unknown</span>
{ /switch }
```

You can use any valid PHP iteration logic between the parentheses.

You can also use the `{ break }` and `{ continue }` statements. `{ break 2 }` breaks two levels.

```html
{ foreach($this->users as $user) }
    { if($user->banned) }
        { continue }
    { /if }
    <p>{{ $user->name }}</p>
{ /foreach }
```

### The loop variable
Inside a `foreach` loop, a `$loop` variable is available with information about the current iteration:

| Property | Description |
| --- | --- |
| `$loop->index` | Index of the current iteration (starts at 0). |
| `$loop->iteration` | Current iteration (starts at 1). |
| `$loop->remaining` | Number of iterations remaining. |
| `$loop->count` | Total number of items. |
| `$loop->first` | Whether this is the first iteration. |
| `$loop->last` | Whether this is the last iteration. |
| `$loop->even` | Whether the index is even. |
| `$loop->odd` | Whether the index is odd. |
| `$loop->depth` | Nesting level of the loop (starts at 1). |
| `$loop->parent` | The `$loop` variable of the outer loop, or `null` in the first level. |

_Example_
```html
{ foreach($this->users as $user) }
    <p class="{ class(['first' => $loop->first, 'striped' => $loop->odd]) }">
        {{ $loop->iteration }}. {{ $user->name }}
    </p>
{ /foreach }
```

Nested loops have their own `$loop` variable. Inside an inner loop, use `$loop->parent` to get the outer loop information. When the inner loop ends, `$loop` goes back to the outer loop values.

```html
{ foreach($this->categories as $category) }
    { foreach($category->products as $product) }
        <p>{{ $loop->parent->iteration }}.{{ $loop->iteration }} {{ $product->name }}</p>
    { /foreach }
{ /foreach }
```

### Rendering views
Skeltch has shortcuts to render other views and layouts:

```html
<!-- Renders a view (same as $this->renderView()). "include" is an alias. -->
{ view('components/header', ['title' => 'Home']) }
{ include('components/header') }

<!-- Renders a partial view, with a private scope -->
{ partial('components/alert', ['message' => 'Saved!']) }

<!-- Renders a layout -->
{ layout('default', 'index') }

<!-- Renders a Skeltch string -->
{ inline('<b>{{ $this->name }}</b>', ['name' => 'Glowie']) }

<!-- Prints the view content inside a layout -->
{ content }
```

See [Views](docs/%%version%%/basic-application-modules/views) and [Layouts](docs/%%version%%/basic-application-modules/layouts).

### Blocks and stacks
Blocks and stacks send content from a view to its layout.

```html
<!-- In the view: defines the "title" block -->
{ block('title') }Home page{ /block }

<!-- In the layout: prints the "title" block -->
<title>{ yield('title') }</title>
```

```html
<!-- In the view: adds content to the end of the "scripts" stack -->
{ push('scripts') }
    <script src="{ asset('js/home.js') }"></script>
{ /push }

<!-- Adds content to the beginning of the stack -->
{ prepend('scripts') }
    <script src="{ asset('js/vendor.js') }"></script>
{ /prepend }

<!-- In the layout: prints all the "scripts" stack -->
{ stack('scripts') }
```

### URLs and assets
| Tag | Same as | Description |
| --- | --- | --- |
| `{ url('path') }` | `echo url('path')` | Prints a URL relative to the application base URL. |
| `{ route('name', ['id' => 1]) }` | `echo route(...)` | Prints the URL of a named [route](docs/%%version%%/basic-application-modules/routes). |
| `{ asset('css/style.css') }` | `echo asset(...)` | Prints the URL of a file in `app/public/assets`, with a version token to avoid browser caching. |

```html
<link rel="stylesheet" href="{ asset('css/style.css') }">
<a href="{ route('products-show', ['id' => $product->id]) }">{{ $product->name }}</a>
```

### Translations
To print a string from your [language files](docs/%%version%%/extra/internationalization), use `translate`:

```html
<h1>{ translate('index.title') }</h1>
<p>{ translate('index.welcome', ['name' => $this->user->name]) }</p>
```

Since the `__()` helper returns a string, you can also use `{{ __('index.title') }}`, which also escapes the content.

### Forms
Skeltch has useful tags to build forms:

| Tag | Description |
| --- | --- |
| `{ csrf_field }` | Prints a hidden `_token` input with the [CSRF token](docs/%%version%%/forms-and-data/csrf-protection). |
| `{ csrf }` | Prints only the CSRF token value. |
| `{ old('field', 'default') }` | Prints the old value of a field flashed to the session. |
| `{ checked($condition) }` | Prints `checked` if the condition is true. |
| `{ selected($condition) }` | Prints `selected` if the condition is true. |
| `{ disabled($condition) }` | Prints `disabled` if the condition is true. |
| `{ readonly($condition) }` | Prints `readonly` if the condition is true. |
| `{ required($condition) }` | Prints `required` if the condition is true. |

_Example_
```html
<form method="post" action="{ route('profile-update') }">
    { csrf_field }
    <input type="hidden" name="_method" value="PUT">

    <input type="text" name="name" value="{ old('name', $this->user->name) }" { required(true) }>

    <select name="country">
        { foreach($this->countries as $code => $country) }
            <option value="{{ $code }}" { selected($code == $this->user->country) }>{{ $country }}</option>
        { /foreach }
    </select>

    <input type="checkbox" name="newsletter" { checked($this->user->newsletter) }>
    <button type="submit">Save</button>
</form>
```

### Other shortcuts
**JSON**
Prints a value encoded as JSON, useful to pass data to JavaScript:

```html
<script>
    const users = { json($this->users) };
</script>
```

**CSS classes**
Builds a list of CSS classes from an array. Items with a numeric key are always added, and items with a string key are added only if their value is true.

```html
<div class="{ class(['btn', 'btn-active' => $this->active, 'btn-disabled' => !$this->enabled]) }"></div>
<!-- Prints class="btn btn-active" if active and enabled -->
```

**Dump**
Dumps a variable and **stops** the execution, for debugging purposes:

```html
{ dump($this->user) }
```

### Comments
To create comments that will not be rendered into the HTML, write them between one pair of curly braces, starting and ending with a hash symbol.

_Example_
```html
{# This comment will not be rendered #}
```

### Raw PHP code
To write raw PHP code in a Skeltch view, put it between one pair of curly braces, starting and ending with a percent sign.

_Example_
```html
{% $total = count($this->items) %}
<p>Total: {{ $total }}</p>
```

### Custom directives
You can create your own Skeltch tags with `Skeltch::directive()`. The first parameter is a regular expression for the tag content (without the braces), and the second one is the replacement. Capture groups can be used as `$1`, `$2`... in the replacement.

Register your directives in a [plugin](docs/%%version%%/extra/plugins) or in your `BaseController`, before any view is compiled.

_Example_
```php
use Glowie\Core\View\Skeltch;

// { money($price) }
Skeltch::directive('money\s*\((.+?)\)', '<?php echo number_format($1, 2); ?>');

// { datetime($date) }
Skeltch::directive('datetime\s*\((.+?)\)', '<?php echo ($1)->format(\'Y-m-d H:i\'); ?>');
```

```html
<span>{ money($this->product->price) }</span>
```

> [!IMPORTANT]
> Compiled views are cached. After creating or changing a directive, run `php firefly clear-cache` so the views are compiled again.
