# Accounting.BillPaymentRuns

## Overview

### Available Operations

* [list](#list) - List Bill Payment Runs
* [create](#create) - Create Bill Payment Run
* [get](#get) - Get Bill Payment Run
* [delete](#delete) - Delete Bill Payment Run

## list

List Bill Payment Runs

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentRunsAll" method="get" path="/accounting/bill-payment-runs" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Operations;

$sdk = Unify\Apideck::builder()
    ->setConsumerId('test-consumer')
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\AccountingBillPaymentRunsAllRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    passThrough: [
        'search' => 'San Francisco',
    ],
    fields: 'id,updated_at',
);

$responses = $sdk->accounting->billPaymentRuns->list(
    request: $request
);


foreach ($responses as $response) {
    if ($response->httpMeta->response->getStatusCode() === 200) {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\AccountingBillPaymentRunsAllRequest](../../Models/Operations/AccountingBillPaymentRunsAllRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\AccountingBillPaymentRunsAllResponse](../../Models/Operations/AccountingBillPaymentRunsAllResponse.md)**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| Errors\BadRequestResponse       | 400                             | application/json                |
| Errors\UnauthorizedResponse     | 401                             | application/json                |
| Errors\PaymentRequiredResponse  | 402                             | application/json                |
| Errors\NotFoundResponse         | 404                             | application/json                |
| Errors\MethodNotAllowedResponse | 405                             | application/json                |
| Errors\UnprocessableResponse    | 422                             | application/json                |
| Errors\APIException             | 4XX, 5XX                        | \*/\*                           |

## create

Record one payment from one bank account that settles many bills, possibly of different suppliers. The API records the payment in the accounting system and does not start a bank transfer. A run cannot be changed after it is created, only deleted.

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentRunsAdd" method="post" path="/accounting/bill-payment-runs" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Components;
use Apideck\Unify\Models\Operations;
use Apideck\Unify\Utils;

$sdk = Unify\Apideck::builder()
    ->setConsumerId('test-consumer')
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\AccountingBillPaymentRunsAddRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    billPaymentRunCreateInput: new Components\BillPaymentRunCreateInput(
        account: new Components\BillPaymentRunCreateInputBankAccount(
            id: '123456',
        ),
        transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
        reference: '123456',
        payments: [
            new Components\BillPaymentRunPaymentCreateInput(
                billId: '53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11',
                amount: 49.99,
            ),
        ],
        passThrough: [
            new Components\PassThroughBody(
                serviceId: '<id>',
                extendPaths: [
                    new Components\ExtendPaths(
                        path: '$.nested.property',
                        value: [
                            'TaxClassificationRef' => [
                                'value' => 'EUC-99990201-V1-00020000',
                            ],
                        ],
                    ),
                ],
            ),
        ],
    ),
);

$response = $sdk->accounting->billPaymentRuns->create(
    request: $request
);

if ($response->createBillPaymentRunResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\AccountingBillPaymentRunsAddRequest](../../Models/Operations/AccountingBillPaymentRunsAddRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\AccountingBillPaymentRunsAddResponse](../../Models/Operations/AccountingBillPaymentRunsAddResponse.md)**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| Errors\BadRequestResponse       | 400                             | application/json                |
| Errors\UnauthorizedResponse     | 401                             | application/json                |
| Errors\PaymentRequiredResponse  | 402                             | application/json                |
| Errors\NotFoundResponse         | 404                             | application/json                |
| Errors\MethodNotAllowedResponse | 405                             | application/json                |
| Errors\UnprocessableResponse    | 422                             | application/json                |
| Errors\APIException             | 4XX, 5XX                        | \*/\*                           |

## get

Get Bill Payment Run

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentRunsOne" method="get" path="/accounting/bill-payment-runs/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Operations;

$sdk = Unify\Apideck::builder()
    ->setConsumerId('test-consumer')
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\AccountingBillPaymentRunsOneRequest(
    id: '<id>',
    serviceId: 'salesforce',
    companyId: '12345',
    fields: 'id,updated_at',
);

$response = $sdk->accounting->billPaymentRuns->get(
    request: $request
);

if ($response->getBillPaymentRunResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\AccountingBillPaymentRunsOneRequest](../../Models/Operations/AccountingBillPaymentRunsOneRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\AccountingBillPaymentRunsOneResponse](../../Models/Operations/AccountingBillPaymentRunsOneResponse.md)**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| Errors\BadRequestResponse       | 400                             | application/json                |
| Errors\UnauthorizedResponse     | 401                             | application/json                |
| Errors\PaymentRequiredResponse  | 402                             | application/json                |
| Errors\NotFoundResponse         | 404                             | application/json                |
| Errors\MethodNotAllowedResponse | 405                             | application/json                |
| Errors\UnprocessableResponse    | 422                             | application/json                |
| Errors\APIException             | 4XX, 5XX                        | \*/\*                           |

## delete

Delete Bill Payment Run

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentRunsDelete" method="delete" path="/accounting/bill-payment-runs/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Operations;

$sdk = Unify\Apideck::builder()
    ->setConsumerId('test-consumer')
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\AccountingBillPaymentRunsDeleteRequest(
    id: '<id>',
    serviceId: 'salesforce',
    companyId: '12345',
);

$response = $sdk->accounting->billPaymentRuns->delete(
    request: $request
);

if ($response->deleteBillPaymentRunResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                              | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                             | [Operations\AccountingBillPaymentRunsDeleteRequest](../../Models/Operations/AccountingBillPaymentRunsDeleteRequest.md) | :heavy_check_mark:                                                                                                     | The request object to use for the request.                                                                             |

### Response

**[?Operations\AccountingBillPaymentRunsDeleteResponse](../../Models/Operations/AccountingBillPaymentRunsDeleteResponse.md)**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| Errors\BadRequestResponse       | 400                             | application/json                |
| Errors\UnauthorizedResponse     | 401                             | application/json                |
| Errors\PaymentRequiredResponse  | 402                             | application/json                |
| Errors\NotFoundResponse         | 404                             | application/json                |
| Errors\MethodNotAllowedResponse | 405                             | application/json                |
| Errors\UnprocessableResponse    | 422                             | application/json                |
| Errors\APIException             | 4XX, 5XX                        | \*/\*                           |