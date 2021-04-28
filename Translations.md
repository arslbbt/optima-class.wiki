## Translations

> * Used mostly /messages/{lang}/app.php file

> get array of translations

Example Usage : 

```php
/**
 * @return    array               Data
 */

use optima\models\Cms;

$translations = Cms::getTranslations();

```
Example Output:

```phparray
Array
(
    [beachfront] => Array
        (
            [_id] => Array
                (
                    [$oid] => 5ddcc5abb15da76aee2f5bc2
                )

            [key] => beachfront
            [site_id] => 112
            [value] => Beachfront
            [created_by] => 5abe17258280de6f08659dc6
            [agency] => 5abe15f48280de6f6150c895
            [language] => EN
            [status] => completed
            [created_at] => 2019-11-26T07:26:51+01:00
            [updated_at] => 2019-12-02T12:41:14+01:00
            [updated_by] => 5d49902ab15da74df0537262
        )
)

```