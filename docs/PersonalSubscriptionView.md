# PersonalSubscriptionView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**PersonalSubscriptionStatus**](PersonalSubscriptionStatus.md) |  |
**readOnly** | **Bool** | Verdadeiro quando o personal está suspenso e só consulta (D25). |
**plan** | [**PersonalSubscriptionPlanView**](PersonalSubscriptionPlanView.md) |  | [optional]
**seats** | [**PersonalSubscriptionSeats**](PersonalSubscriptionSeats.md) |  |
**contractId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. | [optional]
**currentPeriod** | [**PersonalSubscriptionPeriod**](PersonalSubscriptionPeriod.md) |  | [optional]
**trialEndsAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]
**graceDeadline** | **Date** | Instante em que a tolerância acaba e o acesso é suspenso; gravado no ciclo (ADE-28). | [optional]
**nextRenewalDate** | **Date** | Data civil no calendário ISO 8601, sem horário ou timezone. | [optional]
**nextAmount** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) | Valor previsto da próxima renovação. | [optional]
**paymentMethod** | [**PersonalSubscriptionPaymentMethodSummary**](PersonalSubscriptionPaymentMethodSummary.md) |  | [optional]
**openInvoiceCount** | **Int** | Faturas em aberto. |
**withdrawalAvailableUntil** | **Date** | Fim do prazo de desistência autoatendida, quando ainda aberto. | [optional]
**scheduledChanges** | [PersonalSubscriptionScheduledChangeSummary] |  |
**planChangeSuggestion** | [**PersonalSubscriptionPlanChangeSuggestion**](PersonalSubscriptionPlanChangeSuggestion.md) |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
