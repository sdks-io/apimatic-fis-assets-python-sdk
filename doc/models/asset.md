
# Asset

Asset

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_id` | `int` | Optional | Asset ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuer_borrower_id` | `int` | Optional | Issuer Borrower ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuer_borrower_name` | `str` | Optional | Issuer Borrower Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `issuer_cusip` | `str` | Optional | Issuer Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `issuer_bloomberg_ticker` | `str` | Optional | Issuer Bloomberg Ticker<br><br>**Constraints**: *Maximum Length*: `24` |
| `asset_type` | `str` | Optional | Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `sub_asset_type` | `str` | Optional | Sub Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `asset_name` | `str` | Optional | Asset Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `cusip` | `str` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `isin` | `str` | Optional | International Securities Identification Number (ISIN) - unique twelve-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `12` |
| `lin` | `str` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `loan_x_id` | `str` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `bloomberg_id` | `str` | Optional | Bloomberg ID<br><br>**Constraints**: *Maximum Length*: `100` |
| `sedol_id` | `str` | Optional | Stock Exchange Daily Official List (SEDOL) ID - seven-character ID code assigned to securities listed on the London Stock Exchange and other UK exchanges<br><br>**Constraints**: *Maximum Length*: `100` |
| `security_level` | `str` | Optional | Security Level<br><br>**Constraints**: *Maximum Length*: `4` |
| `security_level_description` | `str` | Optional | Security Level Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `lien_type` | `str` | Optional | Lien Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `lien_type_description` | `str` | Optional | Lien Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `coupon_type` | `str` | Optional | Coupon Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `coupon_type_description` | `str` | Optional | Coupon Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `interest_rate_type` | `str` | Optional | Interest Rate Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `interest_rate_type_description` | `str` | Optional | Interest Rate Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `coupon_index` | `str` | Optional | Coupon Index<br><br>**Constraints**: *Maximum Length*: `2` |
| `coupon_index_description` | `str` | Optional | Coupon Index Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `effective_date` | `date` | Optional | Effective Date |
| `issue_date` | `date` | Optional | Issue Date |
| `libor_spread` | `float` | Optional | London Interbank Offered Rate (LIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `prime_spread` | `float` | Optional | Prime Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `eur_ibor_spread` | `float` | Optional | Euro Interbank Offered Rate (EURIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `stibor_spread` | `float` | Optional | Stockholm Interbank Offered Rate (STIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `fed_funds_spread` | `float` | Optional | Federal Funds Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofr_spread` | `float` | Optional | Secured Overnight Financing Rate (SOFR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sona_spread` | `float` | Optional | Sterling Overnight Index Average (SONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estr_spread` | `float` | Optional | Euro Short-Term Rate (ESTR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tona_spread` | `float` | Optional | Tokyo Overnight Average (TONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarn_spread` | `float` | Optional | Swiss Average Rate Overnight (SARN) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsby_spread` | `float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `libor_floor` | `float` | Optional | London Interbank Offered Rate (LIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `prime_floor` | `float` | Optional | Prime Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `eur_ibor_floor` | `float` | Optional | Euro Interbank Offered Rate (EURIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `stibor_floor` | `float` | Optional | Stockholm Interbank Offered Rate (STIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `fed_funds_floor` | `float` | Optional | Federal Funds Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofr_floor` | `float` | Optional | Secured Overnight Financing Rate (SOFR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sona_floor` | `float` | Optional | Sterling Overnight Index Average (SONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estr_floor` | `float` | Optional | Euro Short-Term Rate (ESTR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tona_floor` | `float` | Optional | Tokyo Overnight Average (TONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarn_floor` | `float` | Optional | Swiss Average Rate Overnight (SARN) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsby_floor` | `float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofr_current_spread_adjustment` | `float` | Optional | Secured Overnight Financing Rate (SOFR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sona_current_spread_adjustment` | `float` | Optional | Sterling Overnight Index Average (SONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estr_current_spread_adjustment` | `float` | Optional | Euro Short-Term Rate (ESTR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tona_current_spread_adjustment` | `float` | Optional | Tokyo Overnight Average (TONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarn_current_spread_adjustment` | `float` | Optional | Swiss Average Rate Overnight (SARN) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsby_current_spread_adjustment` | `float` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `current_coupon` | `float` | Optional | Current Coupon<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `original_commitment_amount` | `float` | Optional | Original Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `global_commitment_amount` | `float` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `global_funded_amount` | `float` | Optional | Global Funded Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `issue_price` | `float` | Optional | Issue Price<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `currency` | `str` | Optional | Currency<br><br>**Constraints**: *Maximum Length*: `4` |
| `maturity_date` | `date` | Optional | Maturity Date |
| `asset_status` | `str` | Optional | Asset Status<br><br>**Constraints**: *Maximum Length*: `100` |
| `asset_status_code` | `str` | Optional | Asset Status Code<br><br>**Constraints**: *Maximum Length*: `4` |
| `country_code` | `str` | Optional | Country Code<br><br>**Constraints**: *Maximum Length*: `3` |
| `country_name` | `str` | Optional | Country Name<br><br>**Constraints**: *Maximum Length*: `60` |
| `first_payment_date` | `date` | Optional | First Payment Date |
| `interest_accrual_begin_date` | `date` | Optional | Interest Accrual Begin Date |
| `interest_accrual_method` | `str` | Optional | Interest Accrual Method<br><br>**Constraints**: *Maximum Length*: `4` |
| `interest_accrual_method_description` | `str` | Optional | Interest Accrual Method Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `interest_payment_period` | `str` | Optional | Interest Payment Period<br><br>**Constraints**: *Maximum Length*: `4` |
| `interest_payment_period_description` | `str` | Optional | Interest Payment Period Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `pik_accrual_rate` | `float` | Optional | Payment In Kind (PIK) Accrual Rate<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `business_day_rule` | `str` | Optional | Business Day Rule<br><br>**Constraints**: *Maximum Length*: `4` |
| `business_day_rule_description` | `str` | Optional | Business Day Rule Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `is_defaulted` | `bool` | Optional | Is Defaulted |
| `default_date` | `date` | Optional | Default Date |
| `is_covenant_lite` | `bool` | Optional | Is Covenant Lite |
| `is_144_a` | `bool` | Optional | Is 144A |
| `is_eom_paying` | `bool` | Optional | Is End Of Month Paying |

## Example (as JSON)

```json
{
  "assetId": 12345,
  "issuerBorrowerId": 12345,
  "issuerBorrowerName": "Dynegy Holdings Inc",
  "issuerCusip": "12345ABC",
  "issuerBloombergTicker": "AAABBB",
  "assetType": "Facility",
  "subAssetType": "Term Loan",
  "assetName": "Term Loan",
  "isin": "ABC1234EFG^",
  "lin": "ABC1234EFG^",
  "bloombergId": "ABC1234EFG^",
  "sedolId": "ABC1234EFG^",
  "securityLevel": "ABCD",
  "securityLevelDescription": "ABC1234EFG^",
  "lienTypeDescription": "First Lien",
  "couponType": "F",
  "couponTypeDescription": "Fixed",
  "interestRateType": "V",
  "interestRateTypeDescription": "Floating",
  "couponIndex": "PR",
  "couponIndexDescription": "Prime^",
  "effectiveDate": "2025-05-22",
  "issueDate": "2025-05-22",
  "liborSpread": 0.14,
  "primeSpread": 0.14,
  "eurIBORSpread": 0.14,
  "stiborSpread": 0.14,
  "fedFundsSpread": 0.14,
  "sofrSpread": 0.14,
  "sonaSpread": 0.14,
  "estrSpread": 0.14,
  "tonaSpread": 0.14,
  "sarnSpread": 0.14,
  "bsbySpread": 0.14,
  "liborFloor": 0.14,
  "primeFloor": 0.14,
  "eurIborFloor": 0.14,
  "stiborFloor": 0.14,
  "fedFundsFloor": 0.14,
  "sofrFloor": 0.14,
  "sonaFloor": 0.14,
  "estrFloor": 0.14,
  "tonaFloor": 0.14,
  "sarnFloor": 0.14,
  "bsbyFloor": 0.14,
  "sofrCurrentSpreadAdjustment": 0.14,
  "sonaCurrentSpreadAdjustment": 0.14,
  "estrCurrentSpreadAdjustment": 0.14,
  "tonaCurrentSpreadAdjustment": 0.14,
  "sarnCurrentSpreadAdjustment": 0.14,
  "bsbyCurrentSpreadAdjustment": 0.14,
  "currentCoupon": 0.14,
  "originalCommitmentAmount": 0.14,
  "globalCommitmentAmount": 0.14,
  "globalFundedAmount": 0.14,
  "issuePrice": 0.14,
  "currency": "USD",
  "maturityDate": "2025-05-22",
  "assetStatus": "Actively Maintained",
  "assetStatusCode": "A",
  "countryCode": "USA",
  "countryName": "United States of America",
  "firstPaymentDate": "2025-05-22",
  "interestAccrualBeginDate": "2025-05-22",
  "interestAccrualMethod": "A0",
  "interestAccrualMethodDescription": "Actual/360",
  "interestPaymentPeriod": "M001",
  "interestPaymentPeriodDescription": "1 Month",
  "pikAccrualRate": 0.14,
  "businessDayRule": "NBD",
  "businessDayRuleDescription": "Next Business Day",
  "isDefaulted": false,
  "defaultDate": "2025-05-22",
  "isCovenantLite": false,
  "is144A": false,
  "isEOMPaying": false
}
```

