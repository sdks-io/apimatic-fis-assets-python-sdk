
# Search Identifiers

Base Model

## Structure

`SearchIdentifiers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `search_identifiers` | `List[str]` | Optional | Search Identifiers used to look up assets<br><br>**Constraints**: *Maximum Items*: `100` |
| `message` | `str` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "message": "This is a test",
  "searchIdentifiers": [
    "searchIdentifiers6",
    "searchIdentifiers5"
  ]
}
```

