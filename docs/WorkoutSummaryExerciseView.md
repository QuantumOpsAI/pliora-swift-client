# WorkoutSummaryExerciseView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exerciseId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**prescribedExerciseId** | **String** | Identidade do exercício na prescrição, a mesma do bundle da sessão. |
**variantId** | **String** | Variante prescrita do exercício. |
**position** | **Int** | Posição prescrita do exercício dentro do treino, começando em 1. É a ordem do personal, não uma ordem de execução escolhida pelo aluno. |
**name** | **String** | Nome do exercício prescrito {ex. \&quot;Supino Reto\&quot;}: o &#x60;displayName&#x60; da prescrição, o rótulo que o personal deu ao exercício. Dado do domínio, preservado verbatim UTF-8 e invariante de locale. |
**setCount** | **Int** | Quantidade de séries prescritas para este exercício; igual ao tamanho de &#x60;sets&#x60;. |
**blockKey** | **String** | Bloco combinado do exercício, quando ele consta num bloco de &#x60;blocks[]&#x60; do treino; ausente fora de bloco. Identificador de máquina. | [optional]
**notes** | **String** | Observação do personal para este exercício, preservada verbatim UTF-8, nunca traduzida nem truncada. Ausente quando não há. | [optional]
**instructionAudio** | [**PrescriptionInstructionAudioRef**](PrescriptionInstructionAudioRef.md) | Referência do áudio de orientação deste exercício no resumo antes de iniciar, presente só em versão publicada, sempre de áudio &#x60;READY&#x60; e com &#x60;durationSeconds&#x60;. Não carrega URL. | [optional]
**instructionPhotos** | [PrescriptionInstructionPhotoRef] | Fotos do aparelho deste exercício no resumo antes de iniciar, na ordem de exibição escolhida pelo personal. Ausência do campo é ausência de foto: nunca lista vazia, nunca &#x60;null&#x60;. Só fotos &#x60;READY&#x60; aparecem, com as dimensões da variante &#x60;FULL&#x60;; nenhuma URL trafega aqui. | [optional]
**cadence** | [**PrescribedCadence**](PrescribedCadence.md) |  | [optional]
**technique** | [**PrescribedTechnique**](PrescribedTechnique.md) |  | [optional]
**equipment** | **String** | Equipamento do exercício em texto legível, como a origem o entrega — o mesmo de &#x60;ExerciseCatalogDetail.equipment&#x60;, do registro do catálogo ou do exercício próprio. Ausente quando a origem não o informa. | [optional]
**primaryMuscles** | **[String]** | Músculos principais do exercício em texto legível, como a origem os entrega — os mesmos de &#x60;ExerciseCatalogDetail.primaryMuscles&#x60;, do registro do catálogo ou do exercício próprio. Ausente quando a origem não os informa. | [optional]
**sets** | [WorkoutSummarySetView] | Séries prescritas do exercício, na ordem de &#x60;setIndex&#x60;. |
**lastComparable** | [**WorkoutSummaryLastComparableView**](WorkoutSummaryLastComparableView.md) |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
