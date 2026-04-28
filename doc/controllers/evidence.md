# Evidence

Download evidences associated with a transaction (images, video, OCR)

```php
$evidenceApi = $client->getEvidenceApi();
```

## Class Name

`EvidenceApi`

## Methods

* [Download Images](../../doc/controllers/evidence.md#download-images)
* [Get Video Link](../../doc/controllers/evidence.md#get-video-link)
* [Get Ocr](../../doc/controllers/evidence.md#get-ocr)


# Download Images

Returns a list of images captured during the certificate issuance process.

```php
function downloadImages(string $code): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Image[]`](../../doc/models/image.md).

## Example Usage

```php
$code = '00001962-0000-0000-0000-000000000000';

$evidenceApi = $client->getEvidenceApi();
$apiResponse = $evidenceApi->downloadImages($code);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Image[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
[
  {
    "type": "DNI_NIE",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "DNI_NIE_BACK",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "PHOTOCUT",
    "contentType": "image/png",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "SIGNATURE",
    "contentType": "image/png",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "SELFIE",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Video Link

```php
function getVideoLink(string $code): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`VideoResponse`](../../doc/models/video-response.md).

## Example Usage

```php
$code = '00001962-0000-0000-0000-000000000000';

$evidenceApi = $client->getEvidenceApi();
$apiResponse = $evidenceApi->getVideoLink($code);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'VideoResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "url": "<video_url>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Ocr

Returns data extracted from the identity document along with validation results.

```php
function getOcr(string $code): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`OcrResponse`](../../doc/models/ocr-response.md).

## Example Usage

```php
$code = '00001962-0000-0000-0000-000000000000';

$evidenceApi = $client->getEvidenceApi();
$apiResponse = $evidenceApi->getOcr($code);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'OcrResponse:';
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

