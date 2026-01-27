# Migration guide – step-by-step - Refund

## Preconditions

Install the new PHP SDK via Composer:

    composer require paynl/php-sdk

This migration guide is based on the samples available in both the old and the new SDK.

In the old SDK, configuration is loaded via config.php<br>
In the new SDK, configuration is set via the (new) global config/config.global.php

---

## 1. Step by Step Refund migration (based on old SDK sample refund.php)

### 1.1 Use new request class

Add the following at the top of your script:
```php
use PayNL\Sdk\Model\Request\TransactionRefundRequest;
```
---

### 1.2 Use new refund request class in the top of your try/catch statement

```php
 $request = new TransactionRefundRequest($transactionId);
```
---

### 1.3 Change refund request statement

From 
```php
$result = \Paynl\Transaction::refund($transactionId);
```
Into
```php
$refund = $request->start();
```
---

### 1.4 Check the status after the refund
 
New:
```php
echo 'getOrderId: ' . $refund->getOrderId() . PHP_EOL;
echo 'getTransactionId: ' . $refund->getTransactionId() . PHP_EOL;
```
---

## 1.5 Example result

Old
```php
<?php

require_once 'vendor/autoload.php';
require_once 'config.php';

$transactionId = $_GET['transactionId'];
try {

    $result = \Paynl\Transaction::refund($transactionId);

} catch (\Paynl\Error\Error $e) {
    echo $e->getMessage();
}
```

New:
```php
<?php

require_once 'vendor/autoload.php';

use PayNL\Sdk\Model\Request\TransactionRefundRequest;

$transactionId = $_GET['transactionId'];

try {
    $request = new TransactionRefundRequest($transactionId);

    $refund = $request->start();

    echo 'Success, values:' . PHP_EOL;
    echo 'getOrderId: ' . $refund->getOrderId() . PHP_EOL;
    echo 'getTransactionId: ' . $refund->getTransactionId() . PHP_EOL;

} catch (Exception $exception) {
    echo 'Could not refund: ' . $exception->getMessage();
}
```
