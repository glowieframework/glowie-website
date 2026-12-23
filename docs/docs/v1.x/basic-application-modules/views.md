# Views

[toc]

### Introduction
Views are files with HTML content (and preferably very little PHP code) that display information and visual feedback to the user. Basically, this is what the user "sees" in your application.

A view can be a whole page or a fragment of a page. Fragments are useful to show common parts of a website (like a header or footer) in many pages: when you edit a single file, the changes are reflected in all pages.

In Glowie, views are rendered from a controller, a route or another view.

### View files location
All your application views are stored in the `app/views` folder, and view files must end with the **.phtml** extension.

You can also store views inside subfolders for better organization. Just include the folder name when referring to a view file. You can use slashes or dots as separators, so `users/index` and `users.index` both refer to `app/views/users/index.phtml`.

### Rendering a view
To render a view from a controller or from inside another view, use `$this->renderView()` with the view name (the extension is optional).

_Example_
```php
$this->renderView('index'); // renders app/views/index.phtml
$this->renderView('users/profile'); // renders app/views/users/profile.phtml
```

You can also use the `view()` helper anywhere:

```php
return view('index');
```

> [!NOTE]
> When `$this->renderView()` is used inside another view, the file is included exactly where the code is executed.

To render a file outside the `app/views` folder, pass the absolute path and set the `$absolute` parameter to `true`:

```php
$this->renderView('/path/to/view.phtml', [], true);
```

### Passing parameters
You can pass parameters to a view while rendering it. Pass an associative array as the second parameter of `$this->renderView()`, with the variable name as the key.

In the view, parameters are properties of the view itself. Retrieve them using `$this->param_name`.

_Example_
**controller**
```php
$this->renderView('index', ['name' => 'Glowie']);
```

**index.phtml**
```html
<h2>Hello, <?php echo $this->name; ?>!</h2>
<!-- Prints "Hello, Glowie!" -->
```

Since views work like an [Element](docs/%%version%%/forms-and-data/element), you can also use `$this->get('name', 'default')` and `$this->has('name')` inside them.

### Sharing parameters with all views
You can also set parameters as properties of the controller `$this->view` object. They are available in all views and layouts rendered by that controller from that moment on.

_Example_
**controller**
```php
$this->view->name = 'Glowie';
$this->renderView('index');
$this->renderView('about');
```

**index.phtml**
```html
<h2>Hello, <?php echo $this->name; ?>!</h2>
<!-- Prints "Hello, Glowie!" -->
```

**about.phtml**
```html
<h2>Your name is <?php echo $this->name; ?>.</h2>
<!-- Prints "Your name is Glowie." -->
```

> [!TIP]
> Set shared parameters in the `init()` method of your `BaseController` to make them available in all your application views, like the logged user or the menu items.

> [!IMPORTANT]
> Parameters passed directly to `$this->renderView()` have priority over the shared ones. If both have the same name, the shared parameter is overwritten.

### Nested views
When a view renders another view, the child view receives all the parameters of the parent view, plus any new parameters you pass.

```php
<!-- app/views/users/index.phtml -->
<?php foreach ($this->users as $user): ?>
    <?php $this->renderView('users/card', ['user' => $user]); ?>
<?php endforeach; ?>
```

### Partial views
A partial is a view with a **private scope**: it does not receive the shared parameters from `$this->view` nor the parent view parameters, only the ones you pass to it. Use `$this->renderPartial()`:

```php
$this->renderPartial('components/alert', ['message' => 'Saved!']);
```

### Inline views
To render a template string instead of a file, use `$this->renderInline()`. The string is compiled with [Skeltch](docs/%%version%%/extra/skeltch).

```php
$this->renderInline('<h1>Hello, {{ $this->name }}!</h1>', ['name' => 'Glowie']);
```

### View helpers
You can create custom functions to use inside your views. See [View helpers](docs/%%version%%/extra/view-helpers).

### Taking your views to the next level
If you want a cleaner way to write dynamic views, take a look at [Skeltch](docs/%%version%%/extra/skeltch), the Glowie built-in templating engine.

```html
<h2>Hello, {{ $this->name }}!</h2>

{ foreach($this->users as $user) }
    <p>{{ $user->name }}</p>
{ /foreach }
```
