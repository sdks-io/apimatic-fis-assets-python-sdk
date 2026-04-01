
# Validation Error Model

Validation Error Model

## Structure

`ValidationErrorModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `int` | Optional | Code<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `field` | `str` | Optional | Field<br><br>**Constraints**: *Maximum Length*: `100` |
| `message` | `str` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "code": 1001,
  "field": "FieldA",
  "message": "This field is required."
}
```

