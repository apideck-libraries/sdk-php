# Webhook.WebhookConsumers

## Overview

### Available Operations

* [list](#list) - List webhook consumers
* [create](#create) - Add webhook consumers
* [get](#get) - Get webhook consumer
* [delete](#delete) - Remove webhook consumer

## list

List the consumers linked to a webhook subscription, in consumer id order.

With `consumer_scope: included`, the webhook receives only the events of these consumers. With `consumer_scope: excluded`, it receives the events of every consumer except these.


### Example Usage

<!-- UsageSnippet language="php" operationID="webhook.webhookConsumersAll" method="get" path="/webhook/webhooks/{id}/consumers" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;

$sdk = Unify\Apideck::builder()
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$responses = $sdk->webhook->webhookConsumers->list(
    id: '<id>',
    limit: 20

);


foreach ($responses as $response) {
    if ($response->httpMeta->response->getStatusCode() === 200) {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                             | *string*                                                                                                         | :heavy_check_mark:                                                                                               | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source.               |                                                                                                                  |
| `appId`                                                                                                          | *?string*                                                                                                        | :heavy_minus_sign:                                                                                               | The ID of your Unify application                                                                                 | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                          |
| `cursor`                                                                                                         | *?string*                                                                                                        | :heavy_minus_sign:                                                                                               | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response. |                                                                                                                  |
| `limit`                                                                                                          | *?int*                                                                                                           | :heavy_minus_sign:                                                                                               | Number of results to return. Minimum 1, Maximum 200, Default 20                                                  |                                                                                                                  |

### Response

**[?Operations\WebhookWebhookConsumersAllResponse](../../Models/Operations/WebhookWebhookConsumersAllResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\BadRequestResponse      | 400                            | application/json               |
| Errors\UnauthorizedResponse    | 401                            | application/json               |
| Errors\PaymentRequiredResponse | 402                            | application/json               |
| Errors\NotFoundResponse        | 404                            | application/json               |
| Errors\UnprocessableResponse   | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |

## create

Link up to 100 consumers to a webhook subscription per request. Consumers that are already linked are not changed.

On a webhook for all consumers, linking consumers sets `consumer_scope` to `included`: from then on the webhook receives the events of its linked consumers only. On an `included` or `excluded` webhook, the scope does not change.

Available on Enterprise plans.


### Example Usage

<!-- UsageSnippet language="php" operationID="webhook.webhookConsumersAdd" method="post" path="/webhook/webhooks/{id}/consumers" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;
use Apideck\Unify\Models\Components;

$sdk = Unify\Apideck::builder()
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$addWebhookConsumersRequest = new Components\AddWebhookConsumersRequest(
    consumerIds: [
        'test_consumer_id',
    ],
);

$response = $sdk->webhook->webhookConsumers->create(
    id: '<id>',
    addWebhookConsumersRequest: $addWebhookConsumersRequest

);

if ($response->addWebhookConsumersResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `addWebhookConsumersRequest`                                                                       | [Components\AddWebhookConsumersRequest](../../Models/Components/AddWebhookConsumersRequest.md)     | :heavy_check_mark:                                                                                 | N/A                                                                                                |                                                                                                    |
| `appId`                                                                                            | *?string*                                                                                          | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |

### Response

**[?Operations\WebhookWebhookConsumersAddResponse](../../Models/Operations/WebhookWebhookConsumersAddResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\BadRequestResponse      | 400                            | application/json               |
| Errors\UnauthorizedResponse    | 401                            | application/json               |
| Errors\PaymentRequiredResponse | 402                            | application/json               |
| Errors\NotFoundResponse        | 404                            | application/json               |
| Errors\ConflictResponse        | 409                            | application/json               |
| Errors\UnprocessableResponse   | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |

## get

Check whether a consumer is linked to a webhook subscription. Returns 404 when it is not.

### Example Usage

<!-- UsageSnippet language="php" operationID="webhook.webhookConsumersOne" method="get" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;

$sdk = Unify\Apideck::builder()
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->webhook->webhookConsumers->get(
    id: '<id>',
    consumerId: '<id>'

);

if ($response->getWebhookConsumerResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumerId`                                                                                       | *string*                                                                                           | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `appId`                                                                                            | *?string*                                                                                          | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |

### Response

**[?Operations\WebhookWebhookConsumersOneResponse](../../Models/Operations/WebhookWebhookConsumersOneResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\BadRequestResponse      | 400                            | application/json               |
| Errors\UnauthorizedResponse    | 401                            | application/json               |
| Errors\PaymentRequiredResponse | 402                            | application/json               |
| Errors\NotFoundResponse        | 404                            | application/json               |
| Errors\UnprocessableResponse   | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |

## delete

Unlink a consumer from a webhook subscription. On an `included` webhook, the webhook stops receiving events of that consumer. On an `excluded` webhook, it starts receiving them again.

The `consumer_scope` does not change, also when no consumers are left: an `included` webhook then receives no events, and an `excluded` webhook receives the events of every consumer. Set `consumer_scope` to `all` to receive events of every consumer and remove the links.


### Example Usage

<!-- UsageSnippet language="php" operationID="webhook.webhookConsumersDelete" method="delete" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Apideck\Unify;

$sdk = Unify\Apideck::builder()
    ->setAppId('dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX')
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->webhook->webhookConsumers->delete(
    id: '<id>',
    consumerId: '<id>'

);

if ($response->deleteWebhookConsumerResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumerId`                                                                                       | *string*                                                                                           | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `appId`                                                                                            | *?string*                                                                                          | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |

### Response

**[?Operations\WebhookWebhookConsumersDeleteResponse](../../Models/Operations/WebhookWebhookConsumersDeleteResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\BadRequestResponse      | 400                            | application/json               |
| Errors\UnauthorizedResponse    | 401                            | application/json               |
| Errors\PaymentRequiredResponse | 402                            | application/json               |
| Errors\NotFoundResponse        | 404                            | application/json               |
| Errors\UnprocessableResponse   | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |