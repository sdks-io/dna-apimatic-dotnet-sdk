
# Settlements Response

*This model accepts additional fields of type object.*

## Structure

`SettlementsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalCount` | `int?` | Optional | Total count of records for the requested time period. |
| `Data` | [`List<Settlement>`](../../doc/models/settlement.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;
using System.Collections.Generic;

SettlementsResponse settlementsResponse = new SettlementsResponse
{
    TotalCount = 72,
    Data = new List<Settlement>
    {
        new Settlement
        {
            ProcessedDate = DateTime.Parse("2016-03-13"),
            SettlementDate = DateTime.Parse("2016-03-13"),
            MerchantId = "merchantId6",
            MerchantName = "merchantName0",
            Amount = 43.32,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

