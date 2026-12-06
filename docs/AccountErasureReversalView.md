# AccountErasureReversalView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**AccountErasureReversalState**](AccountErasureReversalState.md) |  |
**windowEndsAt** | **Date** | Fim da janela calculado na admissão (&#x60;receivedAt + regretWindowSeconds&#x60;). Presente quando a política congelada tem janela positiva, inclusive depois de ela fechar ou ser usada; ausente quando &#x60;regretWindowSeconds&#x60; é zero. | [optional]
**unavailableReason** | [**AccountErasureReversalUnavailableReason**](AccountErasureReversalUnavailableReason.md) | Presente somente quando &#x60;state&#x60; é &#x60;UNAVAILABLE&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
