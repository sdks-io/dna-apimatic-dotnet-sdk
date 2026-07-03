
# Merchant V1

*This model accepts additional fields of type object.*

## Structure

`MerchantV1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique ID for the merchant, allocated by DNA Payments. |
| `Name` | `string` | Optional | Name of the merchant. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

MerchantV1 merchantV1 = new MerchantV1
{
    Id = "id8",
    Name = "name8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

