# AcceptWorkoutAuthoringProposalRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draftResolution** | [**WorkoutAuthoringDraftResolution**](WorkoutAuthoringDraftResolution.md) | Obrigatório quando o vínculo já tem rascunho aberto; sem ele a resposta é &#x60;409 WORKOUT_AUTHORING_OPEN_DRAFT_CONFLICT&#x60;. Proibido sem rascunho aberto, em &#x60;TEMPLATE&#x60; e junto de &#x60;saveAs&#x60; (&#x60;422&#x60;). | [optional]
**saveAs** | **String** | &#x60;TEMPLATE&#x60; só é permitido em proposta &#x60;INDIVIDUAL&#x60; cujo vínculo **deixou de estar ativo** (pausado ou encerrado depois do envio — jornada §10): o aceite cria um modelo independente (&#x60;outcome: TEMPLATE_CREATED&#x60; + &#x60;templateId&#x60;) e **não toca no vínculo**. Com vínculo ainda ativo, ou em proposta &#x60;TEMPLATE&#x60;, é &#x60;422&#x60;; junto de &#x60;draftResolution&#x60; também é &#x60;422&#x60;. Sem &#x60;saveAs&#x60;, vínculo inativo segue &#x60;403 RELATIONSHIP_INACTIVE&#x60;. | [optional]
**name** | **String** | Nome do modelo criado (&#x60;TEMPLATE_CREATED&#x60;) ou do rascunho criado ou substituto (&#x60;DRAFT_CREATED&#x60;, &#x60;DRAFT_REPLACED&#x60;). Obrigatório nesses três desfechos (&#x60;422&#x60; &#x60;name&#x60;/&#x60;required&#x60;); proibido com &#x60;draftResolution: ADD&#x60;, que preserva o nome do rascunho aberto (&#x60;422&#x60; &#x60;name&#x60;/&#x60;not_allowed&#x60;). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
