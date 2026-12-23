# Queues

[toc]

### Introduction
Some tasks take too long to run during a request, like sending emails, processing images or calling slow external APIs. With **Queues**, you can move these tasks to the background. Your application responds to the user right away, and the tasks (called **jobs**) run later in a separate process.

Glowie stores the queue in a database table. Each job is a class with a `run()` method, and the queue can be processed by a Firefly command.

### Configuration
The queue settings are in the `queue` section of the `app/config/Config.php` file:

```php
'queue' => [

    // Queue database connection name
    'connection' => 'default',

    // Queue jobs table name
    'table' => 'queue',

    // Max attempts to retry failed jobs
    'max_attempts' => 3,

    // Delay time to keep successful jobs in the queue table (in seconds)
    'keep_log' => \Glowie\Core\Queue\Queue::DELAY_DAY

],
```

| Setting | Description |
| --- | --- |
| `connection` | The [database connection](docs/%%version%%/forms-and-data/databases) where the queue table is. |
| `table` | Name of the queue table. |
| `max_attempts` | How many times a failed job is tried again before it is marked as failed. |
| `keep_log` | How long (in seconds) successful jobs stay in the table before they are deleted. |

#### Creating the queue table
Before using queues, create the queue table. Firefly can create the migration for you:

```plaintext
php firefly create-queue-migration
php firefly migrate
```

### Creating jobs
Jobs are stored in the `app/jobs` folder, inside the `Glowie\Jobs` namespace. Create a new job with Firefly:

```plaintext
php firefly create-job --name=ProcessPayment
```

This creates the `app/jobs/ProcessPayment.php` file:

```php
namespace Glowie\Jobs;

use Glowie\Core\Queue\Job;
use Throwable;

class ProcessPayment extends Job
{
    public function run()
    {
        // Create something awesome
    }

    public function fail(Throwable $th)
    {
        //
    }
}
```

The `run()` method is called when the job runs. The data sent to the job is in the `$this->data` property.

_Example_
```php
namespace Glowie\Jobs;

use Glowie\Core\Queue\Job;
use Glowie\Models\Orders;
use Throwable;

class ProcessPayment extends Job
{
    public function run()
    {
        $order = (new Orders())->find($this->data['order_id']);
        if (!$order) return;

        // ... process the payment
    }

    public function fail(Throwable $th)
    {
        logger("Payment of order {$this->data['order_id']} failed: {$th->getMessage()}");
    }
}
```

The `fail()` method is optional. It is called every time the job throws an exception, with the exception as the argument.

> [!IMPORTANT]
> The job data is serialized to be stored in the database. Use simple values, like arrays, strings and numbers. Avoid database connections, closures or resources.

### Dispatching jobs
To add a job to the queue, create an instance with the data and call `dispatch()`. You can use the static `make()` method to do it in a single line.

```php
use Glowie\Jobs\ProcessPayment;

ProcessPayment::make(['order_id' => 15])->dispatch();

// or
$job = new ProcessPayment(['order_id' => 15]);
$job->dispatch();
```

You can also use the `dispatch()` helper with the job class name and the data:

```php
dispatch(ProcessPayment::class, ['order_id' => 15]);
```

#### Choosing the queue
Jobs are added to the `default` queue. You can split your jobs in many queues (for example, `emails` and `payments`) and process them separately. Set the queue name in the first argument of the `dispatch()` method, or in the third argument of the helper:

```php
ProcessPayment::make($data)->dispatch('payments');

dispatch(ProcessPayment::class, $data, 'payments');
```

#### Delaying jobs
To run a job only after some time, set a delay in seconds or a `DateTime` with the date to run it.

```php
use Glowie\Core\Queue\Queue;

ProcessPayment::make($data)->dispatch('default', 300); // 5 minutes
ProcessPayment::make($data)->dispatch('default', Queue::DELAY_HOUR);
ProcessPayment::make($data)->dispatch('default', new DateTime('tomorrow 08:00'));

dispatch(ProcessPayment::class, $data, 'default', Queue::DELAY_DAY);
```

You can use these constants:

| Constant | Time |
| --- | --- |
| `Queue::DELAY_MINUTE` | 1 minute (60 seconds) |
| `Queue::DELAY_HOUR` | 1 hour (3600 seconds) |
| `Queue::DELAY_DAY` | 1 day (86400 seconds) |

The `dispatch()` method returns a Queue instance, so you can also chain `on()` and `delay()` to change the queue and delay of the job you just added:

```php
ProcessPayment::make($data)->dispatch()->on('payments')->delay(60);
```

#### Using the Queue class
You can also add jobs directly with `Queue::add()`. The arguments are the job class name, the data, the queue name and the delay.

```php
use Glowie\Core\Queue\Queue;
use Glowie\Jobs\ProcessPayment;

Queue::add(ProcessPayment::class, ['order_id' => 15], 'payments', 60);

$id = Queue::getLastId(); // ID of the job added in this request
```

### Processing the queue
Run the pending jobs with the `queue` command. Jobs run in the order they were added. When all the pending jobs finish, the command stops.

```plaintext
php firefly queue
```

By default, all the queues are processed. To process a single queue, use the `--name` argument. Use the `-bail` option to stop the queue on the first failed job.

```plaintext
php firefly queue --name=payments
php firefly queue --name=emails -bail
```

#### Running the queue watcher
The `queue-watch` command keeps running and processes the queue again and again. The `--interval` argument sets the time between each run in seconds (defaults to `60`). Use `Ctrl+C` to stop it.

```plaintext
php firefly queue-watch
php firefly queue-watch --name=emails --interval=10
```

> [!TIP]
> In production, keep the queue watcher always running with a process manager like [Supervisor](http://supervisord.org) or a systemd service, so it starts again if it stops. Another option is to run `php firefly queue` every minute with the [Task scheduler](docs/%%version%%/extra/task-scheduling) or a cron job.

You can also process the queue from your code with `Queue::process()`. The arguments are the queue name (defaults to `all`), the bail option and the verbose option (print messages in the console).

```php
Queue::process('emails');
```

### Failed jobs
When a job throws an exception, Glowie:

1. Calls the `fail()` method of the job, if it exists.
2. Increments the job attempts and saves the error in the `errors` column of the queue table.
3. Writes the error to the [application log](docs/%%version%%/extra/error-handling).

The job runs again the next time the queue is processed, until it reaches the `max_attempts` setting. After that, it is considered failed and does not run anymore.

> [!NOTE]
> Since a job may run more than once, make sure running it again does not cause problems. For example, check if a payment was already processed before processing it.

### Managing jobs

#### Clearing the queue
The `clear-queue` command removes jobs from a queue. The `--name` argument sets the queue (defaults to `default`, use `all` for all queues). Use the `-success`, `-pending` and `-failed` options to choose which jobs to remove (pending jobs are the ones that can still run, failed jobs reached the `max_attempts` setting). Without options, all the jobs are removed.

```plaintext
php firefly clear-queue
php firefly clear-queue --name=emails -success
php firefly clear-queue --name=all -failed
```

Jobs that are running at the moment are never removed. You can also use `Queue::clear()` in your code, with the queue name and the success, pending and failed options:

```php
Queue::clear('emails', true, false, false); // clear only successful jobs
```

#### Moving and deleting jobs
Use `Queue::move()` to move a pending job to another queue, and `Queue::delete()` to delete a pending job. Both receive the job ID and throw a `QueueException` if the job does not exist or is not pending.

```php
Queue::move($id, 'high-priority');
Queue::delete($id);
```

Successful jobs are deleted automatically after the time set in `keep_log`.

### Example: sending emails in the background
The base project comes with a `SendMail` job, which sends an email with the [Mailer](docs/%%version%%/extra/sending-mail):

```php
use Glowie\Jobs\SendMail;

SendMail::make([
    'email' => 'john@example.com',
    'subject' => 'Welcome!',
    'message' => '<p>Thanks for signing up.</p>'
])->dispatch('emails');
```

```plaintext
php firefly queue --name=emails
```
