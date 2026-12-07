# InstructionAudioRecordingNoticeView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentVersion** | **String** | Versão opaca do aviso; o cliente ecoa, não interpreta. |
**documentLocale** | [**Locale**](Locale.md) |  |
**title** | **String** | Título do aviso no locale negociado. |
**documentText** | **String** | Texto exato do aviso no locale negociado. |
**documentSha256** | **String** | SHA-256 dos bytes UTF-8 de &#x60;documentText&#x60;, emitido pelo servidor. |
**acceptanceRequired** | **Bool** | &#x60;true&#x60; quando este personal ainda não aceitou a versão vigente. |
**acceptedVersion** | **String** | Versão do aviso previamente aceita por este personal. | [optional]
**acceptedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
