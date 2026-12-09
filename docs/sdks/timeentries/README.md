# Accounting.TimeEntries

## Overview

### Available Operations

* [list](#list) - List Time Entries
* [create](#create) - Create Time Entry
* [get](#get) - Get Time Entry
* [update](#update) - Update Time Entry
* [delete](#delete) - Delete Time Entry

## list

List Time Entries

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.timeEntriesAll" method="get" path="/accounting/time-entries" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Components;
use Apideck\Unify\Models\Operations;
use Apideck\Unify\Utils;
use Brick\DateTime\LocalDate;

$sdk = Unify\Apideck::builder()
    ->setConsumerId('test-consumer')
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\AccountingTimeEntriesAllRequest(
    serviceId: 'salesforce',
    companyId: '12345',
    fields: 'id,updated_at',
    filter: new Components\TimeEntriesFilter(
        updatedSince: Utils\Utils::parseDateTime('2026-09-01T07:43:32.000Z'),
        startDate: LocalDate::parse('2026-09-01'),
        endDate: LocalDate::parse('2026-09-30'),
        projectId: '123456',
    ),
    sort: new Components\TimeEntriesSort(
        by: Components\TimeEntriesSortBy::TransactionDate,
        direction: Components\SortDirection::Desc,
    ),
    passThrough: [
        'search' => 'San Francisco',
    ],
);

$responses = $sdk->accounting->timeEntries->list(
    request: $request
);


foreach ($responses as $response) {
    if ($response->httpMeta->response->getStatusCode() === 200) {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\AccountingTimeEntriesAllRequest](../../Models/Operations/AccountingTimeEntriesAllRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\AccountingTimeEntriesAllResponse](../../Models/Operations/AccountingTimeEntriesAllResponse.md)**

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

Create Time Entry

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.timeEntriesAdd" method="post" path="/accounting/time-entries" -->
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

$request = new Operations\AccountingTimeEntriesAddRequest(
    serviceId: 'salesforce',
    timeEntry: new Components\TimeEntryInput(
        employee: new Components\LinkedEmployee(
            id: '12345',
            displayId: 'EH',
            displayName: 'Ester Henderson',
        ),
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
        userId: '740add2a-a703-4b8a-a670-1093919c2040',
        transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
        startTime: Utils\Utils::parseDateTime('2026-09-01T09:00:00.000Z'),
        endTime: Utils\Utils::parseDateTime('2026-09-01T13:30:00.000Z'),
        hours: 4.75,
        customer: new Components\LinkedCustomerInput(
            id: '12345',
            displayName: 'Windsurf Shop',
            email: 'boring@boring.com',
        ),
        projectId: '12345',
        taskId: '7be77337-feec-4458-bb1b-dbaa5a4aafce',
        item: new Components\LinkedInvoiceItem(
            id: '12344',
            code: '120-C',
            name: 'Model Y',
        ),
        rebilling: new Components\Rebilling(
            rebillable: true,
            rebillStatus: Components\RebillStatus::Billed,
            linkedTransactionId: 'txn_abc123',
            linkedTransactionLineId: 'line_xyz789',
        ),
        hourlyRate: 75,
        costRate: 35,
        description: 'Roof tear-off and underlayment',
        status: Components\TimeEntryStatus::Approved,
        departmentId: '12345',
        locationId: '12345',
        companyId: '12345',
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

$response = $sdk->accounting->timeEntries->create(
    request: $request
);

if ($response->createTimeEntryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\AccountingTimeEntriesAddRequest](../../Models/Operations/AccountingTimeEntriesAddRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\AccountingTimeEntriesAddResponse](../../Models/Operations/AccountingTimeEntriesAddResponse.md)**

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

Get Time Entry

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.timeEntriesOne" method="get" path="/accounting/time-entries/{id}" -->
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

$request = new Operations\AccountingTimeEntriesOneRequest(
    id: '<id>',
    serviceId: 'salesforce',
    fields: 'id,updated_at',
);

$response = $sdk->accounting->timeEntries->get(
    request: $request
);

if ($response->getTimeEntryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                               | [Operations\AccountingTimeEntriesOneRequest](../../Models/Operations/AccountingTimeEntriesOneRequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |

### Response

**[?Operations\AccountingTimeEntriesOneResponse](../../Models/Operations/AccountingTimeEntriesOneResponse.md)**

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

Update Time Entry

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.timeEntriesUpdate" method="patch" path="/accounting/time-entries/{id}" -->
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

$request = new Operations\AccountingTimeEntriesUpdateRequest(
    id: '<id>',
    serviceId: 'salesforce',
    timeEntryUpdateInput: new Components\TimeEntryUpdateInput(
        employee: null,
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
        userId: '740add2a-a703-4b8a-a670-1093919c2040',
        transactionDate: Utils\Utils::parseDateTime('2021-05-01T12:00:00.000Z'),
        startTime: Utils\Utils::parseDateTime('2026-09-01T09:00:00.000Z'),
        endTime: Utils\Utils::parseDateTime('2026-09-01T13:30:00.000Z'),
        hours: 4.75,
        customer: new Components\LinkedCustomerInput(
            id: '12345',
            displayName: 'Windsurf Shop',
            email: 'boring@boring.com',
        ),
        projectId: '12345',
        taskId: '7be77337-feec-4458-bb1b-dbaa5a4aafce',
        item: new Components\LinkedInvoiceItem(
            id: '12344',
            code: '120-C',
            name: 'Model Y',
        ),
        rebilling: new Components\Rebilling(
            rebillable: true,
            rebillStatus: Components\RebillStatus::Billed,
            linkedTransactionId: 'txn_abc123',
            linkedTransactionLineId: 'line_xyz789',
        ),
        hourlyRate: 75,
        costRate: 35,
        description: 'Roof tear-off and underlayment',
        status: Components\TimeEntryUpdateInputStatus::Approved,
        departmentId: '12345',
        locationId: '12345',
        companyId: '12345',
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

$response = $sdk->accounting->timeEntries->update(
    request: $request
);

if ($response->updateTimeEntryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                     | [Operations\AccountingTimeEntriesUpdateRequest](../../Models/Operations/AccountingTimeEntriesUpdateRequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |

### Response

**[?Operations\AccountingTimeEntriesUpdateResponse](../../Models/Operations/AccountingTimeEntriesUpdateResponse.md)**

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

Delete Time Entry

### Example Usage

<!-- UsageSnippet language="php" operationID="accounting.timeEntriesDelete" method="delete" path="/accounting/time-entries/{id}" -->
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

$request = new Operations\AccountingTimeEntriesDeleteRequest(
    id: '<id>',
    serviceId: 'salesforce',
);

$response = $sdk->accounting->timeEntries->delete(
    request: $request
);

if ($response->deleteTimeEntryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                     | [Operations\AccountingTimeEntriesDeleteRequest](../../Models/Operations/AccountingTimeEntriesDeleteRequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |

### Response

**[?Operations\AccountingTimeEntriesDeleteResponse](../../Models/Operations/AccountingTimeEntriesDeleteResponse.md)**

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