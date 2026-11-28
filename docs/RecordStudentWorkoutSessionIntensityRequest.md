# RecordStudentWorkoutSessionIntensityRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**WorkoutIntensitySource**](WorkoutIntensitySource.md) |  |
**nativeStartedAt** | **Date** | Início da sessão medido pelo relógio, preservado; o servidor o compara com a janela da sessão com a tolerância de §4.4. |
**nativeEndedAt** | **Date** | Fim da sessão medido pelo relógio, nunca além da tolerância do agora do servidor. |
**activeDurationSeconds** | **Int** | Duração ativa da sessão, sem pausas; nunca acima do intervalo declarado. |
**averageHeartRateBpm** | **Int** | Média de batimentos por minuto da sessão; exigida por extremos e por zonas. | [optional]
**maximumHeartRateBpm** | **Int** | Pico de batimentos por minuto; nunca abaixo da média e exige a média. | [optional]
**minimumHeartRateBpm** | **Int** | Vale de batimentos por minuto; nunca acima da média e exige a média. | [optional]
**activeEnergyKcal** | **Int** | Energia ativa em quilocalorias, sem a basal (Apple); &#x60;0&#x60; é leitura real. | [optional]
**totalEnergyKcal** | **Int** | Energia total em quilocalorias, com a basal (Wear OS); &#x60;0&#x60; é leitura real. | [optional]
**heartRateZones** | [HeartRateZoneSeconds] | As cinco zonas, um item por &#x60;Z1&#x60;–&#x60;Z5&#x60;, inclusive com &#x60;seconds: 0&#x60;; exige &#x60;averageHeartRateBpm&#x60; e &#x60;zoneModel&#x60;. | [optional]
**zoneModel** | **String** | O modelo dos limites das zonas — da plataforma ou calculado por percentual da referência; proibido sem &#x60;heartRateZones&#x60; (&#x60;422 ZONE_MODEL_WITHOUT_ZONES&#x60;). | [optional]
**maxHeartRateReferenceBpm** | **Int** | A referência de FC máxima usada no cálculo das zonas; só viaja com &#x60;zoneModel&#x60; &#x60;PERCENT_OF_MAX_HEART_RATE&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
