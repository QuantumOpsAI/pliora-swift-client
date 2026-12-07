# PrescriptionInstructionAudioUploadIntentView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uploadId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**method** | **String** | Método HTTP da entrega dos bytes; o ciclo publica somente PUT. |
**url** | **String** | Destino temporário e opaco de um PUT; expira em &#x60;expiresAt&#x60; e nunca identifica o áudio. |
**headers** | [InstructionAudioUploadHeader] | Cabeçalhos obrigatórios do PUT; a lista é completa e não deve ser complementada pelo cliente. |
**expiresAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**contentLength** | **Int** | O tamanho declarado no pedido, reconferido na confirmação. |
**maxSizeBytes** | **Int** | Limite de bytes aceito (2097152), limite do produto e não configuração de provedor. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
