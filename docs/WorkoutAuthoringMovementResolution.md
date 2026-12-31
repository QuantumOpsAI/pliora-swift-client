# WorkoutAuthoringMovementResolution

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**WorkoutAuthoringResolutionStatus**](WorkoutAuthoringResolutionStatus.md) |  |
**suggestedExerciseRef** | **String** | Exercício sugerido pelo servidor para o movimento; o personal confirma ou troca. | [optional]
**exerciseRef** | **String** | Exercício real confirmado pelo personal para o movimento — obrigatório com &#x60;CONFIRMED&#x60; e proibido com &#x60;SUGGESTED&#x60; ou &#x60;PENDING&#x60;. | [optional]
**prescribedVariantId** | **String** | Variante do exercício confirmado que será prescrita (a mesma forma de &#x60;PrescriptionDraftExercise.prescribedVariantId&#x60;) — obrigatória com &#x60;CONFIRMED&#x60; e proibida com &#x60;SUGGESTED&#x60; ou &#x60;PENDING&#x60;. | [optional]
**displayName** | **String** | Nome do exercício na prescrição, preenchido pelo app com o nome exibido na busca no momento da escolha e ajustável pelo personal; preservado verbatim UTF-8 e copiado para &#x60;PrescriptionDraftExercise.displayName&#x60; no aceite — obrigatório com &#x60;CONFIRMED&#x60; e proibido com &#x60;SUGGESTED&#x60; ou &#x60;PENDING&#x60;. | [optional]
**suggestionSource** | [**WorkoutAuthoringSuggestionSource**](WorkoutAuthoringSuggestionSource.md) | Origem da sugestão. Presente com &#x60;SUGGESTED&#x60;; permanece em &#x60;CONFIRMED&#x60; quando a confirmação aceitou a sugestão sem troca. Só em resposta. | [optional]
**suggestedVariantId** | **String** | Variante sugerida; presente com &#x60;SUGGESTED&#x60;. Só em resposta. | [optional]
**suggestedDisplayName** | **String** | Nome do exercício sugerido; presente com &#x60;SUGGESTED&#x60;. Só em resposta. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
