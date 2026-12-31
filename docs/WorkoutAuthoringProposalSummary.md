# WorkoutAuthoringProposalSummary

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**proposalId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**requestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**mode** | [**WorkoutAuthoringMode**](WorkoutAuthoringMode.md) |  |
**state** | [**WorkoutAuthoringProposalState**](WorkoutAuthoringProposalState.md) |  |
**revision** | **Int** | Versão da proposta; só a última pode ser aceita. |
**submittedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**expiresAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**origin** | [**WorkoutAuthoringProposalOrigin**](WorkoutAuthoringProposalOrigin.md) |  |
**studentLabel** | **String** | Rótulo do aluno já visível na sessão do personal; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentName** | **String** | Nome de exibição do perfil do aluno; só em &#x60;INDIVIDUAL&#x60; com vínculo ativo ou pausado. Ausente em &#x60;TEMPLATE&#x60;, vínculo encerrado, perfil sem nome ou falha de leitura. | [optional]
**warningsCount** | **Int** | Total de avisos por treino somados (até 2 por treino × 7). |
**unresolvedCount** | **Int** | Movimentos ainda sem exercício confirmado — os itens \&quot;Escolher exercício\&quot; da revisão. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
