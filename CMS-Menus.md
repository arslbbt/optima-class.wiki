## Menus

> * get array of menus

Example Usage : 
```php
/**
 * @param     string  $menuName   it is the name of menu in CRM
 *
 *
 * @return    array               Data
 */

use optima\models\Cms;

$menu = Cms::menu($menuName);

```
Example Output:

```phparray
Array
(
    [_id] => 5dad78b2b15da748572bcd11
    [name] => Array
        (
            [EN] => Menu
            [NL] => Menu
            [DE] => Menu
        )

    [site_id] => 112
    [agency] => 5abe15f48280de6f6150c895
    [created_by] => 5abe179c8280de702d6fe496
    [created_at] => 2019-10-21T11:21:54+02:00
    [key] => 237
    [menu_items] => Array
        (
            [0] => Array
                (
                    [item] => Array
                        (
                            [title] => Array
                                (
                                    [EN] => PROPERTIES
                                    [NL] => AANBOD
                                    [DE] => EIGENSCHAFTEN
                                )

                            [slug] => Array
                                (
                                    [EN] => ibiza-real-estate
                                    [ES] => /properties
                                    [NL] => ibiza-real-estate
                                    [DE] => hauser-kaufen-ibiza
                                )

                            [id] => 5dad78b2b15da748572bcd11
                        )

                )

        )

    [updated_at] => 2019-12-09T11:19:03+01:00
    [updated_by] => 5abe17258280de6f08659dc6
)

```