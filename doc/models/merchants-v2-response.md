
# Merchants V2 Response

*This model accepts additional fields of type object.*

## Structure

`MerchantsV2Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`List<MerchantV2>`](../../doc/models/merchant-v2.md) | Optional | - |
| `TotalCount` | `int?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;
using System.Collections.Generic;

MerchantsV2Response merchantsV2Response = new MerchantsV2Response
{
    Data = new List<MerchantV2>
    {
        new MerchantV2
        {
            Descriptor = "descriptor2",
            Id = "id0",
            Name = "name0",
            IsActive = false,
            ReconciliationId = "reconciliationId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new MerchantV2
        {
            Descriptor = "descriptor2",
            Id = "id0",
            Name = "name0",
            IsActive = false,
            ReconciliationId = "reconciliationId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    TotalCount = 70,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

