# Requirements

[toc]

### Minimum requirements
In order to run Glowie you will need a web server that meets the following requirements:

- PHP version **7.4** or higher (PHP **8.x** is fully supported)
- PHP extensions: `curl`, `mbstring`, `openssl`, `json` and `pdo`
- A web server with URL rewriting: **Apache 2.4** or higher with `mod_rewrite` enabled, or **nginx**
- [Composer](https://getcomposer.org) version **2.0** or higher

### Database requirements
Glowie connects to databases through [PDO](https://php.net/manual/en/book.pdo.php). If you are planning to work with databases, you will need the PDO driver for the database you are using:

| Database | PDO extension | Driver name |
| --- | --- | --- |
| MySQL / MariaDB | `pdo_mysql` | `mysql` |
| PostgreSQL | `pdo_pgsql` | `pgsql` |
| SQLite | `pdo_sqlite` | `sqlite` |
| SQL Server | `pdo_sqlsrv` or `pdo_dblib` | `sqlsrv` |

> [!NOTE]
> The `file` driver of the [Cache](docs/%%version%%/extra/cache) uses a SQLite database under the hood, so `pdo_sqlite` is also required if you use it.

### Optional requirements
Some features depend on extra extensions or settings:

- `fileinfo` extension, used to detect MIME types of [file uploads](docs/%%version%%/extra/file-uploads), attachments and file downloads.
- A working `mail()` setup (sendmail or similar) to [send emails](docs/%%version%%/extra/sending-mail).
- A cron service (or Windows Task Scheduler) to run [scheduled tasks](docs/%%version%%/extra/task-scheduling) and [queues](docs/%%version%%/extra/queues).

### Testing locally
If you want to test Glowie locally on your machine, you can use a local web server stack like [XAMPP](https://apachefriends.org) or [Laragon](https://laragon.org).

Glowie also ships with a local PHP development server in [Firefly CLI](docs/%%version%%/extra/cli). It **does not** include a database server, and it should not be used in production.

```plaintext
php firefly shine
```
