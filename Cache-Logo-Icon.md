## Cache Logo Icon

> * get URL of Cached Logo

Example Usage : 
```php
/**
 * @param    string  $name         Name of the Image
 *
 *
 * @return   string                URL
 */

use optima\models\Cms;

$logo = Cms::iconLogo($name);

```
Example Output:

>"https://images.optima-crm.com/uploads/cms_settings/5da80e18b15da74656087ca5/logo12345"