
# Pos Transactions Response

*This model accepts additional fields of type object.*

## Structure

`PosTransactionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `double?` | Optional | Total amount for the requested time period. |
| `TotalCount` | `int?` | Optional | Total count of records for the requested time period. |
| `Data` | [`List<PosTransaction>`](../../doc/models/pos-transaction.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

PosTransactionsResponse posTransactionsResponse = new PosTransactionsResponse
{
    TotalAmount = 139.58,
    TotalCount = 240,
    Data = new List<PosTransaction>
    {
        new PosTransaction
        {
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            TransactionDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = 43.32,
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PosTransaction
        {
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            TransactionDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = 43.32,
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new PosTransaction
        {
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            TransactionDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = 43.32,
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

