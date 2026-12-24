# WorkoutAuthoringConnectionView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connectionId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**clientName** | **String** | Aplicativo verificado da conexão, como \&quot;Claude — claude.ai\&quot;. |
**status** | [**WorkoutAuthoringConnectionStatus**](WorkoutAuthoringConnectionStatus.md) |  |
**scopes** | Set<WorkoutAuthoringScope> |  |
**connectedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**lastUsedAt** | **Date** | Última chamada da conexão; &#x60;null&#x60; quando nunca usada. |
**revokedAt** | **Date** | Quando revogada; só com &#x60;REVOKED&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
