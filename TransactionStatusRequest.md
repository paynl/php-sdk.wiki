Use to check whether an order has the refund status

```php
use PayNL\Sdk\Model\Request\TransactionStatusRequest;

$request = new TransactionStatusRequest();
```


<hr>

#### Remarks

> This request will always use rest.pay.nl as core, even if a manual core was set.  