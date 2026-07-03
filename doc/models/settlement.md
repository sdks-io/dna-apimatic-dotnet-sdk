
# Settlement

*This model accepts additional fields of type object.*

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessedDate` | `DateTime?` | Optional | Date that the settlement process was started. |
| `SettlementDate` | `DateTime?` | Optional | Date that the transaction was settled. |
| `MerchantId` | `string` | Optional | Unique ID for the merchant, allocated by DNA Payments. |
| `MerchantName` | `string` | Optional | Name of the merchant who processed the transaction. |
| `Amount` | `double?` | Optional | Original requested transaction amount. |
| `AcquirerFee` | `double?` | Optional | Acquiring fee charged for processing the transaction. |
| `AmountToMerchant` | `double?` | Optional | Amount settled to the merchant. |
| `Currency` | `string` | Optional | Currency of the transaction, e.g. GBP. |
| `Operation` | [`Operation?`](../../doc/models/operation.md) | Optional | Confirmation of the operation performed. |
| `TransactionId` | `string` | Optional | Unique transaction ID. Null for non-transactional fees. |
| `TransactionDate` | `DateTime?` | Optional | Date/time the transaction was processed. |
| `TransactionType` | [`TransactionType?`](../../doc/models/transaction-type.md) | Optional | Type of transaction/fee recorded in the Settlement (and, by reference, POS Reporting) API. |
| `MerchantReference` | `string` | Optional | Unique order number allocated by the merchant. |
| `CardScheme` | `string` | Optional | Card scheme used in the transaction. |
| `CardType` | [`CardType?`](../../doc/models/card-type.md) | Optional | Type of card used in the transaction. |
| `IsEuropeanCard` | `bool?` | Optional | Whether the card used is issued in Europe (including the UK). |
| `IsCorporateCard` | `bool?` | Optional | Whether the card used is a corporate card. |
| `CardMask` | `string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. |
| `CaptureMethod` | [`CaptureMethod?`](../../doc/models/capture-method.md) | Optional | Capture method for the transaction. |
| `IssuerCountry` | `string` | Optional | Country in which the payment card was issued. ISO 3166-1 alpha-3. Null if it cannot be determined. |
| `MerchantCustomData` | `string` | Optional | Custom data provided by the integrated solution for the transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

Settlement settlement = new Settlement
{
    ProcessedDate = DateTime.Parse("2016-03-13"),
    SettlementDate = DateTime.Parse("2016-03-13"),
    MerchantId = "merchantId8",
    MerchantName = "merchantName2",
    Amount = 216.64,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

