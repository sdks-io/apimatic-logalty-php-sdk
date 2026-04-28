
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| certyServer | `string` | Hostname of the Certy API server<br>*Default*: `'certy_server'` |
| oauth2Server | `string` | Hostname of the OAuth2 server<br>*Default*: `'oauth2_server'` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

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

## Logalty Certificate Issuance API (Certy) Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| getAuthenticationApi() | Gets AuthenticationApi |
| getCertificateRequestsApi() | Gets CertificateRequestsApi |
| getEvidenceApi() | Gets EvidenceApi |
| getOperationsApi() | Gets OperationsApi |

