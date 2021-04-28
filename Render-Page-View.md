## Render Page View

> * get view of page if found otherwise 404 page will be rendered

Example Usage : 
```php
/**
 * @param    string  $viewObjet          View object mostly send $this
 * @param    string  $viewFilePath       Path of view file to be rendered
 *
 *
 * @return    view                       Render View
 */

use optima\models\Cms;

$page_data = Cms::renderPage($viewObjet,$viewFilePath="404");

```