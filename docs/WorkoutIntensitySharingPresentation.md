# WorkoutIntensitySharingPresentation

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**presentationId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**documentRef** | **String** | Referência imutável e opaca do documento apresentado. |
**documentVersion** | **String** | Versão imutável do documento efetivamente apresentado. |
**documentLocale** | [**Locale**](Locale.md) |  |
**documentText** | **String** | Texto exato apresentado, preservado como servido, nunca substituído pelo texto vigente do catálogo. |
**documentSha256** | **String** | SHA-256 dos bytes UTF-8 de &#x60;documentText&#x60;, emitido pelo servidor. |
**expiresAt** | **Date** | Validade absoluta da apresentação — 15 minutos da emissão, nunca prorrogada. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
