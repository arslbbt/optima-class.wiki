## Page/Post Custom Settings

> * get array of page/post custom settings

Example Usage : 
```php
/**
 * @param     array  $page_data['custom_settings'] OR $post['custom_settings']
 *
 *
 * @return    array               Data
 */

use optima\models\Cms;

/* For page */
$page_custom_settings = Cms::custom_settings($page_data['custom_settings']);

/* For post */
$post_custom_settings = Cms::custom_settings($post['custom_settings']);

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