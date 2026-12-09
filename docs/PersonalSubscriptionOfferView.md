# PersonalSubscriptionOfferView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offerId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**offerVersion** | **Int** | Versão publicada da oferta. |
**name** | **String** | Nome da oferta. |
**description** | **String** | Texto da oferta cadastrado no Admin. | [optional]
**pricingModel** | [**PersonalSubscriptionPricingModel**](PersonalSubscriptionPricingModel.md) |  |
**periodicity** | [**PersonalSubscriptionPeriodicity**](PersonalSubscriptionPeriodicity.md) |  |
**price** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) | Preço por vaga (PER_SEAT) ou do plano (FLAT), já com o desconto do pré-pago. |
**minSeats** | **Int** | Mínimo de vagas. |
**maxSeats** | **Int** | Máximo de vagas; ausente em plano sem teto. | [optional]
**paymentMethods** | Set<PersonalSubscriptionPaymentMethodType> |  |
**trial** | [**PersonalSubscriptionTrialTerms**](PersonalSubscriptionTrialTerms.md) |  | [optional]
**graceDays** | **Int** | Dias de tolerância contados do vencimento. |
**termsVersion** | **String** | Versão dos termos que o aceite registra. |
**priceLock** | [**PersonalSubscriptionPriceLock**](PersonalSubscriptionPriceLock.md) |  | [optional]
**source** | [**PersonalSubscriptionOfferSource**](PersonalSubscriptionOfferSource.md) |  |
**expiresAt** | **Date** | Fim da janela de venda da campanha ou da proposta. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
