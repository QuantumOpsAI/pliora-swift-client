# AccountErasureRequestView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**status** | [**AccountErasureRequestStatus**](AccountErasureRequestStatus.md) |  |
**receivedAt** | **Date** | Instante do commit de admissão do pedido no servidor. |
**dueAt** | **Date** | Prazo máximo calculado na admissão (&#x60;receivedAt + executionDeadlineSeconds&#x60;), imutável mesmo se a política mudar ou um hold legal suspender a execução destrutiva. |
**policy** | [**AccountErasurePolicyView**](AccountErasurePolicyView.md) |  |
**reversal** | [**AccountErasureReversalView**](AccountErasureReversalView.md) |  |
**attention** | [**AccountErasureAttentionView**](AccountErasureAttentionView.md) | Presente somente enquanto &#x60;status&#x60; é &#x60;NEEDS_ATTENTION&#x60;. | [optional]
**completedAt** | **Date** | Presente somente quando &#x60;status&#x60; é &#x60;COMPLETED&#x60;. | [optional]
**reversedAt** | **Date** | Presente somente quando &#x60;status&#x60; é &#x60;REVERSED&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
