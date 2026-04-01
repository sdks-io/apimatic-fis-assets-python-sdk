
# Base Error Model Exception

Base Error Model

*This model accepts additional fields of type Any.*

## Structure

`BaseErrorModelException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | Type<br><br>**Constraints**: *Maximum Length*: `100` |
| `title` | `str` | Optional | Title<br><br>**Constraints**: *Maximum Length*: `100` |
| `details` | [`List[ValidationErrorModel]`](../../doc/models/validation-error-model.md) | Optional | Details<br><br>**Constraints**: *Maximum Items*: `200` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "urn:fisglobal:api:error",
  "title": "Unprocessable request",
  "details": [
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    },
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

