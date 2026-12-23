# Skeleton

[toc]

### Introduction
Skeleton is the Glowie database schema builder. It creates and changes your database structure (tables, columns, indexes and foreign keys) with a fluent interface. It is mostly used inside [migrations](docs/%%version%%/extra/migrations), where it is available as `$this->forge`.

Skeleton extends the [Kraken query builder](docs/%%version%%/forms-and-data/query-builder) connection features, so it supports the same database drivers.

> [!NOTE]
> Some features depend on the database driver. For example, `after()`, `charset()` and `collation()` only work in MySQL, and column types like `ENUM` or `SET` are MySQL types. Check your database documentation.

### Creating a Skeleton instance
Inside migrations, use `$this->forge`. Anywhere else, create a new instance of `Glowie\Core\Database\Skeleton`, passing the table name and the connection name:

```php
use Glowie\Core\Database\Skeleton;

$forge = new Skeleton('posts');
$forge = new Skeleton('sales', 'reports');
```

You can change the table with `table()`, which is useful to reuse the same instance.

### Creating tables
Set the table name with `table()`, add the columns and call `create()`:

```php
$this->forge->table('posts')
    ->id()
    ->createColumn('title', Skeleton::TYPE_STRING, 255)
    ->createNullableColumn('content', Skeleton::TYPE_TEXT)
    ->createTimestamps()
    ->ifNotExists()
    ->create();
```

`ifNotExists()` skips the creation if the table already exists. To create a temporary table, use `createTemporary()` instead of `create()`.

To create a table with the same structure of another table, use `like()`:

```php
$this->forge->table('posts_backup')->like('posts')->create();
```

### Creating columns
`createColumn()` adds a column that does not accept `NULL` values. Its parameters are:

**name**
The column name.

**type**
The column data type. Use the `Skeleton::TYPE_*` constants or any type supported by your database. Defaults to `VARCHAR`.

**size**
The optional column size or length. For `ENUM` and `SET` columns, pass an array with the allowed values. For `DECIMAL`, pass a string like `'10,2'`.

**default**
The optional default value of the column.

**collation**
The optional column collation.

`createNullableColumn()` works the same way, but the column accepts `NULL` values.

```php
$this->forge->table('products')
    ->createColumn('name', Skeleton::TYPE_STRING, 255)
    ->createColumn('price', Skeleton::TYPE_DECIMAL, '10,2', 0)
    ->createColumn('status', Skeleton::TYPE_ENUM, ['active', 'inactive'], 'active')
    ->createNullableColumn('description', Skeleton::TYPE_TEXT)
    ->create();
```

**Available types**

| Constant | Type | Constant | Type |
| --- | --- | --- | --- |
| `TYPE_STRING` | VARCHAR | `TYPE_FLOAT` | FLOAT |
| `TYPE_CHAR` | CHAR | `TYPE_DECIMAL` | DECIMAL |
| `TYPE_TEXT` | TEXT | `TYPE_DOUBLE` | DOUBLE |
| `TYPE_TINY_TEXT` | TINYTEXT | `TYPE_DATE` | DATE |
| `TYPE_LONG_TEXT` | LONGTEXT | `TYPE_TIME` | TIME |
| `TYPE_INTEGER` | INT | `TYPE_DATETIME` | DATETIME |
| `TYPE_INTEGER_UNSIGNED` | INT UNSIGNED | `TYPE_TIMESTAMP` | TIMESTAMP |
| `TYPE_TINY_INTEGER` | TINYINT | `TYPE_BLOB` | BLOB |
| `TYPE_TINY_INTEGER_UNSIGNED` | TINYINT UNSIGNED | `TYPE_LONG_BLOB` | LONGBLOB |
| `TYPE_BIG_INTEGER` | BIGINT | `TYPE_ENUM` | ENUM |
| `TYPE_BIG_INTEGER_UNSIGNED` | BIGINT UNSIGNED | `TYPE_SET` | SET |
| `TYPE_SERIAL` | SERIAL | `TYPE_BIGSERIAL` | BIGSERIAL |

### Column modifiers
Instead of passing all parameters, you can chain modifiers right after a column. They change the last added column.

```php
$this->forge->table('users')
    ->createColumn('age')->type(Skeleton::TYPE_INTEGER)->unsigned()->default(0)
    ->createColumn('nickname')->size(50)->nullable()
    ->createColumn('verified_at')->type(Skeleton::TYPE_DATETIME)->nullable()->defaultNull()
    ->createColumn('joined_at')->type(Skeleton::TYPE_DATETIME)->defaultNow()
    ->create();
```

| Modifier | Description |
| --- | --- |
| `type($type)` | Sets the column type. |
| `size($size)` | Sets the column size. |
| `unsigned()` | Makes a numeric column unsigned. |
| `default($value)` | Sets the default value. Use `Skeleton::raw()` for SQL expressions. |
| `defaultNull()` | Sets the default value to `NULL`. |
| `defaultNow()` | Sets the default value to `CURRENT_TIMESTAMP`. |
| `nullable()` | Accepts `NULL` values. |
| `notNull()` | Does not accept `NULL` values. |
| `after($column)` | Places the column after another column (MySQL, when altering). |
| `charset($charset)` | Sets the column charset (MySQL). |
| `collation($collation)` | Sets the column collation (MySQL). |
| `name($name)` | Renames the column (when changing columns). |

### Column shortcuts
```php
// Auto-increment primary key (BIGINT UNSIGNED, BIGSERIAL in PostgreSQL)
->id()
->id('post_id')

// UUID primary key (CHAR 36)
->uuid()

// Auto-increment column without primary key
->autoIncrement('code', Skeleton::TYPE_INTEGER_UNSIGNED)

// "created_at" and "updated_at" columns, defaulting to the current timestamp
->createTimestamps()

// Nullable "deleted_at" column, for soft deletes
->createSoftDeletes()

// Foreign key column for a model ("user_id" referencing users.id)
->foreignIdFor(\Glowie\Models\Users::class)

// Same, for models with UUID primary keys
->foreignUuidFor(\Glowie\Models\Users::class)
```

`foreignIdFor()` and `foreignUuidFor()` also accept the column name, the constraint name, whether the column is nullable, and the `ON UPDATE` and `ON DELETE` rules:

```php
->foreignIdFor(\Glowie\Models\Users::class, 'author_id', 'fk_posts_author', true, 'CASCADE', 'SET NULL')
```

### Indexes and keys
```php
// Primary key (one or more columns)
->primaryKey('id')
->primaryKey(['order_id', 'product_id'])

// Index, with optional name
->index('email')
->index(['first_name', 'last_name'], 'name_index')

// Unique index, with optional name
->unique('email')
->unique(['company_id', 'document'], 'company_document')

// Foreign key: column, referenced table, referenced column and optional name
->foreignKey('user_id', 'users', 'id', 'fk_posts_users')
->foreignKey('user_id', 'users', 'id')->onDeleteCascade()->onUpdateCascade()
```

Foreign key rules: `onUpdateCascade()`, `onUpdateSetNull()`, `onUpdateRestrict()`, `onUpdateNoAction()`, `onUpdateSetDefault()` and their `onDelete` versions. You can also use `onUpdate('CASCADE')` and `onDelete('SET NULL')`.

### Changing tables
To change an existing table, set the table, add the changes and call `alter()`:

```php
$this->forge->table('posts')
    ->addColumn('subtitle', Skeleton::TYPE_STRING, 255, null, 'title')
    ->addNullableColumn('image', Skeleton::TYPE_STRING, 255)
    ->alter();
```

`addColumn()` and `addNullableColumn()` receive the same parameters as `createColumn()`, plus the `after` column (before the collation).

**Changing columns**

```php
// Changes a column definition: name, new name, type, size, nullable, default, after and collation
->changeColumn('title', null, Skeleton::TYPE_STRING, 500, false)

// Renames and changes a column
->changeColumn('title', 'headline', Skeleton::TYPE_STRING, 255)

// Only renames a column
->renameColumn('content', 'body')

// Drops a column
->dropColumn('subtitle')
```

**Timestamps and soft deletes**

```php
->addTimestamps()
->addSoftDeletes()
->dropTimestamps()
->dropSoftDeletes()
```

**Keys**

```php
->dropPrimaryKey()
->dropIndex('name_index')
->dropUnique('email')
->dropForeignKey('fk_posts_users')
->renameIndex('name_index', 'full_name_index')
```

_Example_
```php
$this->forge->table('posts')
    ->renameColumn('content', 'body')
    ->addColumn('published', Skeleton::TYPE_TINY_INTEGER, 1, 0)
    ->index('published')
    ->alter();
```

### Other table operations
```php
// Renames a table
$this->forge->table('posts')->rename('articles');

// Deletes all rows of a table
$this->forge->table('logs')->truncate();

// Drops a table (ifExists() avoids errors if it does not exist)
$this->forge->table('posts')->ifExists()->drop();

// Sets the table collation when creating
$this->forge->table('posts')->collate('utf8mb4_unicode_ci')->id()->create();

// Creates and drops databases
$this->forge->createDatabase('my_database');
$this->forge->dropDatabase('my_database');
```

### Inspecting the database
```php
$forge->tableExists('posts'); // checks if a table exists
$forge->table('posts')->tableExists(); // same, using the current table
$forge->table('posts')->columnExists('title'); // checks if a column exists
$forge->table('posts')->getColumns(); // lists the columns of the table
$forge->getTables(); // lists all tables of the database
```

To see the SQL query built so far, without running it, use `getQuery()`.
