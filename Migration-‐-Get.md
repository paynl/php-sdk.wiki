# Migration guide – step-by-step - Order status

## Preconditions

Install the new PHP SDK via Composer:

    composer require paynl/php-sdk

This migration guide is based on the samples available in both the old and the new SDK.

In the old SDK, configuration is loaded via config.php<br>
In the new SDK, configuration is set via the (new) global config/config.global.php

---

## 1. Order status migration (based on old SDK sample get.php)

### 1.1 Use new request class

Add the following at the top of your script:
```php
use PayNL\Sdk\Model\Request\OrderStatusRequest;
```
---

### 1.2 Initialize the request

Add the following statement at the top of the try block:
```php
$request = new OrderCreateRequest($transactionId);
```
---

### 1.3 Change for retrieving the status

Old:
```php
$transaction = \Paynl\Transaction::get($transactionId);
```
New:
```php
$payOrder = $request->start();
```
---

### 1.4 Change result outputs

From:
```php
var_dump($transaction->getData());
```
to:
```php
var_dump($payOrder->getStatusCode());
var_dump($payOrder->getStatusName());
```
---

## Example result

Old
```php
<?php

require_once 'vendor/autoload.php';
require_once 'config.php';

$transactionId = '1234567890X12345';

try {
    /** @var \Paynl\Result\Transaction\Transaction $transaction */
    $transaction = \Paynl\Transaction::get($transactionId);
    var_dump($transaction->getData());

} catch (Exception $exception) {
    echo 'Could not retrieve transaction: ' . $exception->getMessage();
}
```

New:
```php
<?php
require_once 'vendor/autoload.php';

use PayNL\Sdk\Model\Request\OrderStatusRequest;

$transactionId = '1234567890X12345';

try {

    $request = new OrderStatusRequest($transactionId);

    $payOrder = $request->start();
    var_dump($payOrder->getStatusCode());
    var_dump($payOrder->getStatusName());

} catch (Exception $exception) {
    echo 'Could not retrieve transaction: ' . $exception->getMessage();
}
```
