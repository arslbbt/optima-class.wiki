## Sale Properties

> You need to pass extra query param `sale=1` in findAll() query params see example usage below

Example Usage : 

```php
use optima\models\Properties;

$query = '&sale=1';
 
$properties = Properties::findAll($query);

```