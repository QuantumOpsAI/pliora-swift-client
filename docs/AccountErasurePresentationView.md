# AccountErasurePresentationView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentId** | **String** | Identificador estável do documento legal canônico dos textos do fluxo de exclusão de conta. É código de máquina, não título exibido. |
**documentVersion** | **String** | Versão editorial do documento legal efetivamente servido. O cliente compara a versão sem inferir data, ordem nem significado dela. |
**policyVersion** | **String** | Versão da política de exclusão cujos parâmetros o servidor usou para resolver estes blocos. Antes da admissão corresponde a &#x60;currentPolicy.policyRevision&#x60;; com pedido, à revisão congelada em &#x60;request.policy.policyRevision&#x60;. O cliente não infere número, data nem regra. |
**locale** | [**Locale**](Locale.md) | Tag BCP 47 do locale efetivamente negociado e usado nos textos servidos. |
**contentSha256** | **String** | SHA-256 hex do conteúdo efetivamente servido. O servidor calcula sobre os bytes UTF-8 da sequência canônica formada, para cada bloco na ordem enviada, por &#x60;key&#x60;, U+0000, &#x60;text&#x60; e U+0000; chaves, ordem e textos já resolvidos ficam vinculados. O cliente usa o digest como evidência da apresentação e não precisa recalculá-lo. |
**blocks** | [AccountErasureTextBlockView] | Lista ordenada dos blocos que valem para a conta e para o regime vigentes. O servidor já escolheu as variantes de ator, de janela e de registro profissional, bem como os blocos de recibo ou de estado aplicáveis à leitura; cada &#x60;key&#x60; aparece no máximo uma vez e a ordem é a ordem editorial de apresentação. O cliente não reordena nem supõe que uma chave sempre exista. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
