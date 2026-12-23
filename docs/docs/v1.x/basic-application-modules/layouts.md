# Layouts

[toc]

### Introduction
A layout is a template that wraps your views. With a layout, you write the common parts of your pages (like the header, footer, meta tags and scripts) in a single file, and only change the content inside it. This makes your views a lot easier to maintain.

### Layout files location
All your application layouts are stored in the `app/views/layouts` folder, and layout files must end with the **.phtml** extension.

You can also store layouts inside subfolders. Just include the folder name when referring to a layout file. Like views, slashes or dots can be used as separators.

### Rendering layouts
To render a layout from a controller, use `$this->renderLayout()` with the layout name (the extension is optional).

You can also give a view to be rendered inside the layout as the second parameter (it works the same way as described in [Views](docs/%%version%%/basic-application-modules/views)).

_Example_
```php
$this->renderLayout('default', 'index'); // renders the "default" layout with the "index" view
```

The `layout()` helper does the same:

```php
return layout('default', 'index');
```

### Placing the view content inside layouts
In the layout file, print the content of the view using `$this->getView()`, or `{ content }` with [Skeltch](docs/%%version%%/extra/skeltch).

_Example_
**controller**
```php
$this->renderLayout('default', 'index');
```

**index view**
```html
<h2>Hello world!</h2>
```

**default layout**
```html
<html>
    <head>
        <title>My layout</title>
    </head>
    <body>
        <?php echo $this->getView(); ?>
        <!-- Prints "<h2>Hello world!</h2>" -->
    </body>
</html>
```

### Passing parameters to a layout
Like in a view, you can pass parameters to a layout as the third parameter of `$this->renderLayout()`.

> [!NOTE]
> These parameters are available in both the layout and the view rendered inside it.

_Example_
**controller**
```php
$this->renderLayout('default', 'index', ['name' => 'Glowie']);
```

**index view**
```html
<h2>Hello, <?php echo $this->name; ?>!</h2>
```

**default layout**
```html
<html>
    <head>
        <title>Hello, <?php echo $this->name; ?>!</title>
        <!-- Prints "Hello, Glowie!" -->
    </head>
    <body>
        <?php echo $this->getView(); ?>
        <!-- Prints "<h2>Hello, Glowie!</h2>" -->
    </body>
</html>
```

You can also share parameters with the layout using the controller `$this->view` object (see [Views](docs/%%version%%/basic-application-modules/views)).

### Sending content from the view to the layout
Since the view is rendered before the layout, the view can define pieces of content that the layout prints in specific places. This is useful for page titles, extra styles or scripts.

**Blocks** store a single piece of content. Define them in the view and print them in the layout:

**index view**
```html
{ block('title') }Home page{ /block }

<h2>Welcome!</h2>
```

**default layout**
```html
<title>{ yield('title') } | My app</title>
```

**Stacks** collect many pieces of content. Each `push` adds content to the end of the stack, and `prepend` adds it to the beginning:

**index view**
```html
{ push('scripts') }
    <script src="{ asset('js/home.js') }"></script>
{ /push }
```

**default layout**
```html
<body>
    { content }
    { stack('scripts') }
</body>
```

Without Skeltch, use `$this->startBlock('name')`, `$this->endBlock()`, `$this->getBlock('name', 'default')`, `$this->pushStack('name')`, `$this->prependStack('name')`, `$this->endStack()` and `$this->getStack('name', 'default')`.

### Layouts without a view
The view parameter is optional. You can render a layout alone and include views or partials from inside it:

```php
$this->renderLayout('dashboard', null, ['title' => 'Dashboard']);
```
