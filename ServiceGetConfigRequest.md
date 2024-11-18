To retrieve payment information for your sales location.

```php
use PayNL\Sdk\Model\Request\OrderCreateRequest;

$request = new OrderCreateRequest();
```

<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.  

> Pay. advices strongly to store the retrieved information, and only retrieve updates when needed.

> Besides payment information, this function also holds information about the available cores.

More information on using cores: [here](Multicore)