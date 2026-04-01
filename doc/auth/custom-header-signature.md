
# Custom Header Signature



Documentation for accessing and setting credentials for Bearer.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| Authorization | `str` | Please insert JWT with Bearer into field | `authorization` |



**Note:** Auth credentials can be set using `BearerCredentials` object, passed in as named parameter `bearer_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from assetmasterservicesassets.assetmasterservicesassets_client import AssetmasterservicesassetsClient
from assetmasterservicesassets.http.auth.bearer import BearerCredentials

client = AssetmasterservicesassetsClient(
    bearer_credentials=BearerCredentials(
        authorization='Authorization'
    )
)
```


