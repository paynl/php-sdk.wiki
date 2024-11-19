To retrieve all terminals available

```php
use PayNL\Sdk\Model\Request\TerminalsBrowseRequest;

$request = new TerminalsBrowseRequest();
```


<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.
  
> Pay. advices strongly to store the retrieved information, and only retrieve updates when needed.

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/TerminalsBrowse.php). 