## Site Settings

> * get array of settings

Example Usage : 
```php
/**
 * @return    array               Data
 */

use optima\models\Cms;

$settings = Cms::settings();

```
Example Output:

```phparray
Array
(
    [_id] => 5dc512f1b15da70f29012cd1
    [number_custom_settings] => 5
    [custom_settings] => Array
        (
            [0] => Array
                (
                    [type] => input
                    [key] => facebook
                    [value] => https://www.facebook.com/xxxx/
                )

            [1] => Array
                (
                    [type] => input
                    [key] => mail
                    [value] => INFO@xxxx.COMs
                )
        )

    [template_url] => 
    [general_settings] => Array
        (
            [site_title] => 3SA Estate
            [admin_email] => admin@xxx.optimasit.com
            [show_watermark] => 1
        )

    [site_id] => 120
    [agency] => 5d971b78b15da701ad5a2023
    [created_by] => 5d971ce2b15da706776bb1f9
    [created_at] => 2019-11-08T08:02:09+01:00
    [frontend_settings] => Array
        (
            [0] => Array
                (
                    [setting_key] => 
                    [type] => other
                )

        )

    [header] => Array
        (
            [logo] => Array
                (
                    [name] => 3sa_logga_koppar (2).png
                )

        )

    [updated_at] => 2019-11-14T09:09:51+01:00
    [updated_by] => 5d971c9ab15da7278c205eb8
)

```