# Accounting.BillPayments

## Overview

### Available Operations

* [list](#list) - List Bill Payments
* [create](#create) - Create Bill Payment
* [get](#get) - Get Bill Payment
* [update](#update) - Update Bill Payment
* [delete](#delete) - Delete Bill Payment
* [createBatch](#createbatch) - Create Bill Payments in batch

## list

List Bill Payments

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsAll" method="get" path="/accounting/bill-payments" -->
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

$request = new Operations\AccountingBillPaymentsAllRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    filter: new Components\PaymentsFilter(
        updatedSince: Utils\Utils::parseDateTime('2020-09-30T07:43:32.000Z'),
        invoiceId: '123',
    ),
    sort: new Components\PaymentsSort(
        by: Components\PaymentsSortBy::UpdatedAt,
        direction: Components\SortDirection::Desc,
    ),
    passThrough: [
        'search' => 'San Francisco',
    ],
    fields: 'id,updated_at',
);

$responses = $sdk->accounting->billPayments->list(
    request: $request
);


foreach ($responses as $response) {
    if ($response->httpMeta->response->getStatusCode() === 200) {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\AccountingBillPaymentsAllRequest](../../Models/Operations/AccountingBillPaymentsAllRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\AccountingBillPaymentsAllResponse](../../Models/Operations/AccountingBillPaymentsAllResponse.md)**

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

Create Bill Payment

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsAdd" method="post" path="/accounting/bill-payments" -->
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

$request = new Operations\AccountingBillPaymentsAddRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    idempotencyKey: 'your-unique-key-per-create',
    billPayment: new Components\BillPaymentInput(
        currency: Components\Currency::Usd,
        currencyRate: 0.69,
        totalAmount: 49.99,
        reference: '123456',
        paymentMethod: 'cash',
        paymentMethodReference: '123456',
        paymentMethodId: '12345',
        account: new Components\LinkedLedgerAccount(
            id: '123456',
            nominalCode: 'N091',
            code: '453',
        ),
        transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
        supplier: new Components\LinkedSupplierInput(
            id: '12345',
            displayName: 'Windsurf Shop',
            address: new Components\Address(
                id: '123',
                type: Components\Type::Primary,
                string: '25 Spring Street, Blackburn, VIC 3130',
                name: 'HQ US',
                line1: 'Main street',
                line2: 'apt #',
                line3: 'Suite #',
                line4: 'delivery instructions',
                streetNumber: '25',
                city: 'San Francisco',
                state: 'CA',
                postalCode: '94104',
                country: 'US',
                latitude: '40.759211',
                longitude: '-73.984638',
                county: 'Santa Clara',
                contactName: 'Elon Musk',
                salutation: 'Mr',
                phoneNumber: '111-111-1111',
                fax: '122-111-1111',
                email: 'elon@musk.com',
                website: 'https://elonmusk.com',
                notes: 'Address notes or delivery instructions.',
                rowVersion: '1-12345',
            ),
        ),
        companyId: '12345',
        reconciled: true,
        status: Components\PaymentStatus::Authorised,
        type: Components\BillPaymentType::AccountsPayable,
        allocations: [
            new Components\BillPaymentAllocations(
                id: '12345',
                type: Components\BillPaymentAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
            new Components\BillPaymentAllocations(
                id: '12345',
                type: Components\BillPaymentAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
            new Components\BillPaymentAllocations(
                id: '12345',
                type: Components\BillPaymentAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
        ],
        note: 'Some notes about this transaction',
        number: '123456',
        trackingCategories: [
            new Components\LinkedTrackingCategory(
                id: '123456',
                name: 'New York',
            ),
        ],
        customFields: [
            new Components\CustomField1(
                id: '2389328923893298',
                name: 'employee_level',
                description: 'Employee Level',
                value: 'Uses Salesforce and Marketo',
            ),
            new Components\CustomField1(
                id: '2389328923893298',
                name: 'employee_level',
                description: 'Employee Level',
                value: 'Uses Salesforce and Marketo',
            ),
            new Components\CustomField1(
                id: '2389328923893298',
                name: 'employee_level',
                description: 'Employee Level',
                value: 'Uses Salesforce and Marketo',
            ),
        ],
        rowVersion: '1-12345',
        displayId: '123456',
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
                    new Components\ExtendPaths(
                        path: '$.nested.property',
                        value: [
                            'TaxClassificationRef' => [
                                'value' => 'EUC-99990201-V1-00020000',
                            ],
                        ],
                    ),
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

$response = $sdk->accounting->billPayments->create(
    request: $request
);

if ($response->createBillPaymentResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\AccountingBillPaymentsAddRequest](../../Models/Operations/AccountingBillPaymentsAddRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\AccountingBillPaymentsAddResponse](../../Models/Operations/AccountingBillPaymentsAddResponse.md)**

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

Get Bill Payment

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsOne" method="get" path="/accounting/bill-payments/{id}" -->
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

$request = new Operations\AccountingBillPaymentsOneRequest(
    id: '<id>',
    serviceId: 'salesforce',
    companyId: '12345',
    fields: 'id,updated_at',
);

$response = $sdk->accounting->billPayments->get(
    request: $request
);

if ($response->getBillPaymentResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                 | [Operations\AccountingBillPaymentsOneRequest](../../Models/Operations/AccountingBillPaymentsOneRequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |

### Response

**[?Operations\AccountingBillPaymentsOneResponse](../../Models/Operations/AccountingBillPaymentsOneResponse.md)**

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

## update

Update Bill Payment

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsUpdate" method="patch" path="/accounting/bill-payments/{id}" -->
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

$request = new Operations\AccountingBillPaymentsUpdateRequest(
    id: '<id>',
    serviceId: 'salesforce',
    billPaymentUpdateInput: new Components\BillPaymentUpdateInput(
        currency: Components\Currency::Usd,
        currencyRate: 0.69,
        totalAmount: 49.99,
        reference: '123456',
        paymentMethod: 'cash',
        paymentMethodReference: '123456',
        paymentMethodId: '12345',
        account: new Components\LinkedLedgerAccount(
            id: '123456',
            nominalCode: 'N091',
            code: '453',
        ),
        transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
        supplier: new Components\LinkedSupplierInput(
            id: '12345',
            displayName: 'Windsurf Shop',
            address: new Components\Address(
                id: '123',
                type: Components\Type::Primary,
                string: '25 Spring Street, Blackburn, VIC 3130',
                name: 'HQ US',
                line1: 'Main street',
                line2: 'apt #',
                line3: 'Suite #',
                line4: 'delivery instructions',
                streetNumber: '25',
                city: 'San Francisco',
                state: 'CA',
                postalCode: '94104',
                country: 'US',
                latitude: '40.759211',
                longitude: '-73.984638',
                county: 'Santa Clara',
                contactName: 'Elon Musk',
                salutation: 'Mr',
                phoneNumber: '111-111-1111',
                fax: '122-111-1111',
                email: 'elon@musk.com',
                website: 'https://elonmusk.com',
                notes: 'Address notes or delivery instructions.',
                rowVersion: '1-12345',
            ),
        ),
        companyId: '12345',
        reconciled: true,
        status: Components\PaymentStatus::Authorised,
        type: Components\BillPaymentUpdateInputBillPaymentType::AccountsPayable,
        allocations: [
            new Components\BillPaymentUpdateInputAllocations(
                id: '12345',
                type: Components\BillPaymentUpdateInputAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
            new Components\BillPaymentUpdateInputAllocations(
                id: '12345',
                type: Components\BillPaymentUpdateInputAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
            new Components\BillPaymentUpdateInputAllocations(
                id: '12345',
                type: Components\BillPaymentUpdateInputAllocationType::Bill,
                amount: 49.99,
                allocationId: '123456',
            ),
        ],
        note: 'Some notes about this transaction',
        number: '123456',
        trackingCategories: null,
        customFields: [
            new Components\CustomField1(
                id: '2389328923893298',
                name: 'employee_level',
                description: 'Employee Level',
                value: 'Uses Salesforce and Marketo',
            ),
        ],
        rowVersion: '1-12345',
        displayId: '123456',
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

$response = $sdk->accounting->billPayments->update(
    request: $request
);

if ($response->updateBillPaymentResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\AccountingBillPaymentsUpdateRequest](../../Models/Operations/AccountingBillPaymentsUpdateRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\AccountingBillPaymentsUpdateResponse](../../Models/Operations/AccountingBillPaymentsUpdateResponse.md)**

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

Delete Bill Payment

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsDelete" method="delete" path="/accounting/bill-payments/{id}" -->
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

$request = new Operations\AccountingBillPaymentsDeleteRequest(
    id: '<id>',
    serviceId: 'salesforce',
);

$response = $sdk->accounting->billPayments->delete(
    request: $request
);

if ($response->deleteBillPaymentResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\AccountingBillPaymentsDeleteRequest](../../Models/Operations/AccountingBillPaymentsDeleteRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\AccountingBillPaymentsDeleteResponse](../../Models/Operations/AccountingBillPaymentsDeleteResponse.md)**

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

## createBatch

Create multiple bill payments in a single request. Each item is processed independently, so some may be created while others fail; the response returns `200` with one result per item, in the order the items were sent. The maximum number of items accepted per request depends on the connector. Each item is recorded separately from the others, and the accounting system can record one item as more than one payment. Use a [bill payment](https://developers.apideck.com/apis/accounting/reference#tag/Bill-Payments) for one payment to one supplier. When many bills are paid as one bank transaction and you read the reconciled state of that one transaction, use [Bill Payment Runs](https://developers.apideck.com/apis/accounting/reference#tag/Bill-Payment-Runs).

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.billPaymentsBatchAdd" method="post" path="/accounting/bill-payments/batch" -->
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

$request = new Operations\AccountingBillPaymentsBatchAddRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    batchBillPaymentsRequest: new Components\BatchBillPaymentsRequest(
        items: [
            new Components\BatchBillPaymentsRequestItems(
                ref: 'item-1',
                data: new Components\BillPaymentCreateInput(
                    currency: Components\Currency::Usd,
                    currencyRate: 0.69,
                    totalAmount: 49.99,
                    reference: '123456',
                    paymentMethod: 'cash',
                    paymentMethodReference: '123456',
                    paymentMethodId: '12345',
                    account: new Components\LinkedLedgerAccount(
                        id: '123456',
                        name: 'Bank account',
                        nominalCode: 'N091',
                        code: '453',
                        parentId: '123456',
                        displayId: '123456',
                    ),
                    transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
                    supplier: new Components\LinkedSupplierInput(
                        id: '12345',
                        displayName: 'Windsurf Shop',
                        address: new Components\Address(
                            id: '123',
                            type: Components\Type::Primary,
                            string: '25 Spring Street, Blackburn, VIC 3130',
                            name: 'HQ US',
                            line1: 'Main street',
                            line2: 'apt #',
                            line3: 'Suite #',
                            line4: 'delivery instructions',
                            line5: 'Attention: Finance Dept',
                            streetNumber: '25',
                            city: 'San Francisco',
                            state: 'CA',
                            postalCode: '94104',
                            country: 'US',
                            latitude: '40.759211',
                            longitude: '-73.984638',
                            county: 'Santa Clara',
                            contactName: 'Elon Musk',
                            salutation: 'Mr',
                            phoneNumber: '111-111-1111',
                            fax: '122-111-1111',
                            email: 'elon@musk.com',
                            website: 'https://elonmusk.com',
                            notes: 'Address notes or delivery instructions.',
                            rowVersion: '1-12345',
                        ),
                    ),
                    companyId: '12345',
                    subsidiary: new Components\LinkedSubsidiaryInput(
                        displayId: '123456',
                        name: 'Acme Inc.',
                    ),
                    reconciled: true,
                    status: Components\PaymentStatus::Authorised,
                    type: Components\BillPaymentCreateInputBillPaymentType::AccountsPayable,
                    allocations: [
                        new Components\BillPaymentCreateInputAllocations(
                            id: '12345',
                            type: Components\BillPaymentCreateInputAllocationType::Bill,
                            amount: 49.99,
                            allocationId: '123456',
                        ),
                    ],
                    note: 'Some notes about this transaction',
                    number: '123456',
                    trackingCategories: [
                        new Components\LinkedTrackingCategory(
                            id: '123456',
                            code: '100',
                            name: 'New York',
                            parentId: '123456',
                            parentName: 'New York',
                        ),
                    ],
                    customFields: [
                        new Components\CustomField1(
                            id: '2389328923893298',
                            name: 'employee_level',
                            refName: 'Marketing',
                            description: 'Employee Level',
                            value: 'Uses Salesforce and Marketo',
                        ),
                    ],
                    rowVersion: '1-12345',
                    displayId: '123456',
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
            ),
        ],
    ),
);

$response = $sdk->accounting->billPayments->createBatch(
    request: $request
);

if ($response->batchBillPaymentsResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                            | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                           | [Operations\AccountingBillPaymentsBatchAddRequest](../../Models/Operations/AccountingBillPaymentsBatchAddRequest.md) | :heavy_check_mark:                                                                                                   | The request object to use for the request.                                                                           |

### Response

**[?Operations\AccountingBillPaymentsBatchAddResponse](../../Models/Operations/AccountingBillPaymentsBatchAddResponse.md)**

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