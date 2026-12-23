# CLI

[toc]

### Introduction
**Firefly** is the Glowie command-line tool. It helps you create files, manage the database, run queues and scheduled tasks, and run your own custom commands.

To use it, open a terminal in the root folder of your project and run:

```plaintext
php firefly
```

To see the list of all available commands (including your application and plugin commands), use:

```plaintext
php firefly help
```

### Using commands and arguments
Commands are called with their name. Arguments with values use two dashes and an equal sign. Options (flags) without values use one or two dashes.

```plaintext
php firefly create-controller --name=Products
php firefly create-controller --name=Products -resource
php firefly migrate --steps=2
```

> [!NOTE]
> Argument names are case-insensitive. Values with spaces must be wrapped in quotes, like `--name="My value"`.

If a required argument is missing, most commands ask for it interactively.

Some global options work with any command:

| Option | Description |
| --- | --- |
| `-locked` | Prevents the command from running if another instance of it is already running. |
| `-no-ansi` | Disables colors and effects in the output. |

### Project commands
| Command | Description |
| --- | --- |
| `init` | Initializes the project: creates the `.env` file, generates the secret keys and sets folder permissions. |
| `shine --host --port` | Starts the local development server (default `localhost:8080`). |
| `sandbox` | Starts the interactive mode (REPL). |
| `down` | Puts the application under [maintenance mode](docs/%%version%%/extra/maintenance-mode). |
| `up` | Removes the application from maintenance mode. |
| `routes --order` | Prints a list of all application [routes](docs/%%version%%/basic-application-modules/routes). |
| `version` | Displays the current Glowie version. |
| `help` | Displays the list of commands. |

### Local development server
To quickly test your application, Firefly can start the PHP built-in web server:

```plaintext
php firefly shine
```

Then open `http://localhost:8080` in your browser. You can change the host and port:

```plaintext
php firefly shine --host=0.0.0.0 --port=8000
```

> [!WARNING]
> This server is meant for development only. Do not use it in production.

### Interactive mode
The sandbox lets you run PHP code directly in the console, with your application loaded. It is great to test models, helpers and other code quickly.

```plaintext
php firefly sandbox
```

```plaintext
sandbox >> \Glowie\Models\Users::make()->count()
>> 10
sandbox >> $user = \Glowie\Models\Users::make()->find(1)
sandbox >> $user->name
>> Glowie
```

In the sandbox:

- The result of the last command is stored in `$__`, and the last exception in `$__e`.
- Blocks with curly braces can be typed in multiple lines.
- Commands between backticks run in the system shell, like `` `ls -la` ``.
- `ls` lists the defined variables, `history` lists the previous commands (both accept `--grep=text`), `exception` shows the last exception, `clear` (or `cls`) clears the screen, and `quit` (or `exit`) ends the session.

Class aliases are available to save typing, like `Kraken`, `Model`, `Collection`, `Rails`, `Cache` and `Validator`. Add your own (like your models) in the `sandbox.alias` setting of your [App configuration](docs/%%version%%/getting-started/app-configuration):

```php
'sandbox' => [
    'alias' => [
        // ...
        'Users' => \Glowie\Models\Users::class
    ]
]
```

### Clearing temporary files
| Command | Description |
| --- | --- |
| `clear-cache` | Clears the compiled views cache folder. |
| `clear-session` | Deletes all session files (logs out all users). |
| `clear-logs` | Deletes the error log files. |
| `clear-queue --name -success -pending -failed` | Clears the [queue](docs/%%version%%/extra/queues) jobs. |

### Keys and environment
| Command | Description |
| --- | --- |
| `generate-keys` | Regenerates `APP_KEY`, `APP_TOKEN` and `MAINTENANCE_KEY` in the `.env` file. |
| `encrypt-env --key` | Encrypts the `.env` file into `.env.encrypted`. |
| `decrypt-env --key` | Decrypts `.env.encrypted` back to `.env`. |
| `test-database --connection` | Tests a [database connection](docs/%%version%%/forms-and-data/databases). |

> [!WARNING]
> Regenerating the keys invalidates all encrypted data, sessions and logins.

### Generator commands
Firefly creates files for you, already with the correct namespace and structure:

| Command | Creates |
| --- | --- |
| `create-controller --name -resource` | A [controller](docs/%%version%%/basic-application-modules/controllers). Use `-resource` for a resource controller. |
| `create-middleware --name` | A [middleware](docs/%%version%%/basic-application-modules/middlewares). |
| `create-model --name --table --primary -migration -uuid -timestamps -softdeletes` | A [model](docs/%%version%%/forms-and-data/models), optionally with its migration. |
| `create-migration --name` | A [migration](docs/%%version%%/extra/migrations). |
| `create-cache-migration` | A migration for the [cache](docs/%%version%%/extra/cache) table. |
| `create-queue-migration` | A migration for the [queue](docs/%%version%%/extra/queues) table. |
| `create-job --name` | A [queue job](docs/%%version%%/extra/queues). |
| `create-service --name` | A [service](docs/%%version%%/extra/services). |
| `create-language --name` | A [language file](docs/%%version%%/extra/internationalization). |
| `create-command --name` | A custom command. |
| `create-schedule-command` | The command to run [scheduled tasks](docs/%%version%%/extra/task-scheduling). |

_Example_
```plaintext
php firefly create-model --name=Products -migration
```

### Database commands
| Command | Description |
| --- | --- |
| `migrate --steps --path` | Applies the pending migrations. |
| `migrate-fresh --connection --steps --path` | Drops all tables and runs all migrations from scratch. |
| `migrations` | Shows the status of the migrations. |
| `rollback --steps --path` | Rolls back the last applied migrations. |
| `squash --connection` | Squashes the applied migrations into a schema file (MySQL only). |

See [Migrations](docs/%%version%%/extra/migrations) for more information.

### Queue and schedule commands
| Command | Description |
| --- | --- |
| `queue --name -bail` | Processes the pending jobs of the queue. |
| `queue-watch --name --interval -bail` | Keeps processing the queue every few seconds. |
| `schedule-work` | Runs the scheduled tasks every minute. |

See [Queues](docs/%%version%%/extra/queues) and [Task scheduling](docs/%%version%%/extra/task-scheduling).

### Plugin commands
| Command | Description |
| --- | --- |
| `publish -force` | Publishes the files of your [plugins](docs/%%version%%/extra/plugins) to the application folder. Use `-force` to overwrite existing files. |

### Custom commands
You can create your own commands to automate tasks of your application. A command is a PHP class in the `Glowie\Commands` namespace, stored in the `app/commands` folder.

To create a new command, use:

```plaintext
php firefly create-command --name=SendReport
```

This is the default snippet for a command:

```php
<?php

namespace Glowie\Commands;

use Glowie\Core\CLI\Command;

class SendReport extends Command
{

    protected $description = 'Description not provided';

    protected $signature = null;

    protected $locked = false;

    public function run()
    {
        // Create something awesome
    }
}
```

- `$description` is shown in the `help` command.
- `$signature` is a text with the accepted arguments, also shown in the `help` command, like `--user --date -force`.
- `$locked` prevents the command from running twice at the same time when `true`.
- `run()` is called when the command runs. It is required.

To run the command, use its name in kebab-case:

```plaintext
php firefly send-report --user=10 -force
```

Commands in subfolders use a namespace: the `Glowie\Commands\Reports\Daily` class (`app/commands/Reports/Daily.php`) runs as `php firefly reports:daily`.

A new Glowie project already comes with a sample `Quote` command:

```plaintext
php firefly quote
```

#### Reading arguments
```php
public function run()
{
    // Gets an argument, with an optional default value
    $user = $this->getArg('user', 1);

    // Gets an argument or asks for it interactively
    $date = $this->argOrInput('date', 'Report date: ', date('Y-m-d'));

    // Gets an argument or throws an error if missing
    $email = $this->argOrFail('email');

    // Checks if an argument was given
    $this->hasArg('user');

    // Checks if an option (flag) was given
    $force = $this->hasOption('force');

    // Gets an argument as a boolean
    $notify = $this->getBool('notify', true);

    // Gets all arguments as a Collection
    $args = $this->getArgs();
}
```

#### Printing output
```php
$this->print('Normal text');
$this->info('Information'); // cyan
$this->success('It worked!'); // green
$this->warning('Be careful'); // yellow
$this->fail('Something failed'); // red, stops the command
$this->error('Critical error'); // red background, stops the command
$this->line(2); // prints empty lines
$this->dump($variable); // dumps a variable and stops
$this->clearScreen();
```

`fail()` and `error()` exit with the code `127` by default. Pass another code as the second parameter, or `null` to keep running.

**Tables**

```php
$this->table(['ID', 'Name'], [
    [1, 'Glowie'],
    [2, 'Firefly']
]);
```

**Progress bars**

```php
$total = count($items);

foreach ($items as $i => $item) {
    // ...
    $this->progress($i + 1, $total);
}

$this->progress(false); // clears the bar
```

**Colors and effects**
Use markup tags to format the output:

```php
$this->print('<color="green">Green text</color> and <bg="red">red background</bg>');
$this->print('<b>Bold</b>, <i>italic</i>, <u>underline</u> and <dim>dimmed</dim>');
```

Available colors: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `gray` and `default`, or a number from the 256-color palette, like `<color="208">`. Other tags: `<b>`, `<i>`, `<u>`, `<dim>`, `<blink>`, `<rev>` (inverted colors) and `<hidden>`.

There are also static helpers: `self::color($text, 'green')`, `self::bg($text, 'red')`, `self::bold($text)`, `self::italic($text)`, `self::underline($text)`, `self::hidden($text)` and `self::padding($text, 2, 1)`.

#### Asking for input
```php
$name = $this->input('What is your name? ', 'Guest');
$password = $this->inputPassword('Password: ');

if ($this->confirm('Do you want to continue?', true)) {
    // ...
}

// Returns the chosen value (or key, for associative arrays), or null
$color = $this->select(['red' => 'Red', 'blue' => 'Blue'], 'Choose a color:');
```

#### Other methods
```php
$this->wait(500); // waits 500 milliseconds
$this->call('clear-cache'); // calls another command
$this->call('send-report', ['user' => 10], true); // with arguments, silently
```

#### Calling commands from your application
You can call any command from your code, like a controller or a job, using `Firefly::call()`:

```php
use Glowie\Core\CLI\Firefly;

Firefly::call('clear-cache', [], true);
Firefly::call('migrate', ['steps' => 1]);
```

The third parameter disables the command output. For options without a value (like `-force`), pass an empty string as the value: `Firefly::call('publish', ['force' => ''])`.
