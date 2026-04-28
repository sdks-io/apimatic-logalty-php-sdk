
# Error Response Exception

*This model accepts additional fields of type array.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `error` | `?string` | Optional | Identification code of the error type. | getError(): ?string | setError(?string error): void |
| `message` | `?string` | Optional | Short, human-readable error message. | getMessage(): ?string | setMessage(?string message): void |
| `detail` | `?string` | Optional | Detailed explanation of the error and/or suggested correction. | getDetail(): ?string | setDetail(?string detail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "error": "INVALID_PARAM_PASSWORD",
  "message": "Invalid supportData.password parameter",
  "detail": "The password must be alphanumeric and no longer than 8 characters",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

