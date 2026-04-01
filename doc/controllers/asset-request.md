# Asset Request

```python
asset_request_api = client.asset_request
```

## Class Name

`AssetRequestApi`

## Methods

* [Update Asset Request](../../doc/controllers/asset-request.md#update-asset-request)
* [Create Asset Request](../../doc/controllers/asset-request.md#create-asset-request)
* [Delete Asset Request](../../doc/controllers/asset-request.md#delete-asset-request)
* [Get Asset Request](../../doc/controllers/asset-request.md#get-asset-request)


# Update Asset Request

For an asset request that has successfully posted through the Asset Request API, the user will be able to update any field of the asset request.

```python
def update_asset_request(self,
                        uuid,
                        body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `body` | [`AssetUpdateRequest`](../../doc/models/asset-update-request.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```python
uuid = '60bd550c-3fea-4465-aa92-457c616e0bc8'

body = AssetUpdateRequest(
    request_id=12345,
    issuer_name='1-800 Contacts',
    facility_name='Term Loan A',
    cus_ip_number='123AB45C',
    lin_number='123AB45C',
    loan_xid='123AB45C',
    global_commitment=10000000,
    spread_type='LIBOR',
    spread=0.14,
    maturity_date=dateutil.parser.parse('2025-05-22').date(),
    market_trade_type='PRI',
    private_facility=False,
    comments='This is a test.',
    priority='Normal'
)

result = asset_request_api.update_asset_request(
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


# Create Asset Request

Based on user supplied values a new asset request will be submitted. When successful a request ID will be returned to provide the user with the ability to search for the status or to delete the asset request.

```python
def create_asset_request(self,
                        uuid,
                        body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `body` | [`AssetRequestInput`](../../doc/models/asset-request-input.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```python
uuid = 'b576d4f6-0deb-4b40-b9dd-16178216cbbd'

body = AssetRequestInput(
    issuer_name='1-800 Contacts',
    facility_name='Term Loan A',
    cus_ip_number='123AB45C',
    lin_number='123AB45C',
    loan_xid='123AB45C',
    global_commitment=10000000,
    spread_type='LIBOR',
    spread=0.14,
    maturity_date=dateutil.parser.parse('2025-05-22').date(),
    market_trade_type='PRI',
    private_facility=False,
    comments='This is a test.',
    priority='Normal'
)

result = asset_request_api.create_asset_request(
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


# Delete Asset Request

The user will have the ability to cancel (delete) a new asset request. The user will be restricted to only those asset requests submitted by their organization.

```python
def delete_asset_request(self,
                        uuid,
                        body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `body` | [`AssetDeleteRequest`](../../doc/models/asset-delete-request.md) | Body, Optional | asset request for deletion |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```python
uuid = 'fbf5094c-accf-4fe1-b7da-4ce29a950c7d'

body = AssetDeleteRequest(
    request_id=12345,
    comments='This is a test.'
)

result = asset_request_api.delete_asset_request(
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


# Get Asset Request

For an asset request that has successfully posted, the user will be able to retrieve the current status of that asset. This will allow the user to follow the steps of the asset request process.

```python
def get_asset_request(self,
                     uuid,
                     request_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `uuid\|str` | Header, Required | Unique request identifier |
| `request_id` | `int` | Template, Required | requestId<br><br>**Constraints**: `>= 1`, `<= 2147483647` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AssetRequestStatus`](../../doc/models/asset-request-status.md).

## Example Usage

```python
uuid = 'e5a5532d-2479-46d2-bf99-e5f44022d922'

request_id = 12345

result = asset_request_api.get_asset_request(
    uuid,
    request_id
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

