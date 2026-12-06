# AccountErasurePolicyView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**policyRevision** | **String** | Revisão opaca da política de exclusão aplicada pelo servidor. No pedido é a revisão congelada na admissão; na leitura sem pedido é a revisão vigente. O cliente não infere valor, data nem regra a partir dela. |
**executionDeadlineSeconds** | **Int** | Duração máxima de execução lida da política (&#x60;executionDeadline&#x60;), em segundos. &#x60;dueAt&#x60; do pedido é &#x60;receivedAt&#x60; mais esta duração e não muda quando a política muda nem quando existe hold legal. Nenhum valor é fixado pelo contrato. |
**regretWindowSeconds** | **Int** | Duração da janela de arrependimento lida da política (&#x60;regretWindow&#x60;), em segundos. Zero significa sem janela; um valor positivo significa conta indisponível e dados congelados, sem purga destrutiva antes do fim da janela. O contrato admite ambos sem mudar de forma e não decide &#x60;D-DEL-2&#x60;. |
**professionalCopyMode** | [**AccountErasureProfessionalCopyMode**](AccountErasureProfessionalCopyMode.md) |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
