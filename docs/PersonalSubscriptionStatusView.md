# PersonalSubscriptionStatusView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**PersonalSubscriptionStatus**](PersonalSubscriptionStatus.md) |  |
**readOnly** | **Bool** | Verdadeiro quando o personal está suspenso e só consulta (D25). |
**planName** | **String** | Nome do plano vigente. | [optional]
**pricingModel** | [**PersonalSubscriptionPricingModel**](PersonalSubscriptionPricingModel.md) |  | [optional]
**seats** | [**PersonalSubscriptionSeats**](PersonalSubscriptionSeats.md) |  |
**trialEndsAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]
**graceDeadline** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]
**scheduledChanges** | [PersonalSubscriptionScheduledChangeSummary] |  |
**planChangeSuggested** | **Bool** | Há oferta mais barata para o mesmo uso; o app só informa, sem valor nem link. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
