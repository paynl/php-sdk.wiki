### OrderCaptureRequest

```php
use PayNL\Sdk\Model\Request\OrderCaptureRequest;


$request = new OrderCaptureRequest();
```

<hr>

#### Remarks

By using this API, the entire order will be captured.

To partially capture an order you can capture based on 
[amount](https://github.com/paynl/php-sdk/blob/main/samples/OrderCaptureAmount.php) 
or 
[product](https://github.com/paynl/php-sdk/blob/main/samples/OrderCaptureProduct.php).
You can capture an order that has an active reservation (status 95). Reservations are commonly used for CreditCard and Buy now, Pay later payments.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderCapture.php). 