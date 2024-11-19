Use to cancel/void an authorized order

```php
use PayNL\Sdk\Model\Request\OrderVoidRequest;

$request = new OrderVoidRequest();
```


<hr>

#### Remarks

> Cancel an order with an active reservation (status 95), voiding all payments made for that order as well.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderVoid.php). 
