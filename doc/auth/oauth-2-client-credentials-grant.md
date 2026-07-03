
# OAuth 2 Client Credentials Grant



Documentation for accessing and setting credentials for BearerAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| OauthClientId | `string` | OAuth 2 Client ID | `OauthClientId` | `OauthClientId` |
| OauthClientSecret | `string` | OAuth 2 Client Secret | `OauthClientSecret` | `OauthClientSecret` |
| OauthToken | `Models.OauthToken` | Object for storing information about the OAuth token | `OauthToken` | `OauthToken` |
| OauthScopes | `List<Models.OauthScope>` | List of scopes that apply to the OAuth token | `OauthScopes` | `OauthScopes` |
| OauthClockSkew | `TimeSpan?` | Clock skew time in seconds applied while checking the OAuth Token expiry. | `OauthClockSkew` | `OauthClockSkew` |
| OauthTokenProvider | `Func<ClientCredentialsAuthManager, OauthToken, Task<OauthToken>>` | Registers a callback for oAuth Token Provider used for automatic token fetching/refreshing. | `OauthTokenProvider` | `OauthTokenProvider` |
| OauthOnTokenUpdate | `Action<OauthToken>` | Registers a callback for token update event. | `OauthOnTokenUpdate` | `OauthOnTokenUpdate` |



**Note:** Auth credentials can be set using `ClientCredentialsAuth` in the client builder and accessed through `ClientCredentialsAuth` method in the client instance.

## Usage Example

### Client Initialization

You must initialize the client with *OAuth 2.0 Client Credentials Grant* credentials as shown in the following code snippet. This will fetch the OAuth token automatically when any of the endpoints, requiring *OAuth 2.0 Client Credentials Grant* authentication, are called.

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Authentication;

namespace ConsoleApp;

DnaPaymentsPartnerReportingSettlementApIsClient client = new DnaPaymentsPartnerReportingSettlementApIsClient.Builder()
    .ClientCredentialsAuth(
        new ClientCredentialsAuthModel.Builder(
            "OAuthClientId",
            "OAuthClientSecret"
        )
        .OauthScopes(
            new List<OauthScope>
            {
                OauthScope.PartnersReporting,
            })
        .Build())
    .Build();
```



Your application can also manually provide an OAuthToken using the setter `oauthToken` in `ClientCredentialsAuthModel` object. This function takes in an instance of OAuthToken containing information for authorizing client requests and refreshing the token itself.

You must have initialized the client with scopes for which you need permission to access.

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScope`](../../doc/models/oauth-scope.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `PARTNERS_REPORTING` | Access to the Partner Reporting and Settlement APIs. |

### Adding OAuth Token Update Callback

Whenever the OAuth Token gets updated, the provided callback implementation will be executed. For instance, you may use it to store your access token whenever it gets updated.

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Authentication;

namespace ConsoleApp;

DnaPaymentsPartnerReportingSettlementApIsClient client = new DnaPaymentsPartnerReportingSettlementApIsClient.Builder()
    .ClientCredentialsAuth(
        new ClientCredentialsAuthModel.Builder(
            "OAuthClientId",
            "OAuthClientSecret"
        )
        .OauthScopes(
            new List<OauthScope>
            {
                OauthScope.PartnersReporting,
            })
        .OauthOnTokenUpdate(token => 
        {
            // It will be triggered whenever the token gets updated
            SaveTokenToDatabase(token);
        })
        .Build())
    .Build();
```

### Adding Custom OAuth Token Provider

To authorize a client using a stored access token, set up the `oauthTokenProvider` in `ClientCredentialsAuthModel` builder along with the other auth parameters before creating the client:

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Authentication;

namespace ConsoleApp;

DnaPaymentsPartnerReportingSettlementApIsClient client = new DnaPaymentsPartnerReportingSettlementApIsClient.Builder()
    .ClientCredentialsAuth(
        new ClientCredentialsAuthModel.Builder(
            "OAuthClientId",
            "OAuthClientSecret"
        )
        .OauthScopes(
            new List<OauthScope>
            {
                OauthScope.PartnersReporting,
            })
        .OauthTokenProvider(async (credentialsManager, token) =>
        {
            // Add the callback handler to provide a new OAuth token
            // It will be triggered whenever the token is undefined or expired
            return LoadTokenFromDatabase() ?? await credentialsManager.FetchTokenAsync();
        })
        .Build())
    .Build();
```


