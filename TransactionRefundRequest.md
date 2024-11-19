To refund an order

```php
use PayNL\Sdk\Model\Request\TransactionRefundRequest;

$request = new TransactionRefundRequest();
```


<hr>

#### Remarks

> This request will always use rest.pay.nl as core, even if a manual core was set.  

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/TransactionRefund.php). 