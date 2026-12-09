# PersonalSubscriptionRefundRequestView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refundRequestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**invoiceId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**reasonCode** | [**PersonalSubscriptionRefundReasonCode**](PersonalSubscriptionRefundReasonCode.md) |  |
**status** | **String** | Andamento do pedido. |
**amount** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) | Valor devolvido, quando decidido. | [optional]
**requestedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**decidedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
