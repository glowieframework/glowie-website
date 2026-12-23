# Sending mail

[toc]

### Introduction
Glowie comes with the **Mailer**, a simple tool to send emails from your application. It supports HTML and plain text messages, views as email templates, CC and BCC recipients, custom headers and file attachments.

The Mailer uses the native PHP `mail()` function. Your server must be able to send emails, through `sendmail` or an SMTP relay set in the `php.ini` file.

> [!IMPORTANT]
> On local environments, `mail()` usually does not send anything. Use a tool like [Mailpit](https://mailpit.axllent.org) or set `sendmail_path` in your `php.ini` to catch the messages.

### Creating a message
Create a new instance of `Glowie\Core\Tools\Mailer`, or use the static `make()` method. All methods that set data return the Mailer itself, so you can chain them.

```php
use Glowie\Core\Tools\Mailer;

$mail = new Mailer();

// or
$mail = Mailer::make();
```

You can also pass an associative array of custom headers to the constructor:

```php
$mail = new Mailer([
    'X-Campaign' => 'newsletter'
]);
```

### Sender and recipients
Set the sender with `setFrom()`. The address is also used in the `Reply-To`, `Return-Path` and `X-Sender` headers. Add recipients with `addTo()`, `addCc()` and `addBcc()`. Call these methods many times to add more than one recipient. The name is optional in all of them.

_Example_
```php
$mail = Mailer::make()
    ->setFrom('no-reply@example.com', 'My App')
    ->addTo('john@example.com', 'John Doe')
    ->addTo('jane@example.com')
    ->addCc('manager@example.com')
    ->addBcc('audit@example.com');
```

To remove all the recipients (To, CC and BCC), use `clearAddresses()`.

> [!NOTE]
> Line breaks are removed from addresses, names and header values, which protects your emails against header injection.

### Sending
Use `send()` with the subject and the message. By default, the message is sent as HTML. The method returns `true` if the email was accepted for delivery, or `false` otherwise.

```php
$sent = $mail->send('Welcome!', '<h1>Welcome to My App</h1><p>Thanks for signing up.</p>');
```

To send a plain text message, set the third argument to `false`:

```php
$mail->send('Welcome!', 'Thanks for signing up.', false);
```

> [!WARNING]
> At least one recipient is required. If no `To` address was added, the Mailer throws an `Exception`.

#### Using a view as template
Use `sendView()` to render a [view](docs/%%version%%/basic-application-modules/views) as the email body. The view path is relative to `app/views`, and the parameters are sent to the view, just like in a controller. The email is always sent as HTML.

_Example_
```php
$mail->sendView('Your order', 'emails/order', [
    'name' => $user->name,
    'order' => $order
]);
```

_app/views/emails/order.phtml_
```html
<h1>Hello, {{ $this->name }}!</h1>
<p>Your order #{{ $this->order->id }} was received.</p>
```

> [!TIP]
> Many email clients do not load external stylesheets. Use inline styles in your email views.

#### Priority
Both `send()` and `sendView()` accept a priority as the last argument. It is set in the `X-Priority` header.

| Constant | Value |
| --- | --- |
| `Mailer::PRIORITY_HIGH` | 1 |
| `Mailer::PRIORITY_NORMAL` | 3 (default) |
| `Mailer::PRIORITY_LOW` | 5 |

```php
$mail->send('Server down!', 'The server is not responding.', false, Mailer::PRIORITY_HIGH);

$mail->sendView('Weekly report', 'emails/report', [], Mailer::PRIORITY_LOW);
```

### Custom headers
Add a header with `addHeader()`. If the content is an array, its values are joined with commas. Use `clearHeaders()` to remove all custom headers.

```php
$mail->addHeader('X-Campaign', 'newsletter')
     ->addHeader('List-Unsubscribe', ['<mailto:unsubscribe@example.com>', '<https://example.com/unsubscribe>']);
```

### Attachments
Attach files with `addAttachment()`, passing the full path of the file. The file MIME type is detected automatically. Use `clearAttachments()` to remove all attachments.

_Example_
```php
$mail->addTo('john@example.com')
     ->addAttachment(storage_path('reports/2024.pdf'))
     ->addAttachment(public_path('uploads/logo.png'))
     ->send('Annual report', '<p>The report is attached.</p>');
```

> [!WARNING]
> If the file does not exist or is not readable, a `Glowie\Core\Exception\FileException` is thrown.

### Sending mail in the background
Sending an email can take some time and slow down your responses. You can send it in a [queue](docs/%%version%%/extra/queues) instead. The base project comes with a `SendMail` job in `app/jobs`:

```php
namespace Glowie\Jobs;

use Glowie\Core\Queue\Job;
use Glowie\Core\Tools\Mailer;

class SendMail extends Job
{
    public function run()
    {
        // Accepts the data as an array or object
        $data = is_array($this->data) ? element($this->data) : $this->data;

        $mail = new Mailer();
        $mail->addTo($data->email);
        $mail->send($data->subject, $data->message);
    }
}
```

Dispatch it with the email data:

```php
use Glowie\Jobs\SendMail;

SendMail::make([
    'email' => 'john@example.com',
    'subject' => 'Welcome!',
    'message' => '<p>Thanks for signing up.</p>'
])->dispatch();
```

The email is sent when the queue is processed with the `php firefly queue` command. See [Queues](docs/%%version%%/extra/queues) to learn more.
