# Task scheduling

[toc]

### Introduction
Applications often need to run tasks on a schedule, like sending a daily report, cleaning old records or processing the queue. Usually, you would create a cron entry on your server for each task.

With Glowie's **Scheduler**, you define all your scheduled tasks in your code, with a fluent and readable syntax. Only a single cron entry is needed on your server.

### Defining tasks
The base project comes with the `Schedule` command in `app/commands/Schedule.php`. This is where you define your tasks, inside the `run()` method:

```php
namespace Glowie\Commands;

use Glowie\Core\CLI\Command;
use Glowie\Core\CLI\Scheduler;

class Schedule extends Command
{
    protected $description = 'Runs the scheduled tasks';

    protected $signature = '--time';

    protected $locked = false;

    public function run()
    {
        // Define your scheduled tasks here
        Scheduler::schedule(function () {
            // Your task
        })->daily();

        // At the end, call the run method
        return Scheduler::run();
    }
}
```

> [!IMPORTANT]
> Always call `Scheduler::run()` at the end of the method. It checks which tasks are due and runs them.

If the file does not exist in your project, create it with Firefly:

```plaintext
php firefly create-schedule-command
```

#### Scheduling functions
Use `Scheduler::schedule()` to run a function:

```php
Scheduler::schedule(function () {
    db()->table('sessions_log')->where('created_at', '<', date('Y-m-d', strtotime('-30 days')))->delete();
})->daily();
```

#### Scheduling Firefly commands
Use `Scheduler::command()` to run a [Firefly command](docs/%%version%%/extra/cli), with an optional array of arguments:

```php
Scheduler::command('queue')->everyMinute();

Scheduler::command('clear-queue', ['name' => 'emails', 'success' => ''])->daily();
```

Arguments are passed as an associative array. For options without a value (like `-success`), use an empty string.

#### Scheduling jobs
Use `Scheduler::job()` to add a [job](docs/%%version%%/extra/queues) to the queue. The second argument is the queue name (defaults to `default`).

```php
use Glowie\Jobs\SendReport;

Scheduler::job(SendReport::make(['type' => 'sales']), 'reports')->weekly();
```

> [!NOTE]
> This adds the job to the queue on schedule. The job runs when the queue is processed.

### Frequency options
After scheduling a task, chain a method to set how often it runs. If you do not set a frequency, the task runs every minute.

| Method | Runs |
| --- | --- |
| `cron('* * * * *')` | On a custom cron expression. |
| `everyMinute()` | Every minute. |
| `everyTwoMinutes()` | Every 2 minutes. |
| `everyThreeMinutes()` | Every 3 minutes. |
| `everyFourMinutes()` | Every 4 minutes. |
| `everyFiveMinutes()` | Every 5 minutes. |
| `everyTenMinutes()` | Every 10 minutes. |
| `everyFifteenMinutes()` | Every 15 minutes. |
| `everyThirtyMinutes()` | Every 30 minutes. |
| `hourly()` | Every hour, at minute 0. |
| `hourlyAt(17)` | Every hour, at minute 17. |
| `everyOddHour($minute)` | Every odd hour. |
| `everyTwoHours($minute)` | Every 2 hours. |
| `everyThreeHours($minute)` | Every 3 hours. |
| `everyFourHours($minute)` | Every 4 hours. |
| `everySixHours($minute)` | Every 6 hours. |
| `daily()` | Every day, at midnight. |
| `dailyAt('13:00')` | Every day, at 13:00. |
| `twiceDaily(1, 13)` | Every day, at 1:00 and 13:00. |
| `twiceDailyAt(1, 13, 15)` | Every day, at 1:15 and 13:15. |
| `weekly()` | Every Sunday, at midnight. |
| `weeklyOn(1, '8:00')` | Every week on Monday, at 8:00. |
| `monthly()` | On the first day of every month, at midnight. |
| `monthlyOn(4, '15:00')` | Every month on the 4th, at 15:00. |
| `twiceMonthly(1, 16, '13:00')` | Every month on the 1st and 16th, at 13:00. |
| `lastDayOfMonth('15:00')` | On the last day of the month, at 15:00. |
| `quarterly()` | On the first day of every quarter, at midnight. |
| `quarterlyOn(4, '14:00')` | Every quarter on the 4th, at 14:00. |
| `yearly()` | On the first day of every year, at midnight. |
| `yearlyOn(6, 1, '17:00')` | Every year on June 1st, at 17:00. |

For the `$minute` argument of the hour methods, the default is `0`. Days of the week go from `0` (Sunday) to `6` (Saturday).

#### Cron expressions
The `cron()` method accepts expressions with 5 fields (minute, hour, day of month, month and day of week). Each field supports `*`, single values (`5`), lists (`1,15`), ranges (`1-5`), steps (`*/10`) and ranges with steps (`1-23/2`). The day of month field also accepts `L` for the last day of the month.

```php
Scheduler::schedule($callback)->cron('30 8 * * 1-5'); // 8:30, Monday to Friday
```

You can also pass the cron expression as the second argument of `schedule()`, `command()` and `job()`:

```php
Scheduler::schedule($callback, '0 */2 * * *');
```

#### Seconds
There are also methods to run tasks in intervals of seconds: `everySecond()`, `everyTwoSeconds()`, `everyFiveSeconds()`, `everyTenSeconds()`, `everyFifteenSeconds()`, `everyTwentySeconds()` and `everyThirtySeconds()`. They use cron expressions with 6 fields, the first one being the second.

When there are tasks scheduled in seconds, the `schedule` command does not stop after the first check: it keeps running until the end of the current minute, running these tasks at the right seconds. Tasks scheduled in minutes still run only once.

> [!NOTE]
> Since the command runs for the whole minute, use `withoutOverlapping()` in slow tasks scheduled in seconds, so a new run does not start before the previous one finishes.

### Day constraints
Limit a task to some days of the week. These methods keep the time of the frequency and replace only the day of the week:

```php
Scheduler::schedule($callback)->dailyAt('9:00')->weekdays(); // Monday to Friday
Scheduler::schedule($callback)->hourly()->weekends(); // Saturday and Sunday
Scheduler::schedule($callback)->dailyAt('18:00')->fridays();
Scheduler::schedule($callback)->daily()->days([1, 3, 5]); // Monday, Wednesday and Friday
```

The available methods are `weekdays()`, `weekends()`, `sundays()`, `mondays()`, `tuesdays()`, `wednesdays()`, `thursdays()`, `fridays()`, `saturdays()` and `days()`.

> [!NOTE]
> Call the day constraints **after** the frequency method. Frequency methods replace the whole cron expression.

### Time constraints
`between()` runs the task only between two times, and `unlessBetween()` does not run it between two times. Times use the `H:i` format and can cross midnight.

```php
Scheduler::schedule($callback)->hourly()->between('8:00', '17:00');
Scheduler::schedule($callback)->everyFiveMinutes()->unlessBetween('23:00', '04:00');
```

### Other conditions

#### Truth tests
`when()` runs the task only if the function returns `true`. You can call it many times, and all the functions must return `true`.

```php
Scheduler::schedule($callback)->daily()->when(function () {
    return config('reports.enabled', false);
});
```

#### Environments
`environments()` runs the task only in some environments, based on the `APP_ENV` setting. Pass a name or an array of names.

```php
Scheduler::command('backup')->daily()->environments('production');
Scheduler::command('backup')->daily()->environments(['staging', 'production']);
```

#### Timezones
By default, the times are checked in the application timezone. Use `timezone()` to set another timezone for a task:

```php
Scheduler::schedule($callback)->dailyAt('9:00')->timezone('America/New_York');
```

#### Preventing overlaps
If a task can take longer than its interval, use `withoutOverlapping()`. The task does not start again while the previous run is not finished. A lock file is created in the `app/storage/tmp` folder while the task is running.

```php
Scheduler::command('import-products')->everyFiveMinutes()->withoutOverlapping();
```

### Running the scheduler
To run the scheduled tasks, call the `schedule` command every minute. Add this single cron entry to your server, replacing the path with the path of your project:

```plaintext
* * * * * cd /path-to-your-project && php firefly schedule >> /dev/null 2>&1
```

Every minute, the command checks which tasks are due and runs them.

#### Running locally
On your computer, you do not need to create a cron entry. Run the `schedule-work` command, which runs the scheduler every minute until you stop it with `Ctrl+C`:

```plaintext
php firefly schedule-work
```

#### Testing a schedule
The `--time` argument runs the scheduler as if it were another date and time. Use it to test if your tasks run when expected:

```plaintext
php firefly schedule --time="2024-12-25 09:00"
```
