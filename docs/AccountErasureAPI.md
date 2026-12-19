# AccountErasureAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAccountErasureRequest**](AccountErasureAPI.md#createaccounterasurerequest) | **POST** /identity/account/erasure | Pedir a exclusão da própria conta
[**getAccountErasureRequest**](AccountErasureAPI.md#getaccounterasurerequest) | **GET** /identity/account/erasure | Ler a política vigente e o pedido de exclusão da própria conta
[**reverseAccountErasureRequest**](AccountErasureAPI.md#reverseaccounterasurerequest) | **POST** /identity/account/erasure/reversal | Reverter o pedido dentro da janela de arrependimento


# **createAccountErasureRequest**
```swift
    open class func createAccountErasureRequest(idempotencyKey: String, acceptLanguage: String? = nil, completion: @escaping (_ data: AccountErasureRequestView?, _ error: Error?) -> Void)
```

Pedir a exclusão da própria conta

Admite o pedido de exclusão da conta autenticada como `SubjectRequest` do tipo `ERASURE`, na máquina única de privacidade. O comando **não tem corpo**: a sessão é a identidade do titular, e a confirmação explícita pertence à jornada do app antes desta chamada. Nenhum identificador de conta, titular, e-mail, provider ou vínculo é aceito. Na admissão o servidor lê a política vigente, congela `policy`, calcula `dueAt = receivedAt + executionDeadlineSeconds` e torna a conta imediatamente indisponível para produto. **Idempotência.** `Idempotency-Key` é obrigatória e pertence a uma tentativa lógica. A primeira admissão responde `201`. Repetir a mesma chave na mesma rota e conta devolve o resultado original gravado — o mesmo status e o mesmo corpo — sem criar segundo pedido, mesmo depois de o estado ter andado. Uma chave nova enquanto já existe pedido não terminal da mesma conta responde `200` com esse pedido, também sem criar segundo pedido. Reusar a chave para outra conta, rota ou finalidade é `409 IDEMPOTENCY_CONFLICT`; corpo presente, chave ausente ou malformada é `422`. Falha indeterminada nunca é confirmação: o app relê com `getAccountErasureRequest`. **Janela.** Com `regretWindowSeconds = 0`, `reversal` já nasce indisponível e a execução destrutiva pode começar na admissão. Com valor positivo, nenhum alvo é apagado antes de `reversal.windowEndsAt` e a reversão fica disponível até esse instante ou até a purga começar. O contrato não escolhe `D-DEL-2`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Pedir a exclusão da própria conta
AccountErasureAPI.createAccountErasureRequest(idempotencyKey: idempotencyKey, acceptLanguage: acceptLanguage) { (response, error) in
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

[**AccountErasureRequestView**](AccountErasureRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAccountErasureRequest**
```swift
    open class func getAccountErasureRequest(acceptLanguage: String? = nil, completion: @escaping (_ data: AccountErasureSurfaceView?, _ error: Error?) -> Void)
```

Ler a política vigente e o pedido de exclusão da própria conta

Lê, na mesma resposta, a política de exclusão vigente e o pedido de exclusão da conta autenticada quando já existe um. Antes da confirmação, o app usa `currentPolicy` para explicar prazo, janela de arrependimento e tratamento da cópia profissional sem embutir número nem regra. Depois da admissão, relê o próprio pedido para resolver timeout, resposta ambígua ou duplo toque; a leitura não cria, confirma, reverte nem avança pedido. `request.policy` é a revisão congelada na admissão e pode diferir de `currentPolicy` quando a política mudar depois. `presentation` traz os textos legais do fluxo já localizados, versionados e com os parâmetros da política resolvidos pelo servidor; quando ela está ausente porque não há documento configurado ou porque algum parâmetro não pôde ser resolvido, o app não apresenta a confirmação. A identidade vem exclusivamente da sessão: não há parâmetro de titular em path, query ou corpo. Quando a conta está indisponível por um pedido em curso, a prova restrita da sessão de origem só autoriza esta superfície de exclusão, nunca as leituras de produto.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler a política vigente e o pedido de exclusão da própria conta
AccountErasureAPI.getAccountErasureRequest(acceptLanguage: acceptLanguage) { (response, error) in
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

[**AccountErasureSurfaceView**](AccountErasureSurfaceView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reverseAccountErasureRequest**
```swift
    open class func reverseAccountErasureRequest(idempotencyKey: String, acceptLanguage: String? = nil, completion: @escaping (_ data: AccountErasureRequestView?, _ error: Error?) -> Void)
```

Reverter o pedido dentro da janela de arrependimento

Reverte o pedido de exclusão da conta autenticada quando a política congelada no pedido tem `regretWindowSeconds` positivo, o instante atual ainda está antes de `reversal.windowEndsAt` e nenhum alvo começou purga destrutiva. O comando **não tem corpo** e não recebe identificador: o alvo é o pedido da conta da sessão. A reversão restaura o acesso e os vínculos ao estado imediatamente anterior à admissão, mas nunca restaura sessões; o titular entra de novo. Depois que qualquer alvo começa a purga, não existe reversão. A mesma superfície serve às duas políticas sem mudar de forma: com janela zero a recusa é `409 ACCOUNT_ERASURE_NO_REGRET_WINDOW`; com janela positiva expirada é `409 ACCOUNT_ERASURE_REGRET_WINDOW_CLOSED`; com purga começada é `409 ACCOUNT_ERASURE_ERASURE_STARTED`; pedido já concluído é `409 ACCOUNT_ERASURE_ALREADY_COMPLETED`; sem pedido é `404 ACCOUNT_ERASURE_REQUEST_NOT_FOUND`. `Idempotency-Key` é obrigatória. A mesma chave repete o resultado gravado — o mesmo status e o mesmo corpo — sem nova transição, mesmo depois de o estado ter andado; uma nova chave sobre pedido já `REVERSED` devolve o estado revertido sem segundo efeito, porque a intenção já está satisfeita. Reusar a chave para outra conta, rota ou finalidade é `409 IDEMPOTENCY_CONFLICT`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Reverter o pedido dentro da janela de arrependimento
AccountErasureAPI.reverseAccountErasureRequest(idempotencyKey: idempotencyKey, acceptLanguage: acceptLanguage) { (response, error) in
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

[**AccountErasureRequestView**](AccountErasureRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
