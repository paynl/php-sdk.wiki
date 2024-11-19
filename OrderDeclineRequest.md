Use to decline a verify-order

```php
use PayNL\Sdk\Model\Request\OrderDeclineRequest;

$request = new OrderDeclineRequest();
```


<hr>

#### Remarks

> Decline an order that is flagged for a risk check by the Verify module, refunding all payments made on this order.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderDecline.php). 