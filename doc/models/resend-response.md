
# Resend Response

*This model accepts additional fields of type array.*

## Structure

`ResendResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessUrl` | `?string` | Optional | Synchronous URL to redirect the end-user to the issuing process. | getAccessUrl(): ?string | setAccessUrl(?string accessUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "accessUrl": "accessUrl2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

