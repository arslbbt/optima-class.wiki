## CRM System Languages

> * Used mostly to coordinate between System and Active languages for getting data from API response

> * get array of System Languages

Example Usage : 
```php
/**
 * @return    array
 */

use optima\models\Cms;

$system_languges = Cms::SystemLanguages();

```
Example Output:

```phparray
Array
(
    [0] => Array
        (
            [_id] => 56b1d99d2bc1d9c562cedef2
            [for] => System
            [key] => EN
            [value] => Array
                (
                    [en] => English
                    [es_AR] => Inglés
                )

            [status] => Active
            [created_by] => 5623e6cf9d6388636b655866
            [agency] => 56b06e4d2bc1d95f60cedef2
            [updated_by] => 57d2464af06e857a29f365c7
            [internal_key] => EN
        )
)

```