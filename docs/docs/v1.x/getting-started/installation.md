# Installation

[toc]

### Installing Glowie
To install Glowie and start a fresh new project, from your console use:

```plaintext
composer create-project glowieframework/glowie myapp
```

This will create a new Glowie application inside the `myapp` folder.

After the installation, Composer automatically runs the `php firefly init` command, which:

- Copies the `.env.example` file to `.env`.
- Generates your application secret keys (`APP_KEY`, `APP_TOKEN` and `MAINTENANCE_KEY`).
- Grants writing permissions to the `storage` and `public/uploads` folders.

That's all. Incredible and simple, isn't it?

### Running your application
To quickly see your application running, start the local development server from the project folder:

```plaintext
cd myapp
php firefly shine
```

Now open `http://localhost:8080` in your browser. You can change the host and port with the `--host` and `--port` arguments:

```plaintext
php firefly shine --host=0.0.0.0 --port=8000
```

### Installing from a repository
When you clone an existing Glowie project from source control, the `.env` file and the `vendor` folder will not be there. Install the dependencies and initialize the project:

```plaintext
composer install
php firefly init
```

> [!TIP]
> If `.env` already exists, `firefly init` keeps it untouched. To regenerate the secret keys at any time, use `php firefly generate-keys`.

### Web server configuration
Glowie's public entry point is the `app/public/index.php` file. Every request must be sent to it.

**Apache**
The project already includes two `.htaccess` files. The one in the root folder sends every request to the `app/public` folder, and the one in `app/public` sends every request that does not match a real file to `index.php`. You only need to point your server (or virtual host) to the project root folder and make sure `mod_rewrite` is enabled and `AllowOverride All` is set.

For better security, you can point the document root directly to the `app/public` folder.

**nginx**
An `nginx.conf` sample file is included in the project root. Copy it to your nginx `sites-enabled` folder and adjust the `server_name`, the `root` (absolute path to `app/public`) and the `fastcgi_pass` to match your PHP-FPM installation.

```plaintext
server {
    listen 80;
    server_name example.com;
    root "/var/www/myapp/app/public/";
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
```

> [!IMPORTANT]
> The `app/storage` folder and its children must be writable by the web server user. If you will receive uploads, `app/public/uploads` must also be writable.

### Updating from an earlier version
Updating Glowie is as simple as installing it. Just navigate to your application directory and run:

```plaintext
composer update
```

This will update the Glowie core modules (`glowieframework/glowie-core`) to the latest version compatible with your `composer.json`.

To check which version you are running, use:

```plaintext
php firefly version
```

> [!WARNING]
> Glowie follows [Semantic Versioning](https://semver.org) standards, so don't forget to read the [releases changelog](https://github.com/glowieframework/glowie/releases) and be aware of all breaking changes before running any updates.
