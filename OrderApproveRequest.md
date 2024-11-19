Use to approve a verify-order

```php
use PayNL\Sdk\Model\Request\OrderApproveRequest;

$request = new OrderApproveRequest();
```


<hr>

#### Remarks

> Approve an order that is flagged for a risk check by the Verify module, continuing the regular order flow.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/OrderApprove.php). 