# HTTP requests

[toc]

### Introduction
Applications often need to talk to other services: payment gateways, external APIs or webhooks. Glowie has the **Crawler**, a fluent HTTP client built on top of cURL, to make these requests easily.

> [!NOTE]
> The Crawler requires the PHP `curl` extension.

### Making requests
Use the `http()` helper, or create a new instance of `Glowie\Core\Tools\Crawler`. Then call the method of the HTTP verb you want, passing the URL and, optionally, the data.

```php
use Glowie\Core\Tools\Crawler;

$response = http()->get('https://api.example.com/users');
$response = Crawler::make()->post('https://api.example.com/users', ['name' => 'Glowie']);
```

Available methods: `get()`, `post()`, `put()`, `patch()`, `delete()`, `head()` and `options()`. You can also use `request($url, $method, $data)` with any method.

For `GET` requests, the data is added to the query string:

```php
// https://api.example.com/users?page=2&limit=10
$response = http()->get('https://api.example.com/users', ['page' => 2, 'limit' => 10]);
```

### Handling responses
Requests return an `HttpResponse` object, or `false` if the connection failed (like a timeout or an invalid host). The response is an [Element](docs/%%version%%/forms-and-data/element) with the following methods:

```php
$response = http()->get('https://api.example.com/users/1');

if ($response && $response->isSuccessful()) {
    $response->getStatusCode(); // 200
    $response->getBody(); // raw response body
    $response->getJson(); // JSON body as an Element
    $response->getJson('data.name'); // a key of the JSON body
    $response->getHeaders(); // Element with the response headers
    $response->getHeader('Content-Type');
    $response->hasHeader('X-RateLimit-Remaining');
    $response->getRequestUrl(); // the requested URL
    $response->getRequestBody(); // the data sent
}
```

You can also read these properties: `status`, `success` (status 2xx), `failed` (status 4xx or 5xx), `type` (content type), `body`, `json`, `headers` and `redirects`.

> [!IMPORTANT]
> Responses with error status codes (4xx and 5xx) are still returned as `HttpResponse` objects. Always check `isSuccessful()` or the status code before using the response.

### Sending data
By default, data is sent as `multipart/form-data`. To change the body format, use:

```php
// JSON body
http()->asJson()->post('https://api.example.com/users', ['name' => 'Glowie']);

// URL-encoded form body
http()->asForm()->post('https://api.example.com/login', ['user' => 'glowie', 'password' => 'secret']);

// Multipart (default)
http()->asMultipart()->post('https://api.example.com/upload', $data);

// Any content type, with a raw string body
http()->setContentType('text/xml')->post('https://api.example.com/xml', $xml);
```

Arrays, Elements and Collections are encoded automatically.

To tell the server you expect JSON back, use `acceptJson()`, or `setAccept()` for other types:

```php
$response = http()->acceptJson()->asJson()->post($url, $data);
```

### Uploading files
To send files, use `addFile()` with the field name and the file path. You can also give the MIME type and the file name. Call it many times with the same field name to send multiple files.

```php
$response = http()
    ->addFile('document', storage_path('reports/report.pdf'))
    ->addFile('photos', '/path/to/photo1.jpg', 'image/jpeg', 'beach.jpg')
    ->addFile('photos', '/path/to/photo2.jpg')
    ->post('https://api.example.com/upload', ['description' => 'My files']);
```

To remove the files, use `clearFiles()`, or `clearFiles('photos')` for a single field.

### Headers and authentication
```php
// Headers passed to the helper or constructor
$client = http(['X-Api-Key' => 'my-key']);

// Adds a header
http()->addHeader('X-Custom', 'value');

// Replaces all headers
http()->setHeaders(['X-Api-Key' => 'my-key', 'X-Version' => '2']);

// Removes all headers
http()->clearHeaders();

// Basic authentication
http()->setAuthorization('username', 'password');

// Bearer token
http()->setBearer($token);

// Cookies
http()->addCookie('session', 'abc123');
http()->clearCookies();
```

### Base URL
When you make many requests to the same API, set a base URL. Then use relative paths (without a leading slash) in your requests:

```php
$api = http()->baseUrl('https://api.example.com/v1')->setBearer($token)->acceptJson();

$users = $api->get('users');
$user = $api->get('users/1');
```

### Request options
```php
// Connection timeout in seconds (default 30)
http()->setTimeout(10);

// Disables following redirects
http()->noRedirects();

// Disables SSL certificate verification (avoid in production)
http()->bypassVerification();
```

### Retrying requests
To retry failed requests, use `retry()` with the maximum number of attempts and the delay between them in milliseconds. A request fails when the connection fails or the status code is not 2xx.

```php
$response = http()->retry(3, 500)->get('https://api.example.com/unstable');
```

### Throwing errors
By default, failed requests return `false` (connection errors) or the error response. To throw a `Glowie\Core\Exception\RequestException` instead, use `throwOnError()`:

```php
use Glowie\Core\Exception\RequestException;

try {
    $response = http()->throwOnError()->get('https://api.example.com/users');
} catch (RequestException $e) {
    $e->getURL(); // the requested URL
    $e->getResponse(); // the HttpResponse, or false
    $e->getMessage();
}
```

### Progress
To follow the progress of large downloads or uploads, set a function with `onDownloadProgress()` or `onUploadProgress()`. It receives the percentage, the transferred size and the total size in bytes.

```php
http()
    ->onDownloadProgress(function ($percentage, $downloaded, $total) {
        echo "Downloaded: $percentage%\n";
    })
    ->get('https://example.com/large-file.zip');
```
