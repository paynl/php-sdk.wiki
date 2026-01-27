# Migration guide – step-by-step - Capture

## Preconditions

Install the new PHP SDK via Composer:

    composer require paynl/php-sdk

This migration guide is based on the samples available in both the old and the new SDK.

In the old SDK, configuration is loaded via config.php<br>
In the new SDK, configuration is set via the (new) global config/config.global.php

This migration uses OrderCaptureRequest. To capture bases on amount or products,
use [OrderCaptureAmount](https://github.com/paynl/php-sdk/blob/main/samples/OrderCaptureAmount.php) or
[OrderCaptureProduct](https://github.com/paynl/php-sdk/blob/main/samples/OrderCaptureProduct.php).

---

## 1. Step by Step Capture migration (based on old SDK sample capture.php)

### 1.1 Use new request class

Add the following at the top of your script:
```php
use PayNL\Sdk\Model\Request\OrderCaptureRequest;
```

### 1.2 Use new capture request class in the top of your try/catch statement

```php
$orderCaptureRequest = new OrderCaptureRequest($transactionId);
```

### 1.3 Change capture request statement

From
```php
$result = \Paynl\Transaction::capture($transactionId);
```
Into
```php
$payOrder = $orderCaptureRequest->start();
```

### 1.4 Check the status after the capture

New:
```php
echo 'getOrderId: ' . $payOrder->getOrderId() . PHP_EOL;
echo 'getDescription: ' . $payOrder->getDescription() . PHP_EOL;
echo 'getAmount: ' . $payOrder->getAmount() . PHP_EOL;
```
---

### 1.5 Update exception handling

Note: \Paynl\Error\Error no longer exists in the new SDK.

Old:
```php
    catch (\Paynl\Error\Error $e)
```
New:
```php
    catch (PayException $e)
```
(optional)
```php
    catch (\Exception $e)
```
---

## 1.6 Example result

Old
```php
<?php

require_once 'vendor/autoload.php';
require_once 'config.php';

$transactionId = $_GET['transactionId'];

$articleId = '1';
$quantityToBeCaptured = '1';
$products[$articleId] = $quantityToBeCaptured;

try {
    $result = \Paynl\Transaction::capture($transactionId);
} catch (\Paynl\Error\Error $e) {
    echo $e->getMessage();
}
```

New:
```php
<?php

require_once 'vendor/autoload.php';

use PayNL\Sdk\Model\Request\OrderCaptureRequest;

$transactionId = $_GET['transactionId'] ?? '';

$articleId = '1';
$quantityToBeCaptured = '1';
$products[$articleId] = $quantityToBeCaptured;

try
{
    $orderCaptureRequest = new OrderCaptureRequest($transactionId);

    $payOrder = $orderCaptureRequest->start();

    echo 'getOrderId: ' . $payOrder->getOrderId() . PHP_EOL;
    echo 'getDescription: ' . $payOrder->getDescription() . PHP_EOL;
    echo 'getAmount: ' . $payOrder->getAmount() . PHP_EOL;


} catch (\Paynl\Error\Error $e) {
    echo $e->getMessage();
}

```
