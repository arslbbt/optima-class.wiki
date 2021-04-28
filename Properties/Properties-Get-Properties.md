## Get Properties

> For getting all properties you need to pass extra query param empty in findAll() query params see example usage below

Example Usage : 

```php
/**
 * @param     string  $query                    Send query to get all results according to query
 * @param     string  $wm(optional)             Send true to get attachment from wm server
 * @param     string  $cache (optional)         Send true to get results cached
 * @param     array   $options (optional)       Send options array for customization e.g images_size
 *
 *
 * @return    array                             Data
 */

use optima\models\Properties;

$query = '';
 
$properties = Properties::findAll($query, $wm = false, $cache = false, $options=['images_size'=>1200]);

```