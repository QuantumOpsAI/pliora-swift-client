# WorkoutAuthoringProposalView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**proposalId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**requestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**mode** | [**WorkoutAuthoringMode**](WorkoutAuthoringMode.md) |  |
**state** | [**WorkoutAuthoringProposalState**](WorkoutAuthoringProposalState.md) |  |
**revision** | **Int** | Revisão controlada pelo servidor; só a última pode ser aceita. |
**submittedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**expiresAt** | **Date** | Vencimento da proposta sem revisão (jornada §10, 24 h); depois dele some da caixa. |
**origin** | [**WorkoutAuthoringProposalOrigin**](WorkoutAuthoringProposalOrigin.md) |  |
**relationshipId** | **String** | Vínculo de destino; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentLabel** | **String** | Rótulo do aluno já visível na sessão do personal; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**plan** | [**WorkoutAuthoringPlan**](WorkoutAuthoringPlan.md) |  |
**summaries** | [WorkoutAuthoringSummary] |  |
**unresolvedCount** | **Int** | Movimentos ainda sem exercício confirmado; qualquer valor acima de zero bloqueia o aceite. |
**draftComparison** | [**WorkoutAuthoringDraftComparison**](WorkoutAuthoringDraftComparison.md) | Comparação com o rascunho aberto do vínculo; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**revisionChanges** | [WorkoutAuthoringRevisionChange] | Mudanças da última revisão em relação à anterior (jornada §8.3 — exercício trocado, séries, descanso); só presente quando &#x60;revision&#x60; &gt; 1. Só a última revisão pode ser aceita. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
