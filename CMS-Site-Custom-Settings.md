## Site Custom Settings

> * get array of custom settings

Example Usage : 
```php
/**
 * @return    array               Data
 */

use optima\models\Cms;

$custom_settings = Cms::custom_settings();

```
Example Output:

```phparray
Array
(
    [Instagram] => https://www.instagram.com/ibizaestates/
    [Facebook] => https://www.facebook.com/ibizaestatesnl/
    [Pinterest] => https://nl.pinterest.com/ibizaestates/
    [Youtube] => https://www.youtube.com/channel/UCFfDO1HKlliOBeOO6Lcn-9w/featured
    [Twitter] => https://twitter.com/Ibiza_estates
    [Linkedin] => https://www.linkedin.com/company/ibiza-estates
)

```