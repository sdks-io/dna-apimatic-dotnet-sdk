
# Pos Transaction

*This model accepts additional fields of type object.*

## Structure

`PosTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `string` | Optional | Unique ID for the merchant, allocated by DNA Payments. |
| `MerchantName` | `string` | Optional | Name of the merchant. |
| `TransactionDate` | `DateTime?` | Optional | Date/time the transaction was created on the DNA Platform. |
| `Amount` | `double?` | Optional | Transaction amount. |
| `Currency` | `string` | Optional | Transaction currency code. ISO 4217 format, e.g. GBP. |
| `Status` | [`Status1?`](../../doc/models/status-1.md) | Optional | success: successful transaction. failed: failed transaction. |
| `ReturnCode` | `string` | Optional | Response code returned by the Acquirer during the authorisation process. |
| `ReturnCodeDescription` | `string` | Optional | Description of the returnCode returned by the Acquirer. |
| `TransactionId` | `string` | Optional | Unique ID allocated to the transaction. |
| `TerminalId` | `string` | Optional | Unique Terminal ID for the merchant, allocated by DNA Payments. |
| `Operation` | [`Operation?`](../../doc/models/operation.md) | Optional | Confirmation of the operation performed. |
| `TransactionType` | [`TransactionType?`](../../doc/models/transaction-type.md) | Optional | Type of transaction/fee recorded in the Settlement (and, by reference, POS Reporting) API. |
| `TransactionCountry` | `string` | Optional | Country where the transaction was processed. |
| `TransactionCity` | `string` | Optional | City where the transaction was processed. |
| `CardScheme` | `string` | Optional | Card scheme used in the transaction, e.g. mastercard, visa. |
| `CardMask` | `string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. |
| `CardType` | `string` | Optional | Type of card used in the transaction. |
| `IsEuropeanCard` | `bool?` | Optional | Whether the card used was issued in Europe (including the UK). |
| `IsCorporateCard` | `bool?` | Optional | Whether the card used is a corporate card. |
| `CaptureMethod` | [`CaptureMethod?`](../../doc/models/capture-method.md) | Optional | Capture method for the transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;
using System.Globalization;

PosTransaction posTransaction = new PosTransaction
{
    MerchantId = "merchantId2",
    MerchantName = "merchantName6",
    TransactionDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Amount = 45.58,
    Currency = "GBP",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

