
# Ecommerce Transactions Response

*This model accepts additional fields of type object.*

## Structure

`EcommerceTransactionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalCount` | `int?` | Optional | Total count of records for the requested time period. |
| `Data` | [`List<EcommerceTransaction>`](../../doc/models/ecommerce-transaction.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;
using System.Collections.Generic;

EcommerceTransactionsResponse ecommerceTransactionsResponse = new EcommerceTransactionsResponse
{
    TotalCount = 186,
    Data = new List<EcommerceTransaction>
    {
        new EcommerceTransaction
        {
            Id = "id0",
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            MerchantReference = "merchantReference4",
            Amount = 43.32,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new EcommerceTransaction
        {
            Id = "id0",
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            MerchantReference = "merchantReference4",
            Amount = 43.32,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new EcommerceTransaction
        {
            Id = "id0",
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            MerchantReference = "merchantReference4",
            Amount = 43.32,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

