# Authentication

OAuth2 token endpoint

```php
$authenticationApi = $client->getAuthenticationApi();
```

## Class Name

`AuthenticationApi`


# Get Token

Authenticate using the OAuth2 `client_credentials` grant to obtain a Bearer token.
Credentials must be Base64-encoded as `Base64(<client_id>:<client_secret>)` and passed
in the `Authorization` header.

```php
function getToken(string $grantType, string $scope): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | [`string(GrantType)`](../../doc/models/grant-type.md) | Form, Required | OAuth2 grant type. Fixed value `client_credentials`. |
| `scope` | [`string(OauthScope)`](../../doc/models/oauth-scope.md) | Form, Required | OAuth2 scope for certificate issuance. Fixed value `certy/certificate-request`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TokenResponse`](../../doc/models/token-response.md).

## Example Usage

```php
$grantType = GrantType::CLIENT_CREDENTIALS;

$scope = OauthScope::ENUM_CERTYCERTIFICATEREQUEST;

$authenticationApi = $client->getAuthenticationApi();
$apiResponse = $authenticationApi->getToken(
    $grantType,
    $scope
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TokenResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "access_token": "<jwt>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

