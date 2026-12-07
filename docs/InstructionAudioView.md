# InstructionAudioView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**InstructionAudioState**](InstructionAudioState.md) |  |
**assetId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**mediaVersion** | **String** | Versão opaca da mídia, parte da identidade junto com &#x60;assetId&#x60;. |
**rejectionReason** | [**InstructionAudioRejectionReason**](InstructionAudioRejectionReason.md) |  | [optional]
**durationSeconds** | **Int** | Duração medida pelo servidor, em segundos arredondados para cima; só em &#x60;READY&#x60;. | [optional]
**variants** | [InstructionAudioVariantView] | Variante temporária de leitura, no máximo uma; vazia fora de &#x60;READY&#x60;. |
**updatedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
