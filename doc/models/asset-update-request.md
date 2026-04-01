
# Asset Update Request

Update Asset Request

## Structure

`AssetUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request_id` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuer_name` | `str` | Optional | Issuer Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `facility_name` | `str` | Optional | Facility Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `cus_ip_number` | `str` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `lin_number` | `str` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `loan_xid` | `str` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `global_commitment` | `float` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 1`, `<= 7.922816251426434E+28` |
| `spread_type` | `str` | Optional | Spread Type<br><br>**Constraints**: *Maximum Length*: `15` |
| `spread` | `float` | Optional | Spread Value<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `maturity_date` | `date` | Optional | Maturity Date |
| `market_trade_type` | `str` | Optional | Market Trade Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `private_facility` | `bool` | Optional | Private Facility Indicator |
| `comments` | `str` | Optional | Additional Comments<br><br>**Constraints**: *Maximum Length*: `1000` |
| `priority` | `str` | Optional | Priority Level<br><br>**Constraints**: *Maximum Length*: `10` |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "issuerName": "1-800 Contacts",
  "facilityName": "Term Loan A",
  "cusIpNumber": "123AB45C",
  "linNumber": "123AB45C",
  "loanXid": "123AB45C",
  "globalCommitment": 10000000,
  "spreadType": "LIBOR",
  "spread": 0.14,
  "maturityDate": "2025-05-22",
  "marketTradeType": "PRI",
  "privateFacility": false,
  "comments": "This is a test.",
  "priority": "Normal"
}
```

