# AccountErasureSurfaceView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currentPolicy** | [**AccountErasurePolicyView**](AccountErasurePolicyView.md) | Política vigente nesta leitura, usada antes de criar um pedido. |
**presentation** | [**AccountErasurePresentationView**](AccountErasurePresentationView.md) | Textos legais do fluxo já resolvidos pelo servidor. Ausente ou nula quando não há documento configurado ou quando o servidor não consegue resolver todos os parâmetros; nesse caso o app NÃO apresenta a confirmação. Quando &#x60;request&#x60; existe, os blocos de recibo e estado que dependem de &#x60;requestedAt&#x60;, protocolo, &#x60;executionDeadlineDate&#x60; ou &#x60;regretWindowEndsAt&#x60; já vêm resolvidos neste mesmo &#x60;presentation&#x60;; não existe segundo mecanismo. | [optional]
**request** | [**AccountErasureRequestView**](AccountErasureRequestView.md) | Pedido mais recente da conta autenticada, quando existe. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
