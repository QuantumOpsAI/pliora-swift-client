# AcceptPersonalSubscriptionContractRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quoteId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**termsVersion** | **String** | Versão dos termos exibida ao personal. |
**termsAccepted** | **Bool** | Aceite expresso dos termos. |
**recurringChargeAuthorized** | **Bool** | Autorização da cobrança recorrente e de upgrades futuros (D08). |
**billingProfile** | [**PersonalSubscriptionBillingProfileInput**](PersonalSubscriptionBillingProfileInput.md) |  |
**payment** | [**PersonalSubscriptionPaymentChoice**](PersonalSubscriptionPaymentChoice.md) |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
