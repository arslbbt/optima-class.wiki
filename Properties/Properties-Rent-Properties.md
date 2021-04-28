## Rent Properties
  
> You need to pass extra query param `rent=1` in findAll() query params see example usage below

Example Usage : 

```php
use optima\models\Properties;

$query = '&rent=1';
 
$properties = Properties::findAll($query);

```