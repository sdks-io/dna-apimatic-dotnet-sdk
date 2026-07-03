
# Terminal

*This model accepts additional fields of type object.*

## Structure

`Terminal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique Terminal ID for the merchant, allocated by DNA Payments. |
| `Mid` | `string` | Optional | MID allocated by DNA Payments. Available only for the pos terminal type. |
| `DailySettlement` | `bool?` | Optional | If true, a separate payment is received each day. If false, a single payment is received on Monday for the entire weekend (Fri/Sat/Sun combined). |
| `SettlementPeriod` | `int?` | Optional | Number of days after which settlement is processed for this merchant. |
| `StoreName` | `string` | Optional | Name of the merchant store provided during onboarding. |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | Type of terminal: ecom (Ecommerce TID) or pos (physical terminal). |
| `Status` | [`Status?`](../../doc/models/status.md) | Optional | open: all operations allowed. suspended/pending-closure: merchant-initiated operations prohibited, settlements/disputes still allowed. closed: no activity allowed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

Terminal terminal = new Terminal
{
    Id = "id2",
    Mid = "mid2",
    DailySettlement = false,
    SettlementPeriod = 6,
    StoreName = "storeName4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

