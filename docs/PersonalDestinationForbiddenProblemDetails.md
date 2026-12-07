# PersonalDestinationForbiddenProblemDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | URI estável que identifica a classe do problema. |
**title** | **String** | Resumo legível e estável para a classe do problema. server_localized; &#x60;code&#x60; é a autoridade estável para lógica de cliente, &#x60;title&#x60; nunca deve ser usado como chave de decisão. |
**status** | **Int** |  |
**code** | **String** | &#x60;FORBIDDEN&#x60; é a recusa genérica da superfície; &#x60;RELATIONSHIP_PAUSED&#x60; é o vínculo pausado, &#x60;RELATIONSHIP_INACTIVE&#x60; é o vínculo encerrado ou sem relação vigente e &#x60;SHARING_GRANT_REQUIRED&#x60; é o compartilhamento não vigente. Perda de acesso não é ausência do objeto, e nenhum dos códigos é indisponibilidade. |
**detail** | **String** | Explicação contextual segura para exibição ou diagnóstico. | [optional]
**instance** | **String** | Referência opcional à ocorrência específica do problema. | [optional]
**correlationId** | **String** | Identificador opaco de correlação, repetido em Problem Details quando houver erro. |
**fieldErrors** | [FieldError] | Violações por campo quando a validação do comando falhar. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
