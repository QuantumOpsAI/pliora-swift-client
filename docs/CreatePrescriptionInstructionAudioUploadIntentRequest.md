# CreatePrescriptionInstructionAudioUploadIntentRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contentType** | [**InstructionAudioUploadContentType**](InstructionAudioUploadContentType.md) |  |
**contentLength** | **Int** | Tamanho exato do corpo do PUT, em bytes, no máximo 2 MB (2097152). |
**checksumSha256** | **String** | SHA-256 do conteúdo em minúsculas hexadecimais, reconferido na confirmação. |
**durationSeconds** | **Int** | Duração declarada do áudio, em segundos arredondados para cima, no máximo 60. |
**recordingNoticeVersion** | **String** | Versão vigente do aviso de gravação aceita pelo personal; se não for a vigente, &#x60;409&#x60;. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
