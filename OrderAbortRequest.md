Use to abort a pending order

```php
use PayNL\Sdk\Model\Request\OrderAbortRequest;

$request = new OrderAbortRequest();
```


<hr>

#### Remarks

> Abort an order, halting the regular order flow and voiding any payment attempts made to fulfill this order.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderAbort.php). 