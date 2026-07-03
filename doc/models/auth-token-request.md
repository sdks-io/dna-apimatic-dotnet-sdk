
# Auth Token Request

*This model accepts additional fields of type object.*

## Structure

`AuthTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GrantType` | `string` | Required, Constant | Authorisation type required to confirm the action required.<br><br>**Value**: `"client_credentials"` |
| `Scope` | `string` | Required, Constant | Scope of the action to be performed with the credentials.<br><br>**Value**: `"partners_reporting"` |
| `ClientId` | `string` | Required | Provided to the integrator following successful creation of a test account. |
| `ClientSecret` | `string` | Required | Provided to the integrator following successful creation of a test account. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

AuthTokenRequest authTokenRequest = new AuthTokenRequest
{
    GrantType = "client_credentials",
    Scope = "partners_reporting",
    ClientId = "client_id4",
    ClientSecret = "client_secret0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

