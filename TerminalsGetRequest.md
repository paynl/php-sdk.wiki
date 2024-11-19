To retrieve a single terminal, with detailed information

```php
use PayNL\Sdk\Model\Request\TerminalsGetRequest;

$request = new TerminalsGetRequest();
```


<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.  

> Pay. advices strongly to store the retrieved information, and only retrieve updates when needed.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/TerminalsGet.php). 