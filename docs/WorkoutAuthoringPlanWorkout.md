# WorkoutAuthoringPlanWorkout

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Nome do treino no rascunho ou modelo criado pelo aceite (vira &#x60;PrescriptionDraftWorkout.name&#x60;). A proposta da IA chega sem nome; o app o preenche na cópia de trabalho e o personal pode ajustá-lo. Ausente em qualquer treino da cópia exibida, o aceite responde &#x60;422&#x60; com &#x60;fieldErrors[].field &#x3D; plan.workouts[&lt;i&gt;].name&#x60; e &#x60;code &#x3D; required&#x60;. O servidor nunca gera nome. | [optional]
**exercises** | [WorkoutAuthoringPlanExercise] |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
