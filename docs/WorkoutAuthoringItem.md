# WorkoutAuthoringItem

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**proposalId** | **String** | Presente quando há proposta (&#x60;PROPOSAL_NEW&#x60;, &#x60;IN_REVIEW&#x60;, &#x60;PROPOSAL_EXPIRED&#x60;). | [optional]
**mode** | [**WorkoutAuthoringMode**](WorkoutAuthoringMode.md) |  |
**state** | [**WorkoutAuthoringItemState**](WorkoutAuthoringItemState.md) |  |
**createdAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**expiresAt** | **Date** | Até quando a IA pode enviar (criação + 30 min). |
**parameters** | [**WorkoutAuthoringParameters**](WorkoutAuthoringParameters.md) |  |
**relationshipId** | **String** | Vínculo de destino; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentName** | **String** | Nome de exibição do perfil do aluno; só em &#x60;INDIVIDUAL&#x60; com vínculo ativo ou pausado. Ausente em &#x60;TEMPLATE&#x60;, vínculo encerrado, perfil sem nome ou falha de leitura. | [optional]
**studentLabel** | **String** | Rótulo do aluno já visível na sessão do personal; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**proposal** | [**WorkoutAuthoringItemProposal**](WorkoutAuthoringItemProposal.md) | Presente quando há &#x60;proposalId&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
