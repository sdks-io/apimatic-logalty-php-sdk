
# Cancel Request

*This model accepts additional fields of type array.*

## Structure

`CancelRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `operation` | `string` | Required, Constant | Fixed value `cancel`.<br><br>**Value**: `'cancel'` | getOperation(): string | setOperation(string operation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "operation": "cancel",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

