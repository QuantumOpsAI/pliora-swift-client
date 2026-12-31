# WorkoutAuthoringPlanWorkout

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Nome do treino no rascunho ou modelo criado pelo aceite (vira &#x60;PrescriptionDraftWorkout.name&#x60;). O servidor preenche, na primeira leitura, com o nome dado pela IA (até 40 caracteres), e o personal pode ajustá-lo. Ao receber o nome da IA, &#x60;\&quot;\&quot;&#x60; já é recusado pelo schema da ferramenta (&#x60;minLength: 1&#x60;); texto só com espaços passa pelo schema e, depois de aparado pelo servidor, conta como ausente. O servidor exige começo com letra ou dígito e, depois, só letras, dígitos, espaço e &#x60; · - / &amp; ,&#x60;, sem quebra de linha, tabulação, caractere de controle ou invisível; a violação é &#x60;INVALID_TEXT&#x60;, com o &#x60;path&#x60; do campo e sem repetir o valor recusado. Ausente em qualquer treino da cópia exibida, o aceite responde &#x60;422&#x60; com &#x60;fieldErrors[].field &#x3D; plan.workouts[&lt;i&gt;].name&#x60; e &#x60;code &#x3D; required&#x60;. O servidor não inventa nome. | [optional]
**exercises** | [WorkoutAuthoringPlanExercise] |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
