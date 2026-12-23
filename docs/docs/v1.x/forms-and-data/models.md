# Models

[toc]

### Introduction
Models are the layer of your application that works with the database. Each model represents a database table and has methods to retrieve, create, update and delete its rows, besides handling timestamps, soft deletes, type casting, mutators and relationships.

Models extend the [Kraken query builder](docs/%%version%%/forms-and-data/query-builder), so all the query builder methods are also available in them.

### Creating models
A model is a PHP class in the `Glowie\Models` namespace, stored in the `app/models` folder, extending `Glowie\Core\Database\Model`.

From [Firefly](docs/%%version%%/extra/cli) CLI you can use the following command to create a new model. It asks for the table name, primary key and the optional features:

```plaintext
php firefly create-model --name=Posts
```

You can skip the questions with arguments and options, and also create a [migration](docs/%%version%%/extra/migrations) for the table:

```plaintext
php firefly create-model --name=Posts --table=posts --primary=id -timestamps -softdeletes -uuid -migration
```

The model file must have the **exact same name** as the model class. This is the default snippet for a model:

```php
<?php

namespace Glowie\Models;

use Glowie\Core\Database\Model;

class Posts extends Model
{

    protected $_table = 'posts';

    protected $_database = 'default';

    protected $_primaryKey = 'id';

    protected $_uuid = false;

    protected $_fields = [];

    protected $_updatable = [];

    protected $_attributes = [];

    protected $_casts = [
        'created_at' => 'date',
        'updated_at' => 'date',
        'deleted_at' => 'date'
    ];

    protected $_mutators = [];

    protected $_timestamps = false;

    protected $_dateFormat = 'Y-m-d H:i:s';

    protected $_softDeletes = false;

    protected $_createdField = 'created_at';

    protected $_updatedField = 'updated_at';

    protected $_deletedField = 'deleted_at';

    public function init()
    {
        //
    }
}
```

### Using a model
Create an instance with `new` or with the static `make()` method:

```php
use Glowie\Models\Posts;

$posts = new Posts();
$posts = Posts::make();

$all = Posts::make()->all();
```

> [!TIP]
> A model instance keeps its query state until the query runs. Create a new instance (with `make()`) for each new query.

### Model properties
All model settings are protected properties of the class.

**Table**
`$_table` is the name of the database table. If empty, the snake_case plural form of the class name is used (the `Post` model uses the `posts` table).

**Database**
`$_database` is the name of the [database connection](docs/%%version%%/forms-and-data/databases) used by the model. Defaults to `default`.

**Primary key**
`$_primaryKey` is the name of the primary key column. Defaults to `id`.

**UUID**
If `$_uuid` is `true`, a new ordered UUID is generated as the primary key when creating rows. To change how the IDs are generated, override the `generateId()` method.

**Fields**
`$_fields` is an array of the columns to retrieve in `find()` and `all()` queries. If empty, all columns are retrieved. Useful to hide columns like passwords.

```php
protected $_fields = ['id', 'name', 'email'];
```

**Updatable fields**
`$_updatable` is an array of the columns that can be filled in `create()` and `update()` operations. Other columns are ignored. If empty, all columns can be filled. This protects your table from unwanted fields sent by users (mass assignment).

```php
protected $_updatable = ['name', 'email', 'password'];
```

**Initial attributes**
`$_attributes` is an associative array with the initial data of the model entity (see [Model entities](#model-entities)).

```php
protected $_attributes = ['status' => 'draft'];
```

**Timestamps**
If `$_timestamps` is `true`, the model fills the `created_at` column when creating rows, and the `updated_at` column when creating or updating rows. Change the column names with `$_createdField` and `$_updatedField`, and the date format with `$_dateFormat`.

> [!IMPORTANT]
> Timestamp columns must be of a date type, like `DATETIME`.

**Soft deletes**
If `$_softDeletes` is `true`, deleted rows are not removed from the table. Instead, the `deleted_at` column is filled with the deletion date, and the row is hidden from queries (see [Soft deletes](#soft-deletes)). Change the column name with `$_deletedField`.

**Initializer**
The `init()` method is called when the model is created. Use it to define [relationships](#relationships) or any other setup.

### Retrieving rows
**Finding by primary key**
`find()` returns the row with the given primary key, or `null` if it does not exist:

```php
$post = Posts::make()->find(1);
echo $post->title;
```

**Finding by other columns**
`findBy()` returns the first row matching a column, or many columns:

```php
$user = Users::make()->findBy('email', 'contact@example.com');
$user = Users::make()->findBy(['email' => 'contact@example.com', 'active' => true]);
```

**Retrieving all rows**
`all()` returns a [Collection](docs/%%version%%/extra/collections) with all rows. `allBy()` returns all rows matching a column, or many columns:

```php
$posts = Posts::make()->all();
$published = Posts::make()->allBy('status', 'published');
$filtered = Posts::make()->allBy(['status' => 'published', 'category_id' => [1, 2, 3]]);
```

**Latest and oldest**
If timestamps are enabled, `latest()` and `oldest()` return all rows ordered by the creation date:

```php
$posts = Posts::make()->latest();
```

**Using the query builder**
Since models extend Kraken, you can build any query and finish it with `all()`, `find()`, `fetchAll()` or `fetchRow()`:

```php
$posts = Posts::make()
    ->where('status', 'published')
    ->where('views', '>', 100)
    ->orderByDesc('created_at')
    ->limit(10)
    ->all();
```

**Magic methods**
You can call `where`, `orWhere`, `findBy`, `findAndFillBy`, `allBy` and `dropBy` followed by the column name in PascalCase:

```php
$user = Users::make()->findByEmail('contact@example.com');
$posts = Posts::make()->whereStatus('published')->orWhereStatus('featured')->all();
$posts = Posts::make()->allByCategoryId(5);
```

**Pagination and aggregates**
`paginate()`, `count()`, `sum()`, `max()`, `min()`, `avg()`, `exists()` and `doesntExist()` work like in the [query builder](docs/%%version%%/forms-and-data/query-builder), and respect soft deletes.

```php
$result = Posts::make()->where('status', 'published')->paginate($page, 10);
$total = Users::make()->count();
```

Rows are returned as `DbRow` objects, which are [Elements](docs/%%version%%/forms-and-data/element), with [casts](#casting) and [relationships](#relationships) applied.

### Creating rows
`create()` inserts a new row and returns its primary key (the generated UUID, if enabled):

```php
$id = Posts::make()->create([
    'title' => 'Hello world',
    'content' => 'My first post'
]);
```

Mutators and timestamps are applied, and only the `$_updatable` fields are saved.

**Find or create**
`findOrCreate()` finds a row matching the first array. If it does not exist, it is created with both arrays merged. The row is returned:

```php
$tag = Tags::make()->findOrCreate(['name' => 'php'], ['color' => 'blue']);
```

### Updating rows
`update()` updates the rows matching the current query:

```php
Posts::make()->where('id', 1)->update(['title' => 'New title']);
Posts::make()->whereStatus('draft')->update(['status' => 'published']);
```

**Update or create**
`updateOrCreate()` updates the row if the data contains an existing primary key. Otherwise, a new row is created:

```php
Posts::make()->updateOrCreate(['id' => 1, 'title' => 'New title']);
```

`updateOrCreateBy()` finds a row matching the first array and updates it with the second array. If it does not exist, it is created with both arrays merged:

```php
Settings::make()->updateOrCreateBy(['key' => 'theme'], ['value' => 'dark']);
```

### Deleting rows
`drop()` deletes the rows with the given primary key (or an array of keys), or the rows matching the current query. `dropBy()` deletes the rows matching a column:

```php
Posts::make()->drop(1);
Posts::make()->drop([1, 2, 3]);
Posts::make()->where('status', 'spam')->drop();
Posts::make()->dropBy('user_id', 10);
```

### Soft deletes
When soft deletes are enabled, `drop()` and `dropBy()` only fill the `deleted_at` column, and the deleted rows are hidden from all queries.

```php
// Includes deleted rows in a query
$post = Posts::make()->find(1, true);
$posts = Posts::make()->all(true);
$posts = Posts::make()->withDeleted()->where('user_id', 10)->all();

// Gets only the deleted rows
$trash = Posts::make()->getDeleted();

// Restores deleted rows
Posts::make()->restore(1);
Posts::make()->restore([1, 2, 3]);

// Deletes a row permanently
Posts::make()->drop(1, true);

// Permanently deletes all soft deleted rows
Posts::make()->purge();
```

### Model entities
A model instance can also represent a single row, like an object you can change and save. This is called the model **entity**.

**Filling the entity**
Use `fill()` with an array, or `findAndFill()` / `findAndFillBy()` to fill the entity with a row from the database:

```php
$post = Posts::make();
$post->findAndFill(1);

$user = Users::make();
$user->findAndFillBy('email', 'contact@example.com');

// Or pass the data to the constructor
$post = Posts::make(['title' => 'Hello world']);
```

`findAndFill()` returns `false` if the row does not exist.

**Interacting with the entity**
Models work like [Elements](docs/%%version%%/forms-and-data/element), so you can read and change the data as properties:

```php
echo $post->title;
$post->title = 'New title';
$post->set('content', 'New content');
$id = $post->getPrimary();
```

**Saving the entity**
`save()` creates the row if it does not exist yet, or updates it if the entity has a primary key. It returns the primary key of the row.

```php
$post = Posts::make();
$post->title = 'Hello world';
$post->save(); // inserts

$post->title = 'Hello again';
$post->save(); // updates
```

> [!WARNING]
> `save()` sends all the entity fields to the database, and the mutators run again on all of them. The `password` mutator skips values that are already hashed, so saving an entity filled from the database does not hash the password again.

**Other entity methods**

```php
$post->isDirty(); // true if any field was changed since the entity was filled
$post->isDirty('title'); // true if the "title" field was changed
$post->isPristine(); // the opposite of isDirty()
$post->reset(); // discards the changes
$post->refresh(); // reloads the data from the database
$post->destroy(); // deletes the row (use destroy(true) to force when soft deleting)
$copy = $post->clone(); // a copy without the primary key and timestamps
```

### Casting
Casts convert the column values when rows are retrieved. Set the `$_casts` property with the column name as the key and the cast type as the value. You can also use an array of casts for a column.

```php
protected $_casts = [
    'is_admin' => 'boolean',
    'options' => 'array',
    'price' => 'decimal:2',
    'published_at' => 'date',
    'secret' => 'encrypted'
];
```

| Cast | Result |
| --- | --- |
| `array` | Decodes a JSON string into an array. |
| `collection` | Decodes a JSON string into a [Collection](docs/%%version%%/extra/collections). |
| `json` / `element` | Decodes a JSON string into an [Element](docs/%%version%%/forms-and-data/element). |
| `set` or `set:limit` | Splits a comma-separated string into an array. |
| `decimal:places` | Rounds the number to the given decimal places. |
| `bool` / `boolean` | Converts to a boolean. |
| `date` | Converts to a `DateTime` object. |
| `date:format` | Formats the date with the given format, like `date:d/m/Y`. |
| `timestamp` / `timestamp:format` | Converts a Unix timestamp to a `DateTime` object, or formats it. |
| `encrypted` / `encrypted:token` | Decrypts the value with your application keys. |
| `serialized` | Unserializes the value. |
| `base64` | Decodes a Base64 string. |
| `nullable` | Converts empty values to `null`. |
| `callback:method` | Calls a method of the model with the value and uses its return. |
| `int`, `float`, `string`... | Any [PHP type](https://php.net/manual/en/function.settype.php). |

`null` values are not cast. The timestamp and soft delete columns are converted to `DateTime` objects automatically, unless they have a cast.

```php
protected $_casts = [
    'name' => 'callback:formatName'
];

public function formatName($value)
{
    return ucwords($value);
}
```

To disable casting in a query, use `withoutCasting()`. Use `withCasting()` to enable it again.

### Mutators
Mutators convert the values **before** they are saved in `create()`, `update()` and `save()`. Set the `$_mutators` property with the column name as the key and the mutator as the value.

```php
protected $_mutators = [
    'password' => 'password',
    'options' => 'json',
    'secret' => 'encrypted'
];
```

| Mutator | Result |
| --- | --- |
| `json` | Encodes the value as JSON. |
| `password` / `hash` | Hashes the value with `password_hash()`. You can give the algorithm, like `password:2y`. |
| `encrypted` / `encrypted:token` | Encrypts the value with your application keys. |
| `serialized` | Serializes the value. |
| `date:in,out` | Converts a date from the `in` format to the `out` format. |
| `timestamp` / `timestamp:format` | Converts a date (or `DateTime`) to a Unix timestamp. |
| `round:places` | Rounds the number. |
| `base64` | Encodes the value with Base64. |
| `nullable` | Converts empty values to `null`. |
| `callback:method` | Calls a method of the model with the value and saves its return. |

`DateTime` objects in the timestamp columns are formatted automatically with `$_dateFormat`.

> [!TIP]
> Combine casts and mutators to work with the same type in both directions, like `json` mutator with `array` cast, or `encrypted` mutator with `encrypted` cast.

To disable mutators in a query, use `withoutMutation()`. Use `withMutation()` to enable it again.

### Relationships
Relationships connect your models. Define them in the `init()` method of the model, then load them with `withRelations()`. Relationships are loaded with one extra query per relationship, no matter how many rows are retrieved.

**One to one**
`hasOne()` defines that each row has one related row in another model:

```php
class Users extends Model
{
    public function init()
    {
        // profiles.user_id = users.id
        $this->hasOne(Profiles::class);
    }
}
```

**One to many**
`hasMany()` defines that each row has many related rows:

```php
class Users extends Model
{
    public function init()
    {
        // posts.user_id = users.id
        $this->hasMany(Posts::class);
    }
}
```

**Inverse relationships**
`belongsTo()` defines that each row belongs to a row of another model:

```php
class Posts extends Model
{
    public function init()
    {
        // posts.user_id = users.id
        $this->belongsTo(Users::class);
    }
}
```

**Many to many**
`belongsToMany()` connects two models through a pivot table:

```php
class Posts extends Model
{
    public function init()
    {
        // pivot table "posts_tags" with "post_id" and "tag_id" columns
        $this->belongsToMany(Tags::class);
    }
}
```

Each related row receives a `pivot` property with the pivot table row. To use a model for the pivot table instead, chain `withPivot(PostsTags::class)`.

**Has through**
`hasOneThrough()` and `hasManyThrough()` reach a model through an intermediate model:

```php
class Countries extends Model
{
    public function init()
    {
        // countries -> users (country_id) -> posts (user_id)
        $this->hasManyThrough(Posts::class, Users::class);
    }
}
```

**Names and keys**
By default, relationships are named after the related model (`profile` for `hasOne`, `posts` for `hasMany`), and the foreign keys follow the `singular_model_primary` pattern (`user_id`). You can customize them:

```php
$this->hasOne(Profiles::class, 'owner_id', 'details');
$this->hasMany(Posts::class, 'author_id', 'articles');
$this->belongsTo(Users::class, 'author_id', 'author');
$this->belongsToMany(Tags::class, 'post_tag', 'post_id', 'tag_id', 'tags');
$this->hasManyThrough(Posts::class, Users::class, 'country_id', 'user_id', 'posts');
```

The last parameter of each method is a function to modify the related query:

```php
$this->hasMany(Posts::class, null, 'published_posts', function ($model) {
    $model->where('status', 'published')->orderByDesc('created_at');
});
```

**Loading relationships**
Relationships are not loaded until you call `withRelations()`. Without parameters, all relationships are loaded. You can also give the names of the relationships to load:

```php
$users = Users::make()->withRelations()->all();
$user = Users::make()->withRelations(['posts', 'profile'])->find(1);

foreach ($user->posts as $post) {
    echo $post->title;
}
```

The `withRelations()` names support:

```php
// Only some columns of the related model (include the key columns)
Users::make()->withRelations(['posts:id,user_id,title'])->all();

// Nested relationships of the related model
Users::make()->withRelations(['posts.comments'])->all();

// A function to modify the related query
Users::make()->withRelations([
    'posts' => function ($model) {
        $model->where('status', 'published');
    }
])->all();
```

To disable relationships again, use `withoutRelations()`.

### Model information
```php
Posts::make()->getTable(); // "posts"
Posts::make()->getPrimaryName(); // "id"
Posts::make()->isRetrievable('password'); // checks $_fields
Posts::make()->isUpdatable('title'); // checks $_updatable
```
