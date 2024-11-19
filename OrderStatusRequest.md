### OrderStatusRequest

Example:
```php
use PayNL\Sdk\Model\Request\OrderStatusRequest;


$request = new OrderStatusRequest();
```

<hr>

#### Remarks

> This request will always use core CONFIG::TGU1 (connect.pay), even if a manual core was set.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderStatus.php). 