# Certificate Requests

```php
$certificateRequestsApi = $client->getCertificateRequestsApi();
```

## Class Name

`CertificateRequestsApi`

## Methods

* [Create Certificate Request](../../doc/controllers/certificate-requests.md#create-certificate-request)
* [Get Certificate Request by Code](../../doc/controllers/certificate-requests.md#get-certificate-request-by-code)
* [Get Certificate Request by External Id](../../doc/controllers/certificate-requests.md#get-certificate-request-by-external-id)


# Create Certificate Request

Registers a new certificate issuance request for an end-user.

A synchronous access URL (`accessUrl`) is always returned in the response.
An asynchronous access link is also generated and sent to the end-user when
`noticeMethod` is set to `EMAIL` or `SMS`.

```php
function createCertificateRequest(TransactionRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`TransactionRequest`](../../doc/models/transaction-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponse`](../../doc/models/transaction-response.md).

## Example Usage

```php
$body = TransactionRequestBuilder::init(
    CertificateModel::PERSONALHSMFORTRESSQES,
    ProfileBuilder::init(
        'Antonio',
        '+34666112233'
    )
        ->idnumber('11111111H')
        ->surname1('García')
        ->surname2('González')
        ->email('pruebas@logalty.com')
        ->build()
)
    ->durationData(
        DurationBuilder::init()
            ->csrDuration('3')
            ->build()
    )
    ->build();

$certificateRequestsApi = $client->getCertificateRequestsApi();
$apiResponse = $certificateRequestsApi->createCertificateRequest($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "code": "<uuid>",
  "accessUrl": "https://<certy_server>/#/user/cert-request?jwt=<jwt>",
  "certId": "<certId>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Certificate Request by Code

Returns the status and details of a certificate issuance transaction by its UUID.

```php
function getCertificateRequestByCode(string $code): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionStatus`](../../doc/models/transaction-status.md).

## Example Usage

```php
$code = '00001962-0000-0000-0000-000000000000';

$certificateRequestsApi = $client->getCertificateRequestsApi();
$apiResponse = $certificateRequestsApi->getCertificateRequestByCode($code);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionStatus:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Certificate Request by External Id

Returns a list of certificate issuance transactions matching the provided external identifier.
Multiple transactions may share the same `externalId` if registered with the `duplicateKeyOff` flag.

```php
function getCertificateRequestByExternalId(string $externalId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalId` | `string` | Template, Required | Unique identifier in the client system external to Logalty. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionStatus[]`](../../doc/models/transaction-status.md).

## Example Usage

```php
$externalId = 'external-id2';

$certificateRequestsApi = $client->getCertificateRequestsApi();
$apiResponse = $certificateRequestsApi->getCertificateRequestByExternalId($externalId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionStatus[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

