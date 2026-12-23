# View helpers

[toc]

### Introduction
View helpers are methods that can be called from your views and layouts. Use them to create custom utility functions, like formatting data before printing, filtering content or building HTML snippets.

Helpers are stored in the `app/views/helpers/Helpers.php` file, inside the `Glowie\Helpers\Helpers` class.

### Creating helpers
To create a new helper, create a **public method** in the `Helpers` class.

_Example_
```php
<?php

namespace Glowie\Helpers;

class Helpers
{

    /**
     * Converts an array of items into an HTML list.
     */
    public function arrayToUl(array $items)
    {
        $li = '';

        foreach ($items as $item) {
            $li .= '<li>' . htmlspecialchars($item) . '</li>';
        }

        return "<ul>{$li}</ul>";
    }

    /**
     * Formats a price.
     */
    public function money(float $value)
    {
        return '$ ' . number_format($value, 2);
    }
}
```

The default `Helpers` class already comes with a `getRenderTime()` helper, which returns how long the page took to render.

### Calling helpers
To call a helper, use `$this->helperName()` in a view or layout.

_Example_
```html
<div class="items">
    <?php echo $this->arrayToUl($this->items); ?>
</div>

<!-- With Skeltch -->
<span>{{ $this->money($this->product->price) }}</span>
```

> [!NOTE]
> If you call a helper that does not exist, a `BadMethodCallException` is thrown.

### Global helper functions
Besides your custom view helpers, all the framework [helper functions](docs/%%version%%/extra/helpers) (like `url()`, `route()`, `asset()`, `__()` and `config()`) and the `Util` class can be used in views.

```html
<a href="<?php echo route('home'); ?>"><?php echo __('menu.home'); ?></a>
<p>{{ Util::limitString($this->post->content, 100) }}</p>
```
