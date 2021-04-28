## Featured Properties
  
> You need to pass extra query param `featured=true` in findAll() query params see example usage below

Example Usage : 

```php
use optima\models\Properties;

$query = '&featured=true';
 
$properties = Properties::findAll($query);

```