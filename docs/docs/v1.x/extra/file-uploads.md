# File uploads

[toc]

### Introduction
Glowie has the **Uploader** to receive files sent by your users in a safe way. It validates the file size, extension and MIME type, generates unique file names and moves the files to the right folder.

### Preparing the form
To send files, your form must use the `POST` method and the `multipart/form-data` encoding. For multiple files, add brackets to the field name and the `multiple` attribute.

```html
<form method="post" action="{ route('profile-avatar') }" enctype="multipart/form-data">
    { csrf_field }
    <input type="file" name="avatar">
    <input type="file" name="photos[]" multiple>
    <button type="submit">Send</button>
</form>
```

> [!NOTE]
> PHP also limits the upload size with the `upload_max_filesize` and `post_max_size` settings of your `php.ini`.

### Uploading files
Use the `uploader()` helper, or create a new instance of `Glowie\Core\Tools\Uploader`, passing the target directory. The directory is relative to the `app/public` folder, and defaults to `uploads`. It is created if it does not exist.

**Single file**
`uploadSingle()` uploads the file of a field and returns an `UploadedFile` object, or `false` on failure:

```php
public function avatar()
{
    $file = uploader('uploads/avatars')
        ->setExtensions(['jpg', 'jpeg', 'png'])
        ->setMaxFileSize(5)
        ->uploadSingle('avatar');

    if (!$file) {
        return back()->withError('Upload failed.');
    }

    echo $file->name; // generated file name
    echo $file->getURL(true); // https://myapp.com/uploads/avatars/...
}
```

**Multiple files**
`upload()` uploads all files of a field and returns a [Collection](docs/%%version%%/extra/collections) of `UploadedFile` objects, or `false` if any file fails:

```php
$files = uploader('uploads/photos')->setMimes(['image/*'])->upload('photos');

if ($files) {
    foreach ($files as $file) {
        echo $file->getURL();
    }
}
```

The other parameters of `upload()` are:

- `$multiple` - set to `false` to upload only the first file (same as `uploadSingle()`).
- `$deleteOnFail` - if `true`, the files already uploaded are deleted when one of them fails.
- `$skipFailed` - if `true`, the failed files are skipped and the successful ones are returned.

```php
$files = uploader()->upload('photos', true, false, true);
```

### Validation settings
```php
$uploader = uploader('uploads/documents')
    // Allowed extensions (empty allows all)
    ->setExtensions(['pdf', 'docx'])

    // Blocked extensions (default: php, phtml and html)
    ->setBlockedExtensions(['php', 'phtml', 'html', 'exe'])

    // Allowed MIME types, with wildcard support (empty allows all)
    ->setMimes(['application/pdf', 'image/*'])

    // Blocked MIME types (default: PHP and HTML types)
    ->setBlockedMimes(['text/html'])

    // Maximum file size in megabytes (default 2)
    ->setMaxFileSize(10);
```

The MIME type is detected from the file contents, not from the browser information.

> [!WARNING]
> Always restrict the allowed extensions with `setExtensions()`. Never allow users to upload files that can be executed by your server.

### Naming files
By default, files are saved with a unique random name, keeping the original extension. To choose the names yourself, use `setNamingHandler()`. The function receives the original file name, the extension and the file index, and must return the new name.

```php
uploader('uploads')
    ->setNamingHandler(function ($name, $extension, $index) {
        return Util::slug(pathinfo($name, PATHINFO_FILENAME)) . '-' . time() . '.' . $extension;
    })
    ->uploadSingle('document');
```

### Upload errors
When an upload fails, use `getErrors()` to know why. For single uploads it returns an error code. For multiple uploads, it returns an array with the error code of each failed file.

```php
use Glowie\Core\Tools\Uploader;

$uploader = uploader('uploads');
$file = $uploader->setExtensions(['jpg'])->uploadSingle('photo');

if (!$file) {
    switch ($uploader->getErrors()) {
        case Uploader::ERR_FILE_NOT_SELECTED:
            $message = 'Please choose a file.';
            break;
        case Uploader::ERR_MAX_SIZE_EXCEEDED:
        case Uploader::ERR_MAX_INI_SIZE_EXCEEDED:
            $message = 'The file is too big.';
            break;
        case Uploader::ERR_EXTENSION_NOT_ALLOWED:
            $message = 'This file type is not allowed.';
            break;
        default:
            $message = 'Upload failed, please try again.';
    }
}
```

| Constant | Code | Description |
| --- | --- | --- |
| `ERR_UPLOAD_SUCCESS` | 0 | The upload succeeded. |
| `ERR_MAX_INI_SIZE_EXCEEDED` | 1 | The file exceeds the `upload_max_filesize` of `php.ini`. |
| `ERR_MAX_SIZE_EXCEEDED` | 2 | The file exceeds the maximum size. |
| `ERR_PARTIAL_UPLOAD` | 3 | The file was only partially uploaded. |
| `ERR_FILE_NOT_SELECTED` | 4 | No file was sent. |
| `ERR_NO_TMP_DIR` | 6 | The server temporary folder is missing. |
| `ERR_NO_WRITE_PERMISSIONS` | 7 | The file could not be written to the disk. |
| `ERR_EXTENSION` | 8 | A PHP extension stopped the upload. |
| `ERR_UPLOAD_ERROR` | 9 | The file could not be moved to the target folder. |
| `ERR_EXTENSION_NOT_ALLOWED` | 10 | The extension or MIME type is not allowed. |

### Working with uploaded files
`UploadedFile` objects are [Elements](docs/%%version%%/forms-and-data/element) with the following properties:

| Property | Description |
| --- | --- |
| `name` | The file name on the server. |
| `original_name` | The original file name sent by the user (sanitized). |
| `url` | The file path relative to `app/public`. |
| `full_url` | The absolute URL of the file. |
| `path` | The absolute path of the file on the server. |
| `type` | The MIME type. |
| `extension` | The file extension. |
| `size` | The file size in bytes. |
| `size_string` | The file size in a readable format, like `1.50 MB`. |

And the following methods:

```php
$file->getName(); // file name on the server
$file->getName(true); // original file name
$file->getURL(); // relative URL
$file->getURL(true); // absolute URL
$file->isMime('image/*'); // checks the MIME type (accepts an array)
$file->getContents(); // file contents
$file->getDimensions(); // [width, height] of images, or false
$file->getLocation(); // absolute path

$file->move(storage_path('private')); // moves the file
$copy = $file->copy(storage_path('backup'), 'copy.pdf'); // copies the file, returns a new UploadedFile
$file->delete(); // deletes the file
```

> [!TIP]
> Files in `app/public` can be accessed by anyone with the URL. To keep private files (like documents), move them to a folder inside `app/storage` and serve them through a controller with `response()->setFile()`.

### Getting files without uploading
To read the files of a request without saving them, use `getFile()` and `getFiles()` of the [Request](docs/%%version%%/basic-application-modules/request). They return `UploadedFile` objects pointing to the temporary files.

```php
$file = $this->request->getFile('csv');
$lines = explode(PHP_EOL, $file->getContents());
```
