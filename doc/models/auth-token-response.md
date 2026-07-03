
# Auth Token Response

*This model accepts additional fields of type object.*

## Structure

`AuthTokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Optional | Access token to be used in subsequent API calls. |
| `ExpiresIn` | `int?` | Optional | Number of seconds until the access_token expires. |
| `RefreshToken` | `string` | Optional | Reserved for future use. |
| `Scope` | `string` | Optional | - |
| `TokenType` | [`TokenType?`](../../doc/models/token-type.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

AuthTokenResponse authTokenResponse = new AuthTokenResponse
{
    AccessToken = "access_token2",
    ExpiresIn = 144,
    RefreshToken = "refresh_token4",
    Scope = "partners_reporting",
    TokenType = TokenType.Bearer,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

