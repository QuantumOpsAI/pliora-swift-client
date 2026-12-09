# InstructionPhotoView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**InstructionPhotoState**](InstructionPhotoState.md) |  |
**assetId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**mediaVersion** | **String** | Versão opaca da mídia, parte da identidade junto com &#x60;assetId&#x60;. |
**rejectionReason** | [**InstructionPhotoRejectionReason**](InstructionPhotoRejectionReason.md) |  | [optional]
**widthPixels** | **Int** | Largura da variante &#x60;FULL&#x60;, em pixels; só em &#x60;READY&#x60;. | [optional]
**heightPixels** | **Int** | Altura da variante &#x60;FULL&#x60;, em pixels; só em &#x60;READY&#x60;. | [optional]
**variants** | [InstructionPhotoVariantView] | As duas variantes temporárias de leitura, uma &#x60;THUMBNAIL&#x60; e uma &#x60;FULL&#x60;; presentes somente em &#x60;READY&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
