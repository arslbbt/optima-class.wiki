## Get Slugs

> * get array of all slugs

Example Usage : 
```php
/**
 * @param    string  $name          Name is type for getting slugs e.g "page"
 *
 *
 * @return    array                 User Data
 */

use optima\models\Cms;

$cms_model = Cms::Slugs($name)

```
Example Output:

```phparray
Array
(
    [0] => Array
        (
            [type] => page
            [slug] => home
            [slug_all] => Array
                (
                    [EN] => home
                    [ES] => home
                    [NL] => home
                    [DE] => home
                )

        )

)
```