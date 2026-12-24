# CreateWorkoutAuthoringRequestRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mode** | [**WorkoutAuthoringMode**](WorkoutAuthoringMode.md) |  |
**relationshipId** | **String** | Vínculo **ativo** do aluno de destino; obrigatório em &#x60;INDIVIDUAL&#x60; e proibido em &#x60;TEMPLATE&#x60;. Vínculo alheio é &#x60;404&#x60;; pausado ou encerrado é &#x60;403 RELATIONSHIP_INACTIVE&#x60;. | [optional]
**goal** | [**WorkoutAuthoringGoal**](WorkoutAuthoringGoal.md) |  |
**level** | [**WorkoutAuthoringLevel**](WorkoutAuthoringLevel.md) |  |
**workoutCount** | **Int** |  |
**minutesPerWorkout** | **Int** |  |
**equipment** | Set<WorkoutAuthoringEquipment> |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
