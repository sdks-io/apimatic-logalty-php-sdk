
# Getting Started with Logalty Certificate Issuance API (Certy)

## Introduction

API for certificate issuance through Logalty's "Certy" service.

### Authentication

This API uses OAuth2 client credentials flow. A pair of keys (`client_id` / `client_secret`)
per environment must be requested from the Logalty integration team at **integration@logalty.com**.

### Flow overview

1. Authenticate against the OAuth2 server to obtain a Bearer token.
2. Create a certificate issuance transaction.
3. Query the transaction status.
4. Download evidences (images, video, OCR) when available.
5. Perform operations (resend access, cancel) if needed.
6. Receive event notifications via the Feedback webhook.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-logalty-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-logalty-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-logalty-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| certyServer | `string` | Hostname of the Certy API server<br>*Default*: `'certy_server'` |
| oauth2Server | `string` | Hostname of the OAuth2 server<br>*Default*: `'oauth2_server'` |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```php
use LogaltyCertificateIssuanceApiCertyLib\Logging\LoggingConfigurationBuilder;
use LogaltyCertificateIssuanceApiCertyLib\Logging\RequestLoggingConfigurationBuilder;
use LogaltyCertificateIssuanceApiCertyLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use LogaltyCertificateIssuanceApiCertyLib\Environment;
use LogaltyCertificateIssuanceApiCertyLib\Authentication\BearerAuthCredentialsBuilder;
use LogaltyCertificateIssuanceApiCertyLib\Authentication\BasicAuthCredentialsBuilder;
use LogaltyCertificateIssuanceApiCertyLib\LogaltyCertificateIssuanceApiCertyClientBuilder;

$client = LogaltyCertificateIssuanceApiCertyClientBuilder::init()
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->basicAuthCredentials(
        BasicAuthCredentialsBuilder::init(
            'Username',
            'Password'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->certyServer('certy_server')
    ->oauth2Server('oauth2_server')
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Certy API server |
| ENVIRONMENT2 | OAuth2 authentication server |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)
* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md)

## List of APIs

* [Certificate Requests](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/controllers/certificate-requests.md)
* [Authentication](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/controllers/authentication.md)
* [Evidence](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/controllers/evidence.md)
* [Operations](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/controllers/operations.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-logalty-php-sdk/tree/0.0.1/doc/api-response.md)

