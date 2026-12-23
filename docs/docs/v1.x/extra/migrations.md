# Migrations

[toc]

### Introduction
Migrations are like a version control for your database. Each migration is a PHP class that describes a change to the database structure (like creating a table or adding a column) and how to undo it. With migrations, your whole team, and every server, can build the same database structure with a single command.

Migrations use [Skeleton](docs/%%version%%/extra/skeleton), the Glowie schema builder, to change the database structure.

### Creating migrations
Migrations are stored in the `app/migrations` folder, in the `Glowie\Migrations` namespace. To create a new migration, use:

```plaintext
php firefly create-migration --name=CreatePostsTable
```

The file name gets a timestamp prefix, like `m2025_01_31_120000_CreatePostsTable.php`. Migrations run in the order of their names, so the oldest ones run first.

> [!TIP]
> When creating a [model](docs/%%version%%/forms-and-data/models), use the `-migration` option to create a migration for its table at the same time: `php firefly create-model --name=Posts -migration`.

This is the default snippet for a migration:

```php
<?php

namespace Glowie\Migrations;

use Glowie\Core\Database\Migration;
use Glowie\Core\Database\Skeleton;
use Glowie\Core\Database\Kraken;

class m2025_01_31_120000_CreatePostsTable extends Migration
{

    protected $database = 'default';

    public function init()
    {
        //
    }

    public function run()
    {
        // Create something awesome
    }

    public function rollback()
    {
        // Create something awesome
    }
}
```

### Migration structure
A migration has two required methods:

- `run()` applies the changes to the database.
- `rollback()` undoes the changes made by `run()`.

Inside them, you have:

- `$this->forge` - a [Skeleton](docs/%%version%%/extra/skeleton) instance, to change the database structure.
- `$this->db` - a [Kraken](docs/%%version%%/forms-and-data/query-builder) instance, to change data.

The `$database` property sets the [database connection](docs/%%version%%/forms-and-data/databases) used by the migration. The optional `init()` method runs before the migration.

_Example_
```php
public function run()
{
    return $this->forge->table('posts')
        ->id()
        ->foreignIdFor(\Glowie\Models\Users::class)
        ->createColumn('title', Skeleton::TYPE_STRING, 255)
        ->createColumn('slug', Skeleton::TYPE_STRING, 255)->unique('slug')
        ->createNullableColumn('content', Skeleton::TYPE_TEXT)
        ->createColumn('views', Skeleton::TYPE_INTEGER_UNSIGNED, null, 0)
        ->createTimestamps()
        ->createSoftDeletes()
        ->ifNotExists()
        ->create();
}

public function rollback()
{
    return $this->forge->table('posts')
        ->ifExists()
        ->drop();
}
```

You can also change data in migrations, like populating a table:

```php
public function run()
{
    $this->db->table('categories')->insert([
        ['name' => 'News'],
        ['name' => 'Tutorials']
    ]);
}

public function rollback()
{
    $this->db->table('categories')->whereIn('name', ['News', 'Tutorials'])->delete();
}
```

> [!TIP]
> The `init()` method runs before the database connection is created, so you can also set the connection there, like `$this->database = config('queue.connection');`.

### Running migrations
To apply all pending migrations, use:

```plaintext
php firefly migrate
```

To apply only a number of migrations, use `--steps`. To apply a single migration, give its file name (without the extension) with `--path`:

```plaintext
php firefly migrate --steps=1
php firefly migrate --path=m2025_01_31_120000_CreatePostsTable
```

Applied migrations are stored in a table (named `migrations` by default, see the `migrations.table` setting), created automatically in each connection. Each migration runs only once.

To see which migrations were applied and which are pending, use:

```plaintext
php firefly migrations
```

### Rolling back migrations
To undo the last applied migration, use:

```plaintext
php firefly rollback
```

To undo more migrations, use `--steps`, or `--steps=all` to undo all of them. You can also roll back a single migration with `--path`:

```plaintext
php firefly rollback --steps=3
php firefly rollback --steps=all
php firefly rollback --path=m2025_01_31_120000_CreatePostsTable
```

### Fresh migrations
To drop **all tables** of a connection and run all migrations again from scratch, use:

```plaintext
php firefly migrate-fresh
php firefly migrate-fresh --connection=reports
```

> [!CAUTION]
> This is a destructive command that deletes all your data. It asks for confirmation before running. Never use it in production.

### Squashing migrations
After some time, your application may have hundreds of migrations. You can squash the applied migrations of a connection into a single SQL schema file:

```plaintext
php firefly squash
php firefly squash --connection=reports
```

This creates the `app/migrations/<connection>.sql` file with the current database structure, and **deletes** the applied migration files. When you run `php firefly migrate` in a new empty database, the schema file is applied first, and then the remaining migrations.

> [!NOTE]
> Squashing is available only for MySQL connections. Commit the schema file to your source control.

### Built-in migrations
A new Glowie project comes with migrations to create the `users` table, populate it with a sample user, and create the `queue` table for [queues](docs/%%version%%/extra/queues). You can change or delete them as you need.

There are also commands to create migrations for framework features:

```plaintext
php firefly create-queue-migration
php firefly create-cache-migration
```
