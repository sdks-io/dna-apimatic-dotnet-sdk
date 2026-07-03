
# Ecommerce Transaction

*This model accepts additional fields of type object.*

## Structure

`EcommerceTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Unique transaction ID. |
| `MerchantId` | `string` | Optional | Unique ID for the merchant, allocated by DNA Payments. |
| `MerchantName` | `string` | Optional | Name of the merchant. |
| `MerchantReference` | `string` | Optional | Unique order number allocated by the merchant. |
| `Amount` | `double?` | Optional | Original requested transaction amount. |
| `Currency` | `string` | Optional | Transaction currency code. ISO 4217 format, e.g. GBP. |
| `CreatedDate` | `DateTime?` | Optional | Date/time the transaction was created on the DNA Platform. |
| `AuthDate` | `DateTime?` | Optional | Date/time the transaction authorisation was attempted with the acquirer. |
| `ConfirmDate` | `DateTime?` | Optional | Date/time the transaction was confirmed on the DNA Platform. |
| `ProcessedDate` | `DateTime?` | Optional | Date/time the transaction was processed (last action performed, e.g. charged/settled/refunded). |
| `ProcessedAmount` | `double?` | Optional | Charged/Settled/Refunded amount. |
| `Type` | `string` | Optional | Transaction type. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). |
| `Status` | `string` | Optional | Status of the transaction. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). |
| `PaymentMethod` | `string` | Optional | Payment method used on the transaction. See the Ecommerce Reference documentation for the full list (not available at spec-generation time). |
| `CardType` | `string` | Optional | Type of card used in the transaction. |
| `CardScheme` | `string` | Optional | Card scheme used in the transaction, e.g. mastercard, visa. |
| `CardMask` | `string` | Optional | Masked PAN for the payment card used; contains the first six and last four digits. |
| `Issuer` | `string` | Optional | Issuer of the payment card used in the transaction. |
| `IssuerCountry` | `string` | Optional | Country in which the payment card was issued. ISO 3166-1 alpha-3. |
| `ResponseCode` | `string` | Optional | Response code returned by the acquirer during authorisation. |
| `AuthCode` | `string` | Optional | Authorisation code issued by the acquirer/issuer for the transaction, when applicable. |
| `AvsResult` | `string` | Optional | Result of the Address Verification System (AVS) check. |
| `AvsHouseNumberResult` | `string` | Optional | Result of the AVS 'House Number' check. |
| `AvsPostcodeResult` | `string` | Optional | Result of the AVS 'Post Code' check. |
| `CscResult` | `string` | Optional | Result of the Cardholder Security Code (CSC) check. |
| `PayerAuthenticationResult` | `string` | Optional | Result of the Payer Authentication enrollment/authentication checks, format Enrollment/Authentication e.g. Y/A. |
| `PayerIp` | `string` | Optional | IP address of the consumer. Subject to GDPR confirmation; may be removed. |
| `PayerName` | `string` | Optional | Consumer name. Subject to GDPR confirmation; may be removed. |
| `PayerEmail` | `string` | Optional | Email address of the consumer. Subject to GDPR confirmation; may be removed. |
| `PayerPhone` | `string` | Optional | Phone number of the consumer. Subject to GDPR confirmation; may be removed. |
| `IpCountry` | `string` | Optional | Country where the purchase was made. Subject to GDPR confirmation; may be removed. |
| `IpCity` | `string` | Optional | City where the purchase was made. Subject to GDPR confirmation; may be removed. |
| `IpLatitude` | `double?` | Optional | Locational data – latitude. Subject to GDPR confirmation; may be removed. |
| `IpLongitude` | `double?` | Optional | Locational data – longitude. Subject to GDPR confirmation; may be removed. |
| `MerchantCustomData` | `string` | Optional | Base64-encoded custom data supplied by the merchant with the transaction request. Max 1024 bytes. Not used for any processing, purely recorded. |
| `Description` | `string` | Optional | Descriptive text passed in the Payment Request for the transaction. |
| `ParentTransactionId` | `string` | Optional | If the transaction is a full/partial refund, the transactionId of the original/linked sale. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Utilities;

EcommerceTransaction ecommerceTransaction = new EcommerceTransaction
{
    Id = "id8",
    MerchantId = "merchantId4",
    MerchantName = "merchantName8",
    MerchantReference = "merchantReference8",
    Amount = 26.4,
    Currency = "GBP",
    Type = "retail",
    Status = "charged",
    PaymentMethod = "card",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

