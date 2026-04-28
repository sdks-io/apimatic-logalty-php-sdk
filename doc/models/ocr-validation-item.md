
# Ocr Validation Item

*This model accepts additional fields of type array.*

## Structure

`OcrValidationItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | Validation test identifier (e.g. `TEST_FACE_RECOGNITION_RATIO`). | getCode(): ?string | setCode(?string code): void |
| `blocker` | `?bool` | Optional | Whether a failing result for this test blocks the issuance process. | getBlocker(): ?bool | setBlocker(?bool blocker): void |
| `condition` | `?string` | Optional | Threshold condition applied. | getCondition(): ?string | setCondition(?string condition): void |
| `result` | `?string` | Optional | Validation outcome (e.g. `OK`). | getResult(): ?string | setResult(?string result): void |
| `value` | `?float` | Optional | Threshold value used for the validation. | getValue(): ?float | setValue(?float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "code4",
  "blocker": false,
  "condition": "condition0",
  "result": "result0",
  "value": 203.18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

