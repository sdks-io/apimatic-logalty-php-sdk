
# Ocr Result Item

*This model accepts additional fields of type array.*

## Structure

`OcrResultItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | OCR field identifier (e.g. `NAME`, `ID_NUMBER`, `EXPIRY`). | getCode(): ?string | setCode(?string code): void |
| `type` | `?string` | Optional | Field category (e.g. `Normal`, `Validation`). | getType(): ?string | setType(?string type): void |
| `value` | `?string` | Optional | Extracted field value. | getValue(): ?string | setValue(?string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "code2",
  "type": "type4",
  "value": "value6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

