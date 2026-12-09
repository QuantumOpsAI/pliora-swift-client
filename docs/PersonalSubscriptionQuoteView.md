# PersonalSubscriptionQuoteView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quoteId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**purpose** | [**PersonalSubscriptionQuotePurpose**](PersonalSubscriptionQuotePurpose.md) |  |
**subscriptionRevision** | **Int** | Revisão da assinatura em que a cotação foi feita. |
**lines** | [PersonalSubscriptionQuoteLine] |  |
**total** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) |  |
**waivedBelowMinimum** | **Bool** | Verdadeiro quando o total ficou abaixo da cobrança mínima e foi isento. |
**nextRenewalDate** | **Date** | Data civil no calendário ISO 8601, sem horário ou timezone. | [optional]
**nextMonthlyAmount** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) |  | [optional]
**expiresAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
