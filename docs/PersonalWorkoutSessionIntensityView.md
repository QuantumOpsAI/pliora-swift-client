# PersonalWorkoutSessionIntensityView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessionId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**origin** | **String** | A origem da medida — sempre o sensor do relógio. |
**activeDurationSeconds** | **Int** | Duração ativa da sessão, sem pausas. |
**averageHeartRateBpm** | **Int** | Média de batimentos por minuto; ausente quando não existe. | [optional]
**maximumHeartRateBpm** | **Int** | Pico de batimentos por minuto; ausente quando não existe. | [optional]
**activeEnergyKcal** | **Int** | Energia ativa em quilocalorias, sem a basal; ausente quando não existe. | [optional]
**totalEnergyKcal** | **Int** | Energia total em quilocalorias, com a basal; ausente quando não existe. | [optional]
**heartRateZones** | [PersonalHeartRateZoneSeconds] | As cinco zonas em ordem &#x60;Z1&#x60;→&#x60;Z5&#x60;, cada uma só com zona e segundos. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
