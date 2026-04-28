
# Token Response

*This model accepts additional fields of type array.*

## Structure

`TokenResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessToken` | `?string` | Optional | Access token in JWT format. | getAccessToken(): ?string | setAccessToken(?string accessToken): void |
| `expiresIn` | `?int` | Optional | Token expiry time in seconds. Default is 3600 (1 hour). | getExpiresIn(): ?int | setExpiresIn(?int expiresIn): void |
| `tokenType` | [`?string(TokenType)`](../../doc/models/token-type.md) | Optional | Fixed value `Bearer`. | getTokenType(): ?string | setTokenType(?string tokenType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "expires_in": 3600,
  "access_token": "access_token4",
  "token_type": "Bearer",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

