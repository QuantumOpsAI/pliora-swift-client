# PersonalWorkoutAuthoringAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**acceptWorkoutAuthoringProposal**](PersonalWorkoutAuthoringAPI.md#acceptworkoutauthoringproposal) | **POST** /personal/workout-authoring/proposals/{proposalId}/acceptance | Aceitar a proposta — modelo vira modelo, individual vira rascunho
[**cancelWorkoutAuthoringRequest**](PersonalWorkoutAuthoringAPI.md#cancelworkoutauthoringrequest) | **POST** /personal/workout-authoring/requests/{requestId}/cancellation | Cancelar uma solicitação de autoria
[**createWorkoutAuthoringRequest**](PersonalWorkoutAuthoringAPI.md#createworkoutauthoringrequest) | **POST** /personal/workout-authoring/requests | Preparar uma solicitação de autoria para a IA do personal
[**discardWorkoutAuthoringProposal**](PersonalWorkoutAuthoringAPI.md#discardworkoutauthoringproposal) | **POST** /personal/workout-authoring/proposals/{proposalId}/discard | Descartar a proposta, sem efeito para o aluno
[**getWorkoutAuthoringProposal**](PersonalWorkoutAuthoringAPI.md#getworkoutauthoringproposal) | **GET** /personal/workout-authoring/proposals/{proposalId} | Ver uma proposta da IA: plano, totais, avisos e resolução de movimentos
[**getWorkoutAuthoringRequest**](PersonalWorkoutAuthoringAPI.md#getworkoutauthoringrequest) | **GET** /personal/workout-authoring/requests/{requestId} | Ver uma solicitação de autoria, com estado, revisão e proposta atual
[**getWorkoutAuthoringRequestDefaults**](PersonalWorkoutAuthoringAPI.md#getworkoutauthoringrequestdefaults) | **GET** /personal/workout-authoring/request-defaults | Ler os parâmetros lembrados para a próxima solicitação
[**listWorkoutAuthoringConnections**](PersonalWorkoutAuthoringAPI.md#listworkoutauthoringconnections) | **GET** /personal/workout-authoring/connections | Listar as conexões de IA do personal
[**listWorkoutAuthoringItems**](PersonalWorkoutAuthoringAPI.md#listworkoutauthoringitems) | **GET** /personal/workout-authoring/items | Listar \&quot;Minha IA\&quot; — pedidos e propostas do personal numa lista única
[**listWorkoutAuthoringProposals**](PersonalWorkoutAuthoringAPI.md#listworkoutauthoringproposals) | **GET** /personal/workout-authoring/proposals | Listar as propostas de treino recebidas das IAs (\&quot;Propostas de treino\&quot;)
[**listWorkoutAuthoringRequests**](PersonalWorkoutAuthoringAPI.md#listworkoutauthoringrequests) | **GET** /personal/workout-authoring/requests | Listar as solicitações abertas e pendentes do personal
[**revokeAllWorkoutAuthoringConnections**](PersonalWorkoutAuthoringAPI.md#revokeallworkoutauthoringconnections) | **POST** /personal/workout-authoring/connections/revocation | Revogar todas as conexões de IA do personal de uma vez
[**revokeWorkoutAuthoringConnection**](PersonalWorkoutAuthoringAPI.md#revokeworkoutauthoringconnection) | **POST** /personal/workout-authoring/connections/{connectionId}/revocation | Revogar uma conexão de IA
[**startWorkoutAuthoringProposalReview**](PersonalWorkoutAuthoringAPI.md#startworkoutauthoringproposalreview) | **POST** /personal/workout-authoring/proposals/{proposalId}/review | Assumir a revisão da proposta — a IA não atualiza mais
[**updateWorkoutAuthoringProposalWorkingCopy**](PersonalWorkoutAuthoringAPI.md#updateworkoutauthoringproposalworkingcopy) | **PUT** /personal/workout-authoring/proposals/{proposalId}/working-copy | Substituir a cópia de trabalho da proposta em revisão


# **acceptWorkoutAuthoringProposal**
```swift
    open class func acceptWorkoutAuthoringProposal(proposalId: String, idempotencyKey: String, ifMatch: String, acceptWorkoutAuthoringProposalRequest: AcceptWorkoutAuthoringProposalRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringAcceptanceView?, _ error: Error?) -> Void)
```

Aceitar a proposta — modelo vira modelo, individual vira rascunho

**Aceitar a proposta** (`DOC-MCP-WORKOUT-AUTHORING` §6, jornada §9–§10). Só a última revisão, de `IN_REVIEW`, consumindo **a cópia de trabalho atual exibida** — a que o `If-Match` desta chamada garante: divergente é `412` sem gravar. Qualquer movimento `PENDING` ou `SUGGESTED` bloqueia com `409 WORKOUT_AUTHORING_UNRESOLVED_MOVEMENTS` — cada exercício precisa estar `CONFIRMED` na cópia de trabalho antes. Em `TEMPLATE` o resultado é um modelo novo e independente (\"Salvar como modelo\"). Em `INDIVIDUAL`, com o vínculo **ativo**, o resultado é o rascunho do vínculo (\"Criar rascunho para [aluno]\"): se **não houver** rascunho aberto ele é criado; se **houver**, `draftResolution` é obrigatório — `REPLACE` (substitui o rascunho aberto) ou `ADD` (importa os treinos da proposta para ele) — e sem ele a resposta é `409 WORKOUT_AUTHORING_OPEN_DRAFT_CONFLICT` com o `openDraftId`; `draftResolution` enviado sem rascunho aberto ou em `TEMPLATE` é `422`. A `note` presente na cópia de trabalho de um exercício confirmado é gravada como observação do exercício no destino. **Vínculo que deixou de estar ativo** (pausado ou encerrado depois do envio — jornada §10): sem `saveAs` a resposta é `403 RELATIONSHIP_INACTIVE`; com `saveAs: TEMPLATE` o aceite cria um modelo **independente** (`outcome: TEMPLATE_CREATED` + `templateId`) e **não toca no vínculo**. `saveAs` com vínculo ainda ativo, ou em proposta `TEMPLATE`, é `422`; `saveAs` junto de `draftResolution` também é `422`. `name` é obrigatório nos desfechos `TEMPLATE_CREATED`, `DRAFT_CREATED` e `DRAFT_REPLACED`: ausente, a resposta é `422` com `fieldErrors[].field = name` e `code = required`. Com `draftResolution: ADD`, `name` é proibido porque o rascunho aberto preserva o próprio nome; enviado, a resposta é `422` com `fieldErrors[].field = name` e `code = not_allowed`. Todo treino da cópia exibida precisa ter `name` no aceite; ausente, a resposta é `422` com `fieldErrors[].field = plan.workouts[<i>].name` e `code = required` — o servidor nunca gera nome. Nunca mescla em silêncio e **nada publica, ativa ou atribui**: a ficha ativa, a agenda e o acesso do aluno só mudam nas ações normais da prescrição. `Idempotency-Key` + `If-Match`; a mesma chave com corpo diferente é `409 IDEMPOTENCY_CONFLICT`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let proposalId = "proposalId_example" // String | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let ifMatch = "ifMatch_example" // String | O `ETag` **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga `*` não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou `*` é `428 PRECONDITION_REQUIRED`; divergente é `412 PRECONDITION_FAILED`, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho.
let acceptWorkoutAuthoringProposalRequest = AcceptWorkoutAuthoringProposalRequest(draftResolution: WorkoutAuthoringDraftResolution(), saveAs: "saveAs_example", name: "name_example") // AcceptWorkoutAuthoringProposalRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Aceitar a proposta — modelo vira modelo, individual vira rascunho
PersonalWorkoutAuthoringAPI.acceptWorkoutAuthoringProposal(proposalId: proposalId, idempotencyKey: idempotencyKey, ifMatch: ifMatch, acceptWorkoutAuthoringProposalRequest: acceptWorkoutAuthoringProposalRequest, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **proposalId** | **String** | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **ifMatch** | **String** | O &#x60;ETag&#x60; **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga &#x60;*&#x60; não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou &#x60;*&#x60; é &#x60;428 PRECONDITION_REQUIRED&#x60;; divergente é &#x60;412 PRECONDITION_FAILED&#x60;, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho. |
 **acceptWorkoutAuthoringProposalRequest** | [**AcceptWorkoutAuthoringProposalRequest**](AcceptWorkoutAuthoringProposalRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringAcceptanceView**](WorkoutAuthoringAcceptanceView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancelWorkoutAuthoringRequest**
```swift
    open class func cancelWorkoutAuthoringRequest(requestId: String, idempotencyKey: String, ifMatch: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringRequestView?, _ error: Error?) -> Void)
```

Cancelar uma solicitação de autoria

**Cancelar solicitação**, pelo personal (`DOC-MCP-WORKOUT-AUTHORING` §6): a solicitação vai a `CLOSED` e a referência externa deixa de responder para a IA. Vale só para solicitação **sem proposta**: com proposta enviada, ou de `CLOSED`, é `409 WORKOUT_AUTHORING_STATE_CONFLICT` — apagar a proposta é `discardWorkoutAuthoringProposal`. **Pedido sem corpo**, com `Idempotency-Key` e `If-Match` (o `ETag` da última leitura): ausente/vazio/`*` é `428`, divergente é `412` sem gravar, e o replay conhecido é avaliado antes da versão.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let requestId = "requestId_example" // String | Solicitação de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let ifMatch = "ifMatch_example" // String | O `ETag` **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga `*` não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou `*` é `428 PRECONDITION_REQUIRED`; divergente é `412 PRECONDITION_FAILED`, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Cancelar uma solicitação de autoria
PersonalWorkoutAuthoringAPI.cancelWorkoutAuthoringRequest(requestId: requestId, idempotencyKey: idempotencyKey, ifMatch: ifMatch, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **requestId** | **String** | Solicitação de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **ifMatch** | **String** | O &#x60;ETag&#x60; **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga &#x60;*&#x60; não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou &#x60;*&#x60; é &#x60;428 PRECONDITION_REQUIRED&#x60;; divergente é &#x60;412 PRECONDITION_FAILED&#x60;, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringRequestView**](WorkoutAuthoringRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createWorkoutAuthoringRequest**
```swift
    open class func createWorkoutAuthoringRequest(idempotencyKey: String, createWorkoutAuthoringRequestRequest: CreateWorkoutAuthoringRequestRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringRequestView?, _ error: Error?) -> Void)
```

Preparar uma solicitação de autoria para a IA do personal

**Criar solicitação de autoria** (`DOC-MCP-WORKOUT-AUTHORING` §6–§8, jornada §5–§6). É o \"Criar com minha IA\": o personal escolhe `mode` `TEMPLATE` (modelo reutilizável, sem aluno) ou `INDIVIDUAL` (rascunho para um aluno, com `relationshipId` de vínculo **ativo** — pausado ou encerrado é `403 RELATIONSHIP_INACTIVE`), e os parâmetros da tarefa: objetivo, nível, quantidade de treinos, teto de minutos por treino e equipamentos. Nada é importado do perfil ou da anamnese, e nenhum nome de aluno é necessário além do identificador do vínculo — a referência que a IA recebe é opaca e derivada pelo servidor, nunca por este corpo. O servidor liga a solicitação à sessão do personal e, depois, à conexão de IA que a usar primeiro. `Idempotency-Key` é obrigatória: a repetição da mesma chave com o mesmo corpo devolve a solicitação original; a mesma chave com corpo diferente é `409 IDEMPOTENCY_CONFLICT`. O limite de solicitações abertas por personal é `409 WORKOUT_AUTHORING_REQUEST_LIMIT` quando excedido. Com `mode = TEMPLATE` e o limite de modelos ativos já atingido, a resposta é `409 TEMPLATE_LIMIT_REACHED` (o mesmo problema do aceite), sem criar a solicitação. **Nada aqui publica, ativa ou atribui** — criar a solicitação não tem efeito sobre nenhum aluno.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let createWorkoutAuthoringRequestRequest = CreateWorkoutAuthoringRequestRequest(mode: WorkoutAuthoringMode(), relationshipId: "relationshipId_example", goal: WorkoutAuthoringGoal(), level: WorkoutAuthoringLevel(), workoutCount: 123, minutesPerWorkout: 123, equipment: [WorkoutAuthoringEquipment()]) // CreateWorkoutAuthoringRequestRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Preparar uma solicitação de autoria para a IA do personal
PersonalWorkoutAuthoringAPI.createWorkoutAuthoringRequest(idempotencyKey: idempotencyKey, createWorkoutAuthoringRequestRequest: createWorkoutAuthoringRequestRequest, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **createWorkoutAuthoringRequestRequest** | [**CreateWorkoutAuthoringRequestRequest**](CreateWorkoutAuthoringRequestRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringRequestView**](WorkoutAuthoringRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **discardWorkoutAuthoringProposal**
```swift
    open class func discardWorkoutAuthoringProposal(proposalId: String, idempotencyKey: String, ifMatch: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringProposalView?, _ error: Error?) -> Void)
```

Descartar a proposta, sem efeito para o aluno

**Descartar a proposta** (`DOC-MCP-WORKOUT-AUTHORING` §6, jornada §9): vai a `DISCARDED`, **sem efeito para o aluno** — a ficha ativa, a agenda e o acesso não mudam, e a IA perde qualquer escrita restante naquela proposta. De estado terminal já é `409 WORKOUT_AUTHORING_STATE_CONFLICT`. **Pedido sem corpo**, com `Idempotency-Key` e `If-Match`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let proposalId = "proposalId_example" // String | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let ifMatch = "ifMatch_example" // String | O `ETag` **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga `*` não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou `*` é `428 PRECONDITION_REQUIRED`; divergente é `412 PRECONDITION_FAILED`, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Descartar a proposta, sem efeito para o aluno
PersonalWorkoutAuthoringAPI.discardWorkoutAuthoringProposal(proposalId: proposalId, idempotencyKey: idempotencyKey, ifMatch: ifMatch, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **proposalId** | **String** | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **ifMatch** | **String** | O &#x60;ETag&#x60; **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga &#x60;*&#x60; não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou &#x60;*&#x60; é &#x60;428 PRECONDITION_REQUIRED&#x60;; divergente é &#x60;412 PRECONDITION_FAILED&#x60;, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringProposalView**](WorkoutAuthoringProposalView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWorkoutAuthoringProposal**
```swift
    open class func getWorkoutAuthoringProposal(proposalId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringProposalView?, _ error: Error?) -> Void)
```

Ver uma proposta da IA: plano, totais, avisos e resolução de movimentos

**Detalhe da proposta** para revisão (`DOC-MCP-WORKOUT-AUTHORING` §6–§7, jornada §8): plano proposto por treino, totais e minutos estimados por sessão, avisos (`TIME_OVER`, `PARTIAL_TIME`), `origin` (aplicativo de origem), `expiresAt` (vencimento, 24 h sem revisão) e a **resolução de cada movimento** para exercício real — `SUGGESTED` traz a correspondência proposta pelo servidor, `CONFIRMED` traz o `exerciseRef` confirmado pelo personal, e `PENDING` ou `SUGGESTED` bloqueiam o aceite (\"Escolher exercício\", contados em `unresolvedCount`). Quando a IA reenviou antes da abertura, `revisionChanges` (só com `revision` > 1) lista as mudanças da última revisão em relação à anterior — a comparação entre versões da jornada §8.3. Em `INDIVIDUAL`, `draftComparison` compara com o rascunho aberto do vínculo quando houver. Só a **última revisão** pode ser aceita. Proposta `ACCEPTED`, `DISCARDED` ou `EXPIRED` também responde `200`, com `endReason`, enquanto o registro existir; `404` uniforme só para proposta inexistente, de outro personal, de solicitação cancelada sem proposta ou de registro já apagado. Escritas em estado final continuam `409`. O `ETag` desta resposta é o validador exigido pelo `If-Match` dos comandos da proposta.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let proposalId = "proposalId_example" // String | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ver uma proposta da IA: plano, totais, avisos e resolução de movimentos
PersonalWorkoutAuthoringAPI.getWorkoutAuthoringProposal(proposalId: proposalId, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **proposalId** | **String** | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringProposalView**](WorkoutAuthoringProposalView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWorkoutAuthoringRequest**
```swift
    open class func getWorkoutAuthoringRequest(requestId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringRequestView?, _ error: Error?) -> Void)
```

Ver uma solicitação de autoria, com estado, revisão e proposta atual

**Detalhe da solicitação** (`DOC-MCP-WORKOUT-AUTHORING` §6): estado `OPEN`, `PENDING` ou `CLOSED`, `revision` (0–5, incrementa a cada envio válido da IA), os parâmetros e a proposta atual quando houver. Solicitação inexistente, de outro personal ou expirada responde `404` uniforme — a existência nunca é confirmada a terceiros. O `ETag` desta resposta é o validador exigido pelo `If-Match` do cancelamento.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let requestId = "requestId_example" // String | Solicitação de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ver uma solicitação de autoria, com estado, revisão e proposta atual
PersonalWorkoutAuthoringAPI.getWorkoutAuthoringRequest(requestId: requestId, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **requestId** | **String** | Solicitação de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringRequestView**](WorkoutAuthoringRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWorkoutAuthoringRequestDefaults**
```swift
    open class func getWorkoutAuthoringRequestDefaults(acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringRequestDefaults?, _ error: Error?) -> Void)
```

Ler os parâmetros lembrados para a próxima solicitação

**Parâmetros lembrados**: `lastUsed` é o último pedido do personal, de qualquer modo; `students` traz os até 5 alunos usados mais recentemente, só com vínculo ainda ativo, do mais recente para o mais antigo. O valor inicial de um aluno fora desses 5 é `lastUsed`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler os parâmetros lembrados para a próxima solicitação
PersonalWorkoutAuthoringAPI.getWorkoutAuthoringRequestDefaults(acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringRequestDefaults**](WorkoutAuthoringRequestDefaults.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkoutAuthoringConnections**
```swift
    open class func listWorkoutAuthoringConnections(acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringConnectionList?, _ error: Error?) -> Void)
```

Listar as conexões de IA do personal

**\"Conexões de IA\"** (`DOC-MCP-WORKOUT-AUTHORING` §11, jornada §11): aplicativo, data da conexão, escopos concedidos (`workout:prepare`, `workout:propose`) e último uso — a tela em que o personal gerencia e revoga. Cada aplicativo autorizado é uma conexão separada; revogada não volta a aparecer como ativa e reconectar cria outra, sem herdar permissões nem solicitações. Nenhum segredo, token ou credencial aparece nesta leitura — só metadados da concessão.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Listar as conexões de IA do personal
PersonalWorkoutAuthoringAPI.listWorkoutAuthoringConnections(acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringConnectionList**](WorkoutAuthoringConnectionList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkoutAuthoringItems**
```swift
    open class func listWorkoutAuthoringItems(acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: WorkoutAuthoringItemList?, _ error: Error?) -> Void)
```

Listar \"Minha IA\" — pedidos e propostas do personal numa lista única

**Lista única \"Minha IA\"**: um item por solicitação, somente do próprio personal. `AWAITING_AI` é a solicitação sem proposta dentro do prazo; `PROPOSAL_NEW`, a proposta não assumida e não vencida; `IN_REVIEW`, a assumida; `REQUEST_EXPIRED`, a solicitação vencida sem proposta, por 24 h depois de `expiresAt`; `PROPOSAL_EXPIRED`, a proposta vencida sem revisão (24 h) ou a revisão parada por 14 dias, por 24 h depois do vencimento. Aceitas, descartadas e canceladas nunca aparecem. A ordem é por grupo (`PROPOSAL_NEW`, `IN_REVIEW`, `AWAITING_AI`, `REQUEST_EXPIRED`, `PROPOSAL_EXPIRED`) e, dentro do grupo, da mais recente para a mais antiga (envio, última alteração da revisão, criação, prazo da solicitação e vencimento, na ordem dos grupos), com desempate por `requestId`. `counts` traz os totais do personal, independentes da página.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco retornado por uma coleção paginada. (optional)
let limit = 987 // Int | Tamanho de página; o padrão e o máximo são 50. (optional) (default to 50)

// Listar \"Minha IA\" — pedidos e propostas do personal numa lista única
PersonalWorkoutAuthoringAPI.listWorkoutAuthoringItems(acceptLanguage: acceptLanguage, cursor: cursor, limit: limit) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco retornado por uma coleção paginada. | [optional]
 **limit** | **Int** | Tamanho de página; o padrão e o máximo são 50. | [optional] [default to 50]

### Return type

[**WorkoutAuthoringItemList**](WorkoutAuthoringItemList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkoutAuthoringProposals**
```swift
    open class func listWorkoutAuthoringProposals(acceptLanguage: String? = nil, cursor: String? = nil, completion: @escaping (_ data: WorkoutAuthoringProposalList?, _ error: Error?) -> Void)
```

Listar as propostas de treino recebidas das IAs (\"Propostas de treino\")

**A caixa \"Propostas de treino\"** (`DOC-MCP-WORKOUT-AUTHORING` §6, jornada §8.1): as propostas enviadas pelas conexões do próprio personal, com `origin` (o aplicativo verificado), destino (`mode` e, só em `INDIVIDUAL`, `studentLabel`), horário do envio, versão (`revision`), contagens de avisos (`warningsCount`) e de movimentos por resolver (`unresolvedCount`, os itens \"Escolher exercício\") e o vencimento (`expiresAt`, 24 h sem revisão). Nenhum conteúdo de plano aparece nesta leitura — o detalhe é `getWorkoutAuthoringProposal`. `nextCursor` só aparece quando há mais itens.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco retornado por uma coleção paginada. (optional)

// Listar as propostas de treino recebidas das IAs (\"Propostas de treino\")
PersonalWorkoutAuthoringAPI.listWorkoutAuthoringProposals(acceptLanguage: acceptLanguage, cursor: cursor) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco retornado por uma coleção paginada. | [optional]

### Return type

[**WorkoutAuthoringProposalList**](WorkoutAuthoringProposalList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkoutAuthoringRequests**
```swift
    open class func listWorkoutAuthoringRequests(acceptLanguage: String? = nil, cursor: String? = nil, completion: @escaping (_ data: WorkoutAuthoringRequestList?, _ error: Error?) -> Void)
```

Listar as solicitações abertas e pendentes do personal

**Listar solicitações** nos estados `OPEN` e `PENDING`, as que ainda pedem ação do personal (`DOC-MCP-WORKOUT-AUTHORING` §6). Só as do próprio personal, de qualquer conexão — a tela \"Criar com minha IA\" e o acompanhamento. Nenhum dado clínico ou de aluno além do `studentLabel` já visível na sessão, e nada de referências externas: o `requestRef` que a IA usa não é exposto aqui. `nextCursor` só aparece quando há mais itens.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco retornado por uma coleção paginada. (optional)

// Listar as solicitações abertas e pendentes do personal
PersonalWorkoutAuthoringAPI.listWorkoutAuthoringRequests(acceptLanguage: acceptLanguage, cursor: cursor) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco retornado por uma coleção paginada. | [optional]

### Return type

[**WorkoutAuthoringRequestList**](WorkoutAuthoringRequestList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeAllWorkoutAuthoringConnections**
```swift
    open class func revokeAllWorkoutAuthoringConnections(idempotencyKey: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringConnectionList?, _ error: Error?) -> Void)
```

Revogar todas as conexões de IA do personal de uma vez

**Revogar todas as conexões** (`DOC-MCP-WORKOUT-AUTHORING` §11, jornada §11 — \"para o caso de suspeita de invasão\"): invalida **todas** as concessões `ACTIVE` do próprio personal de uma vez, cada IA perde o acesso na próxima tentativa e as propostas **ainda não revisadas** delas são descartadas — o que já está no histórico de cada aplicativo de IA continua lá. Sem conexão ativa, devolve a lista atual — a operação é idempotente por natureza. Reconectar depois cria conexões novas, sem herdar permissões nem solicitações. **Pedido sem corpo**, com `Idempotency-Key`: a repetição da mesma chave devolve o resultado original, mesmo depois de o estado ter andado.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Revogar todas as conexões de IA do personal de uma vez
PersonalWorkoutAuthoringAPI.revokeAllWorkoutAuthoringConnections(idempotencyKey: idempotencyKey, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringConnectionList**](WorkoutAuthoringConnectionList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeWorkoutAuthoringConnection**
```swift
    open class func revokeWorkoutAuthoringConnection(connectionId: String, idempotencyKey: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringConnectionView?, _ error: Error?) -> Void)
```

Revogar uma conexão de IA

**Revogar conexão** (`DOC-MCP-WORKOUT-AUTHORING` §11, jornada §11): a concessão é invalidada, a IA perde o acesso na próxima tentativa (tokens ainda válidos são negados) e as propostas **ainda não revisadas** daquela conexão são descartadas — o que já está no histórico do aplicativo de IA continua lá. Revogar não afeta as demais conexões do personal. De já revogada é `409 WORKOUT_AUTHORING_STATE_CONFLICT`. **Pedido sem corpo**, com `Idempotency-Key`: a repetição da mesma chave devolve o resultado original, mesmo depois de o estado ter andado.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let connectionId = "connectionId_example" // String | Conexão de IA endereçada, do próprio personal. Inexistente ou de outro personal responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Revogar uma conexão de IA
PersonalWorkoutAuthoringAPI.revokeWorkoutAuthoringConnection(connectionId: connectionId, idempotencyKey: idempotencyKey, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connectionId** | **String** | Conexão de IA endereçada, do próprio personal. Inexistente ou de outro personal responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringConnectionView**](WorkoutAuthoringConnectionView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **startWorkoutAuthoringProposalReview**
```swift
    open class func startWorkoutAuthoringProposalReview(proposalId: String, idempotencyKey: String, ifMatch: String, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringProposalView?, _ error: Error?) -> Void)
```

Assumir a revisão da proposta — a IA não atualiza mais

**Iniciar a revisão** (`DOC-MCP-WORKOUT-AUTHORING` §6, jornada §8): o personal assume o controle, a proposta vai a `IN_REVIEW`, a IA **perde a escrita** naquela proposta e novos envios externos são bloqueados — a tela diz \"Você assumiu esta proposta\". Fora de `PENDING` é `409 WORKOUT_AUTHORING_STATE_CONFLICT`. **Pedido sem corpo**, com `Idempotency-Key` e `If-Match`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let proposalId = "proposalId_example" // String | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let ifMatch = "ifMatch_example" // String | O `ETag` **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga `*` não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou `*` é `428 PRECONDITION_REQUIRED`; divergente é `412 PRECONDITION_FAILED`, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Assumir a revisão da proposta — a IA não atualiza mais
PersonalWorkoutAuthoringAPI.startWorkoutAuthoringProposalReview(proposalId: proposalId, idempotencyKey: idempotencyKey, ifMatch: ifMatch, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **proposalId** | **String** | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **ifMatch** | **String** | O &#x60;ETag&#x60; **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga &#x60;*&#x60; não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou &#x60;*&#x60; é &#x60;428 PRECONDITION_REQUIRED&#x60;; divergente é &#x60;412 PRECONDITION_FAILED&#x60;, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringProposalView**](WorkoutAuthoringProposalView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateWorkoutAuthoringProposalWorkingCopy**
```swift
    open class func updateWorkoutAuthoringProposalWorkingCopy(proposalId: String, idempotencyKey: String, ifMatch: String, workoutAuthoringWorkingCopyRequest: WorkoutAuthoringWorkingCopyRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: WorkoutAuthoringProposalView?, _ error: Error?) -> Void)
```

Substituir a cópia de trabalho da proposta em revisão

**Editar a proposta assumida** (`DOC-MCP-WORKOUT-AUTHORING` §6, jornada §8.2–§8.5): só em `IN_REVIEW`, substitui a cópia de trabalho **inteira** — o personal ajusta séries, descanso e ordem, inclui ou retira exercícios e resolve cada movimento no editor (`resolution` `CONFIRMED` + `exerciseRef`, o exercício real escolhido, ou `PENDING` quando segue por resolver; `SUGGESTED` nunca é enviada — é estado só de resposta). Fora de `IN_REVIEW` é `409 WORKOUT_AUTHORING_STATE_CONFLICT`. Plano inválido é `422` — as mesmas regras do envio pela IA (uma meta por grupo, limites e expansão). `Idempotency-Key` + `If-Match` obrigatório com o `ETag` da última leitura: ausente/vazio/`*` é `428`, divergente é `412` sem gravar, e o replay conhecido é avaliado antes da versão. A resposta é a proposta com o `ETag` novo; o aceite consome exatamente esta cópia de trabalho. `name` de cada treino é opcional aqui e exigido só no aceite. **Edição livre (0.156.0).** A cópia aceita `note` (sem quebra de linha, caractere de controle ou invisível, `http`, `www.`, `://` nem `@` seguido de letra; apagar é omitir), `restRange`, `repsPerSide`, grupos, nova ordem de exercícios, exercício sem `movementCode` (sempre `CONFIRMED`) e treinos removidos (mínimo 1, máximo 7). Os campos `noteOrigin`, `suggestionSource`, `suggestedExerciseRef`, `suggestedVariantId`, `suggestedDisplayName` e `label`, quando vêm do cliente, são ignorados e recalculados pelo servidor. A validação é só de forma — 1 a 12 exercícios por treino, 1 a 10 séries por exercício, até 180 séries no plano e alvo coerente — e **não** confere o número de treinos nem os equipamentos da solicitação.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let proposalId = "proposalId_example" // String | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde `404 NOT_FOUND` uniforme, sem confirmar existência.
let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let ifMatch = "ifMatch_example" // String | O `ETag` **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga `*` não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou `*` é `428 PRECONDITION_REQUIRED`; divergente é `412 PRECONDITION_FAILED`, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho.
let workoutAuthoringWorkingCopyRequest = WorkoutAuthoringWorkingCopyRequest(plan: WorkoutAuthoringPlan(workouts: [WorkoutAuthoringPlanWorkout(name: "name_example", exercises: [WorkoutAuthoringPlanExercise(movementCode: "movementCode_example", label: "label_example", groups: [WorkoutAuthoringPlanGroup(count: 123, repsExact: 123, repsMin: 123, repsMax: 123, durationSeconds: 123)], restRange: WorkoutAuthoringRestRange(minSeconds: 123, maxSeconds: 123), repsPerSide: false, resolution: WorkoutAuthoringMovementResolution(status: WorkoutAuthoringResolutionStatus(), suggestedExerciseRef: "suggestedExerciseRef_example", exerciseRef: "exerciseRef_example", prescribedVariantId: "prescribedVariantId_example", displayName: "displayName_example", suggestionSource: WorkoutAuthoringSuggestionSource(), suggestedVariantId: "suggestedVariantId_example", suggestedDisplayName: "suggestedDisplayName_example"), note: "note_example", noteOrigin: WorkoutAuthoringNoteOrigin())])])) // WorkoutAuthoringWorkingCopyRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Substituir a cópia de trabalho da proposta em revisão
PersonalWorkoutAuthoringAPI.updateWorkoutAuthoringProposalWorkingCopy(proposalId: proposalId, idempotencyKey: idempotencyKey, ifMatch: ifMatch, workoutAuthoringWorkingCopyRequest: workoutAuthoringWorkingCopyRequest, acceptLanguage: acceptLanguage) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **proposalId** | **String** | Proposta de autoria endereçada, do próprio personal. Inexistente, de outro personal ou expirada responde &#x60;404 NOT_FOUND&#x60; uniforme, sem confirmar existência. |
 **idempotencyKey** | **String** | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação. |
 **ifMatch** | **String** | O &#x60;ETag&#x60; **exato** da última leitura do recurso endereçado (solicitação ou proposta de autoria), enviado verbatim. O **curinga &#x60;*&#x60; não é elegível**: quem nunca leu o recurso conseguiria enviá-lo. Ausente, vazio ou &#x60;*&#x60; é &#x60;428 PRECONDITION_REQUIRED&#x60;; divergente é &#x60;412 PRECONDITION_FAILED&#x60;, sem gravar — o app relê e a pessoa decide de novo, nunca repete sozinho. |
 **workoutAuthoringWorkingCopyRequest** | [**WorkoutAuthoringWorkingCopyRequest**](WorkoutAuthoringWorkingCopyRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**WorkoutAuthoringProposalView**](WorkoutAuthoringProposalView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
