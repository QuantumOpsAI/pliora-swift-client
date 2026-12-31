# WorkoutAuthoringRevisionChange

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workoutIndex** | **Int** | Treino afetado na última revisão (posição 0-based). |
**exerciseIndex** | **Int** | Exercício afetado dentro do treino; ausente em mudança de treino inteiro. | [optional]
**change** | **String** |  |
**label** | **String** | Rótulo do movimento ou nome do treino afetado. | [optional]
**previous** | [**WorkoutAuthoringChangeSnapshot**](WorkoutAuthoringChangeSnapshot.md) | Como era antes. &#x60;MOVEMENT_CHANGED&#x60; traz &#x60;label&#x60;; &#x60;SETS_CHANGED&#x60;, &#x60;groups&#x60;; &#x60;REST_CHANGED&#x60;, &#x60;restRange&#x60;; ausente em &#x60;EXERCISE_ADDED&#x60; e &#x60;WORKOUT_ADDED&#x60;. | [optional]
**current** | [**WorkoutAuthoringChangeSnapshot**](WorkoutAuthoringChangeSnapshot.md) | Como ficou, com os mesmos campos por tipo; ausente em &#x60;EXERCISE_REMOVED&#x60; e &#x60;WORKOUT_REMOVED&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
