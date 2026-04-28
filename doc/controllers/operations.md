# Operations

Perform operations on in-progress transactions

```php
$operationsApi = $client->getOperationsApi();
```

## Class Name

`OperationsApi`


# Update Certificate Request

Performs an operation on an in-progress transaction. The `operation` field in the
request body determines the action:

- **`resend`** — Resend the access request to the end-user or generate a new synchronous access URL.
- **`cancel`** — Cancel the transaction. Returns HTTP 204 No Content on success.

```php
function updateCertificateRequest(string $code, $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |
| `body` | [ResendRequest](../../doc/models/resend-request.md)\|[CancelRequest](../../doc/models/cancel-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ResendResponse`](../../doc/models/resend-response.md).

## Example Usage

```php
$code = '00001962-0000-0000-0000-000000000000';

$body = ResendRequestBuilder::init()
    ->noticeMethod(NoticeMethod::NONE)
    ->build();

$operationsApi = $client->getOperationsApi();
$apiResponse = $operationsApi->updateCertificateRequest(
    $code,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ResendResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "accessUrl": "https://<certy_server>/#/user/cert-request?jwt=<jwt>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

