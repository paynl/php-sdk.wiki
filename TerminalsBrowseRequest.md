To retrieve all terminals available

```php
use PayNL\Sdk\Model\Request\TerminalsBrowseRequest;

$request = new TerminalsBrowseRequest();
```


<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.  