
# Image

*This model accepts additional fields of type array.*

## Structure

`Image`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(ImageType)`](../../doc/models/image-type.md) | Optional | Image type:<br><br>- `DNI_NIE`: Front of the ID card.<br>- `DNI_NIE_BACK`: Back of the ID card.<br>- `PASSPORT`: Passport image.<br>- `DRIVER_LICENSE`: Driver's license image.<br>- `SELFIE`: Selfie.<br>- `SELFIE_LIFE`: Selfie with liveness proof.<br>- `PHOTOCUT`: Cropped face image from the document.<br>- `SIGNATURE`: Cropped handwritten signature from the document.<br>- `FINGERPRINT`: Cropped fingerprint image from the document. | getType(): ?string | setType(?string type): void |
| `contentType` | `?string` | Optional | MIME type of the image (e.g. `image/jpg`, `image/png`). | getContentType(): ?string | setContentType(?string contentType): void |
| `content` | `?string` | Optional | Image content encoded in Base64. | getContent(): ?string | setContent(?string content): void |
| `hash` | `?string` | Optional | Hash of the image content. | getHash(): ?string | setHash(?string hash): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "PASSPORT",
  "contentType": "contentType2",
  "content": "content0",
  "hash": "hash2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

