# WorkoutAuthoringRequestView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**mode** | [**WorkoutAuthoringMode**](WorkoutAuthoringMode.md) |  |
**state** | [**WorkoutAuthoringRequestState**](WorkoutAuthoringRequestState.md) |  |
**revision** | **Int** | Revisão controlada pelo servidor; cada envio válido da IA incrementa. |
**createdAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. |
**relationshipId** | **String** | Vínculo de destino; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentLabel** | **String** | Rótulo do aluno já visível na sessão do personal; só em &#x60;INDIVIDUAL&#x60;. | [optional]
**studentName** | **String** | Nome de exibição do perfil do aluno; só em &#x60;INDIVIDUAL&#x60; com vínculo ativo ou pausado. Ausente em &#x60;TEMPLATE&#x60;, vínculo encerrado, perfil sem nome ou falha de leitura. | [optional]
**expiresAt** | **Date** | Até quando a IA pode enviar (criação + 30 min). | [optional]
**parameters** | [**WorkoutAuthoringParameters**](WorkoutAuthoringParameters.md) |  |
**proposalId** | **String** | Proposta atual quando existe; &#x60;null&#x60; sem proposta. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
