# NewsletterEmailChallengeRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **String** | Endereço do visitante, normalizado no servidor; pontos e plus-tags são preservados. Não identifica lead, conta nem elegibilidade: a resposta é sempre o mesmo 202 neutro para endereço novo, inscrito, suprimido ou descadastrado (§8.2). |
**presentationRef** | **String** | 32 bytes aleatórios em base64url sem padding: exatamente 43 caracteres, com o último restrito aos que codificam 32 bytes (pliora-docs architecture/admin-operations/contracts.md §8.1). Opaco; não identifica pessoa, lead, conta nem e-mail. |
**affirmed** | **Bool** |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
