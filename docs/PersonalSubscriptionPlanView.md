# PersonalSubscriptionPlanView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offerId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**offerVersion** | **Int** | Versão da oferta aceita. |
**name** | **String** | Nome do plano cadastrado no Admin. |
**pricingModel** | [**PersonalSubscriptionPricingModel**](PersonalSubscriptionPricingModel.md) |  |
**periodicity** | [**PersonalSubscriptionPeriodicity**](PersonalSubscriptionPeriodicity.md) |  |
**price** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) | Preço por vaga (PER_SEAT) ou do plano (FLAT) no período da periodicidade. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
