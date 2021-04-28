## Categories

> * get array of Categories (Created in CMS)

Example Usage : 
```php
/**
 * @return    array
 */

use optima\models\Cms;

$categories = Cms::Categories();

```
Example Output:

```phparray
Array
(
    [0] => Array
        (
            [_id] => 5dfb781db15da710393fd437
            [type] => category
            [name] => test
            [slug] => test-slug
            [desc] => test desc
            [site_id] => 112
            [agency] => 5abe15f48280de6f6150c895
            [created_by] => 5abe17258280de6f08659dc6
            [created_at] => 2019-12-19T14:16:13+01:00
        )

)
```