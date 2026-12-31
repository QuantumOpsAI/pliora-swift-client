# WorkoutAuthoringItemProposal

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **Int** |  |
**submittedAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**clientName** | **String** | Nome do aplicativo da conexão de origem. | [optional]
**exerciseCount** | **Int** |  |
**unresolvedCount** | **Int** | Itens que não estão &#x60;CONFIRMED&#x60;. |
**suggestedCount** | **Int** | Itens &#x60;SUGGESTED&#x60;. |
**timeOver** | **Bool** | Algum treino acima do tempo pedido. |
**reviewDeadline** | **Date** | Em &#x60;PROPOSAL_NEW&#x60;, envio + 24 h; em &#x60;IN_REVIEW&#x60;, última alteração da cópia de trabalho + 14 dias. | [optional]
**expiredReason** | **String** | Só em &#x60;PROPOSAL_EXPIRED&#x60;. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
