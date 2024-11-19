Retrieve the complete configuration of a sales location. For example all available payment methods and cores. 

```php
use PayNL\Sdk\Model\Request\ServiceGetConfigRequest;

$request = new Config();

```

<hr>

#### Remarks

> This request will always use core rest.pay.nl even if a manual core was set.  

> Pay. advices strongly to store the retrieved information, and only retrieve updates when needed.

> Besides payment information, this function also holds information about the available cores.

More information on using cores: [here](Multicore).

For an example, see: [here](https://github.com/paynl/php-sdk/blob/main/samples/ServiceGetConfig.php). 
