# Asset Information

```python
asset_information_api = client.asset_information
```

## Class Name

`AssetInformationApi`

## Methods

* [Search Identifiers](../../doc/controllers/asset-information.md#search-identifiers)
* [Get Code List](../../doc/controllers/asset-information.md#get-code-list)
* [Get Assets Lookup](../../doc/controllers/asset-information.md#get-assets-lookup)
* [Get Assets](../../doc/controllers/asset-information.md#get-assets)


# Search Identifiers

There is a maximum of 5 values that will be returned to the user. These are the available Search Identifiers used in the lookup API.

```python
def search_identifiers(self,
                      uuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SearchIdentifiers`](../../doc/models/search-identifiers.md).

## Example Usage

```python
uuid = 'f6c7f7cc-a3d5-47dd-8788-7aa522a3cce1'

result = asset_information_api.search_identifiers(uuid)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Code List

Returns all results for the code type (i.e. country) entered. The results include codes and descriptions for the entered code type.

```python
def get_code_list(self,
                 uuid,
                 code_type)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `code_type` | `str` | Template, Required | Code Type<br><br>**Constraints**: *Maximum Length*: `25` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CodeAssetTypeList`](../../doc/models/code-asset-type-list.md).

## Example Usage

```python
uuid = 'b927d2df-32c2-4ff6-b95d-403258e438a3'

code_type = 'ASSET_TYPE'

result = asset_information_api.get_code_list(
    uuid,
    code_type
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets Lookup

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search across multiple search identifiers(retrieved from the GET Search Identifiers API), with multiple asset ids.

```python
def get_assets_lookup(self,
                     uuid,
                     body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `body` | [`AssetLookUp`](../../doc/models/asset-look-up.md) | Body, Optional | input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AssetLookUpResult`](../../doc/models/asset-look-up-result.md).

## Example Usage

```python
uuid = '73a20683-03f2-4425-8093-d757101d1746'

body = AssetLookUp(
    search_identifier='CUSIP Number',
    search_value='12345ABC',
    page_number=1,
    as_of_date=dateutil.parser.parse('2025-05-25').date(),
    asset_type='Facility',
    sub_asset_type='Term Loan'
)

result = asset_information_api.get_assets_lookup(
    uuid,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search multiple assets using their Asset ID.

```python
def get_assets(self,
              uuid,
              asset_ids)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `asset_ids` | `str` | Query, Required | semicolon separated asset id list<br><br>**Constraints**: *Maximum Length*: `2000` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```python
uuid = '2603dd4d-d3ea-400c-842c-71288cc2c412'

asset_ids = '12345;67890'

result = asset_information_api.get_assets(
    uuid,
    asset_ids
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |

