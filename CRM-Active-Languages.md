## CRM Active Languages

> * get array of languages

Example Usage : 
```php
/**
 * @return    array               Data
 */

use optima\models\Cms;

$languages = Cms::languages();

```
Example Output:

```phparray
Array
(
    [0] => Array
        (
            [_id] => 57c67313f06e856b2016ee94
            [title] => English
            [key] => EN
            [agency] => 56b06e4d2bc1d95f60cedef2
            [created_by] => 5623e6cf9d6388636b655866
            [created_at] => 2016-08-31T06:02:59+00:00
            [updated_at] => 2018-02-28T13:04:07+01:00
            [updated_by] => 58a5ab68f06e85b06cb4f6ce
            [site_id] => 9
        )
)

```