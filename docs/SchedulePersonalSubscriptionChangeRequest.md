# SchedulePersonalSubscriptionChangeRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**PersonalSubscriptionScheduledChangeKind**](PersonalSubscriptionScheduledChangeKind.md) |  |
**targetSeats** | **Int** | Vagas depois da redução. | [optional]
**targetOfferId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. | [optional]
**targetOfferVersion** | **Int** | Versão da oferta de destino. | [optional]
**keptRelationshipIds** | **Set<String>** | Vínculos que mantêm acesso quando a carteira excede o destino (D11). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
