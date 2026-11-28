# StudentWorkoutSessionIntensityView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessionId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**origin** | **String** | A origem da medida — sempre o sensor do relógio. |
**source** | [**WorkoutIntensitySource**](WorkoutIntensitySource.md) |  |
**nativeStartedAt** | **Date** | Início da sessão medido pelo relógio, preservado como recebido. |
**nativeEndedAt** | **Date** | Fim da sessão medido pelo relógio, preservado como recebido. |
**activeDurationSeconds** | **Int** | Duração ativa da sessão, sem pausas. |
**recordedAt** | **Date** | Instante do servidor em que o resumo foi gravado. |
**averageHeartRateBpm** | **Int** | Média de batimentos por minuto; ausente quando não existe. | [optional]
**maximumHeartRateBpm** | **Int** | Pico de batimentos por minuto; ausente quando não existe. | [optional]
**minimumHeartRateBpm** | **Int** | Vale de batimentos por minuto; ausente quando não existe. | [optional]
**activeEnergyKcal** | **Int** | Energia ativa em quilocalorias, sem a basal; ausente quando não existe. | [optional]
**totalEnergyKcal** | **Int** | Energia total em quilocalorias, com a basal; ausente quando não existe. | [optional]
**heartRateZones** | [HeartRateZoneSeconds] | As zonas gravadas, em ordem &#x60;Z1&#x60;→&#x60;Z5&#x60;; ausente quando não existem. | [optional]
**zoneModel** | **String** | O modelo dos limites das zonas; ausente quando não há zonas. | [optional]
**maxHeartRateReferenceBpm** | **Int** | A referência de FC máxima usada no cálculo; ausente fora de &#x60;PERCENT_OF_MAX_HEART_RATE&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
