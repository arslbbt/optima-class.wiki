## Cache Image

> * get URL of Cached Image

```php
/**
 * @param    string  $url          URL of the Image
 * @param    string  $name         Name of the Image
 * @param    string  $size         Size of Image
 *
 *
 * @return   string                URL
 */

use optima\models\Cms;

$img = Cms::CacheImage($url, $name, $size = 1200);
Example Usage : 
```
Example Output:

>"/uploads/temp/1200_Img"