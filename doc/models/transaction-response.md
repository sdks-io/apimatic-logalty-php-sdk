
# Transaction Response

*This model accepts additional fields of type array.*

## Structure

`TransactionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | Unique identifier of the transaction in Logalty (UUIDv4 format). | getCode(): ?string | setCode(?string code): void |
| `accessUrl` | `?string` | Optional | Synchronous URL to redirect the end-user to the issuing process. | getAccessUrl(): ?string | setAccessUrl(?string accessUrl): void |
| `certId` | `?string` | Optional | Unique identifier of the certificate in Logalty. | getCertId(): ?string | setCertId(?string certId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "00002470-0000-0000-0000-000000000000",
  "accessUrl": "accessUrl0",
  "certId": "certId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

