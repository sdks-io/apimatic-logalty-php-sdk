
# Validation Rule

*This model accepts additional fields of type array.*

## Structure

`ValidationRule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `condition` | [`string(ValidationCondition)`](../../doc/models/validation-condition.md) | Required | Condition to apply when validating an OCR attribute. | getCondition(): string | setCondition(string condition): void |
| `fieldName` | [`string(ValidatableAttribute)`](../../doc/models/validatable-attribute.md) | Required | OCR attribute name that can be used as a validation target. | getFieldName(): string | setFieldName(string fieldName): void |
| `value` | `string` | Required | Expected value. For lists, separate values with a comma (e.g. `BRA,PTR`). | getValue(): string | setValue(string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "condition": "NOT_IN",
  "fieldName": "BIRTHPLACE",
  "value": "value0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

