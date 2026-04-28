
# Profile

*This model accepts additional fields of type array.*

## Structure

`Profile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `idtype` | [`?string(IdType)`](../../doc/models/id-type.md) | Optional | **Default**: `IdType::IDC` | getIdtype(): ?string | setIdtype(?string idtype): void |
| `idcountry` | `?string` | Optional | Issuing country of the document, coded according to ISO 3166-1. Default is `EN`.<br><br>**Default**: `'EN'` | getIdcountry(): ?string | setIdcountry(?string idcountry): void |
| `idnumber` | `?string` | Optional | Identity document number. | getIdnumber(): ?string | setIdnumber(?string idnumber): void |
| `name` | `string` | Required | End-user's given name. | getName(): string | setName(string name): void |
| `surname1` | `?string` | Optional | End-user's first family name. | getSurname1(): ?string | setSurname1(?string surname1): void |
| `surname2` | `?string` | Optional | End-user's second family name. | getSurname2(): ?string | setSurname2(?string surname2): void |
| `phone` | `string` | Required | End-user's telephone number. Required for SMS notifications. | getPhone(): string | setPhone(string phone): void |
| `email` | `?string` | Optional | End-user's e-mail address. Required for e-mail notifications. | getEmail(): ?string | setEmail(?string email): void |
| `validation` | [`?(ValidationRule[])`](../../doc/models/validation-rule.md) | Optional | Additional validations to perform on the user's data. | getValidation(): ?array | setValidation(?array validation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "idtype": "IDC",
  "idcountry": "ES",
  "name": "name8",
  "phone": "+34666112233",
  "email": "pruebas@logalty.com",
  "idnumber": "idnumber6",
  "surname1": "surname14",
  "surname2": "surname26",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

