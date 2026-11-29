# ExerciseIntensity

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exerciseExecutionId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**averageHeartRateBpm** | **Int** | Média de batimentos por minuto do exercício. | [optional]
**maximumHeartRateBpm** | **Int** | Pico de batimentos por minuto do exercício; exige a média e nunca é menor que ela. | [optional]
**activeEnergyKcal** | **Int** | Energia ativa em quilocalorias, sem a basal; só viaja quando o resumo a tem. | [optional]
**totalEnergyKcal** | **Int** | Energia total em quilocalorias, com a basal; só viaja quando o resumo a tem. | [optional]
**sets** | [SetIntensity] | As séries executadas do exercício, &#x60;setExecutionId&#x60; único, cada uma só com batimentos; ausente quando o relógio não cobriu as séries. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
