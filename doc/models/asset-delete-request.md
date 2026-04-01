
# Asset Delete Request

Delete Asset Request

## Structure

`AssetDeleteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request_id` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `comments` | `str` | Optional | Comments<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "comments": "This is a test."
}
```

