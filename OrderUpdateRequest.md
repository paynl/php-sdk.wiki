It is possible to update an order after it was created.

```php

$request = new OrderUpdateRequest();

```

<hr>

### Remarks


Conditions are:
> order must be of type fastCheckout.  

> only the fields reference and description can be updated.  

> the fields must be null, and can only be updated once.