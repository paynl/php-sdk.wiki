````markdown
## Requirements

| SDK version | Minimum PHP version |
| --- | --- |
| 2.x | PHP 8.1 |
| 3.x | PHP 8.3 |

SDK 3.0 has been tested on PHP 8.3, 8.4, 8.5, and 8.6. Enable the cURL and JSON extensions.

## Install with Composer

From your project root, run:

```sh
composer require paynl/php-sdk
```

Composer selects a published SDK version compatible with your project's PHP version and dependencies. To stay on SDK 2.x, run:

```sh
composer require 'paynl/php-sdk:^2.0'
```

## Install from a ZIP file

1. Download the `PayPHPSDKv<version>.zip` asset for your SDK version from the [GitHub releases page](https://github.com/paynl/php-sdk/releases).
2. Extract the archive into your project root. It contains a `vendor` directory.
3. In a PHP file in your project root, load the SDK autoloader:

   ```php
   require __DIR__ . '/vendor/autoload.php';
   ```

## Try a sample

From your project root, copy the minimal order example:

```sh
cp vendor/paynl/php-sdk/samples/OrderCreateMinimal.php .
```

Edit your copy of `OrderCreateMinimal.php`:

1. Set the autoloader path to `require __DIR__ . '/vendor/autoload.php';`.
2. Replace the three `$_REQUEST` assignments with local sandbox values. Set `$username` to your AT-code, `$password` to your API token, and `$serviceId` to your SL-code (sales location code).
3. Set the return URL to the page users should return to after payment.

Open the sample in your local development browser. If the order is created successfully, the page displays the order ID and a payment link. Open the link to continue the test payment.

Keep the edited sample local and out of version control.
````