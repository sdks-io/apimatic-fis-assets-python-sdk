
# Code Asset Type List

Code Asset Type List

## Structure

`CodeAssetTypeList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code_type` | `str` | Optional | Code type<br><br>**Constraints**: *Maximum Length*: `25` |
| `codes` | [`List[CodeType]`](../../doc/models/code-type.md) | Optional | Codes array<br><br>**Constraints**: *Maximum Items*: `500` |
| `asset_types` | [`List[AssetType]`](../../doc/models/asset-type.md) | Optional | Asset type array<br><br>**Constraints**: *Maximum Items*: `500` |
| `message` | `str` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "codeType": "ASSET_TYPE",
  "message": "This is a test",
  "codes": [
    {
      "code": "code0",
      "description": "description8"
    },
    {
      "code": "code0",
      "description": "description8"
    }
  ],
  "assetTypes": [
    {
      "assetType": "assetType0",
      "subAssetType": "subAssetType4"
    }
  ]
}
```

