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
**expiresAt** | **Date** | Prazo de 24 h da proposta não assumida (jornada §10). Em &#x60;IN_REVIEW&#x60; e nos estados finais repete o último valor gravado e **não** deve ser exibido. |
**origin** | [**WorkoutAuthoringProposalOrigin**](WorkoutAuthoringProposalOrigin.md) |  |
**relationshipId** | **String** | Vínculo de destino; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentLabel** | **String** | Rótulo do aluno já visível na sessão do personal; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentName** | **String** | Nome de exibição do perfil do aluno; só em &#x60;INDIVIDUAL&#x60; com vínculo ativo ou pausado. Ausente em &#x60;TEMPLATE&#x60;, vínculo encerrado, perfil sem nome ou falha de leitura. | [optional]
**parameters** | [**WorkoutAuthoringParameters**](WorkoutAuthoringParameters.md) |  | [optional]
**requestCreatedAt** | **Date** | Criação da solicitação. | [optional]
**requestExpiresAt** | **Date** | Até quando a IA pode reenviar: enquanto &#x60;state &#x3D; PENDING&#x60;, antes deste instante e com &#x60;revision&#x60; abaixo de 5. | [optional]
**reviewDeadline** | **Date** | Prazo da revisão assumida; só em &#x60;IN_REVIEW&#x60;. | [optional]
**endReason** | [**WorkoutAuthoringEndReason**](WorkoutAuthoringEndReason.md) | Presente em &#x60;ACCEPTED&#x60;, &#x60;DISCARDED&#x60; e &#x60;EXPIRED&#x60;. | [optional]
**acceptance** | [**WorkoutAuthoringAcceptanceView**](WorkoutAuthoringAcceptanceView.md) | Resultado do aceite; presente em &#x60;ACCEPTED&#x60;. | [optional]
**templateLimitReached** | **Bool** | Verdadeiro quando o personal está no limite de modelos ativos; enviado em &#x60;PENDING&#x60; e &#x60;IN_REVIEW&#x60;, para o app avisar antes de pedir o nome. | [optional]
**plan** | [**WorkoutAuthoringPlan**](WorkoutAuthoringPlan.md) |  |
**summaries** | [WorkoutAuthoringSummary] |  |
**unresolvedCount** | **Int** | Movimentos ainda sem exercício confirmado; qualquer valor acima de zero bloqueia o aceite. |
**draftComparison** | [**WorkoutAuthoringDraftComparison**](WorkoutAuthoringDraftComparison.md) | Comparação com o rascunho aberto do vínculo; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**revisionChanges** | [WorkoutAuthoringRevisionChange] | Mudanças da última revisão em relação à anterior (jornada §8.3 — exercício trocado, séries, descanso); só presente quando &#x60;revision&#x60; &gt; 1. Só a última revisão pode ser aceita. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
