
# Transaction Type

Type of transaction/fee recorded in the Settlement (and, by reference, POS Reporting) API.

## Enumeration

`TransactionType`

## Fields

| Name |
|  --- |
| `Retail` |
| `Credit` |
| `Retailapm` |
| `Creditapm` |
| `Unique` |
| `Declinedtxn` |
| `Minimummonthlyservicecharge` |
| `Pcifee` |
| `Merchantmonthlyfee` |
| `Motofee` |
| `Zashappfee` |
| `Airtimeservicefee` |
| `Settlementfee` |
| `Settlementfeetrans` |
| `Oneoffterminalcost` |
| `Oneoffterminalsetupfee` |
| `Monthlyrentfee` |
| `Fasterfundingmonthlyfee` |
| `Monthlygatewayfee` |
| `Axeptservicessubscriptionfees` |
| `Oneoffcharge` |
| `Oneoffchargewvat` |
| `Retailcbk` |
| `Creditcbk` |
| `Retail2Prs` |
| `Unique2Prs` |
| `Uniquecbk` |
| `EnumRetailcollaborationrdr` |
| `Adjustmentduetomanualpayment` |
| `Accountreplenishment` |
| `Negativebalancetoddinvoice` |
| `Creditnotif` |
| `Feecollectionout` |
| `Feecollectioninc` |
| `Feecollectioncbkout` |
| `Fundsdisbout` |
| `Fundsdisbinc` |
| `Debitaccount` |
| `Creditaccount` |
| `Feesadjustment` |
| `Holdsettlement` |
| `Releasefunds` |
| `Transfertosecuritydeposit` |

## Example

```csharp
using DnaPaymentsPartnerReportingSettlementApIs.Standard.Models;

TransactionType transactionType = TransactionType.Releasefunds;
```

