
# Merchant V2

*This model accepts additional fields of type object.*

## Structure

`MerchantV2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Descriptor` | `string` | Optional | Merchant descriptor as it appears on the consumer's bank statement for DNA Acquiring. |
| `Id` | `string` | Optional | Unique ID for the merchant, allocated by DNA Payments. |
| `Name` | `string` | Optional | Name of the merchant. |
| `IsActive` | `bool?` | Optional | Whether the merchant is active. |
| `ReconciliationId` | `string` | Optional | Unique ID allocated by DNA Payments to the merchant account; appears on the merchant bank statement when payments/settlements are made. |
| `Terminals` | [`List<Terminal>`](../../doc/models/terminal.md) | Optional | List of all Terminal IDs configured for the merchant. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

MerchantV2 merchantV2 = new MerchantV2
{
    Descriptor = "descriptor2",
    Id = "id0",
    Name = "name0",
    IsActive = false,
    ReconciliationId = "reconciliationId8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

