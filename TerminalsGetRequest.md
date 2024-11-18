To retrieve a single terminal, with detailed information

```php
use PayNL\Sdk\Model\Request\TerminalsGetRequest;

$request = new TerminalsGetRequest();
```


<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.  