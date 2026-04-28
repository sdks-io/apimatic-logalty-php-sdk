
# Support

*This model accepts additional fields of type array.*

## Structure

`Support`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `password` | `?string` | Optional | Password for certificate download. Must be alphanumeric and at most 8 characters.<br>Mandatory only for certificates with software support.<br><br>**Constraints**: *Maximum Length*: `8` | getPassword(): ?string | setPassword(?string password): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "password": "12345678",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

