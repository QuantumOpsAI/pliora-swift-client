# PersonalSubscriptionAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**acceptPersonalSubscriptionContract**](PersonalSubscriptionAPI.md#acceptpersonalsubscriptioncontract) | **POST** /personal/subscription/contracts | Aceitar a cotação de adesão e criar o contrato
[**addPersonalSubscriptionPaymentMethod**](PersonalSubscriptionAPI.md#addpersonalsubscriptionpaymentmethod) | **POST** /personal/subscription/payment-methods | Cadastrar ou trocar o meio de pagamento da assinatura
[**applyPersonalSubscriptionChange**](PersonalSubscriptionAPI.md#applypersonalsubscriptionchange) | **POST** /personal/subscription/changes | Acrescentar vagas ou trocar para plano mais caro agora
[**createPersonalSubscriptionCardCaptureSession**](PersonalSubscriptionAPI.md#createpersonalsubscriptioncardcapturesession) | **POST** /personal/subscription/card-capture-sessions | Abrir uma sessão do componente de cartão do provedor
[**createPersonalSubscriptionQuote**](PersonalSubscriptionAPI.md#createpersonalsubscriptionquote) | **POST** /personal/subscription/quotes | Cotar uma adesão, um acréscimo de vagas, uma troca de plano ou uma regularização
[**getPersonalSubscription**](PersonalSubscriptionAPI.md#getpersonalsubscription) | **GET** /personal/subscription | Ler a assinatura do Pliora do próprio personal, com valores, para a área web
[**getPersonalSubscriptionInvoice**](PersonalSubscriptionAPI.md#getpersonalsubscriptioninvoice) | **GET** /personal/subscription/invoices/{invoiceId} | Ler uma fatura, com as linhas e o QR do Pix quando em aberto
[**getPersonalSubscriptionPaymentAttempt**](PersonalSubscriptionAPI.md#getpersonalsubscriptionpaymentattempt) | **GET** /personal/subscription/payment-attempts/{paymentAttemptId} | Ler o estado de uma tentativa de pagamento
[**getPersonalSubscriptionStatus**](PersonalSubscriptionAPI.md#getpersonalsubscriptionstatus) | **GET** /personal/subscription/status | Ler só o estado da assinatura, para os apps
[**listPersonalSubscriptionInvoices**](PersonalSubscriptionAPI.md#listpersonalsubscriptioninvoices) | **GET** /personal/subscription/invoices | Listar as faturas da assinatura
[**listPersonalSubscriptionOffers**](PersonalSubscriptionAPI.md#listpersonalsubscriptionoffers) | **GET** /personal/subscription/offers | Listar as ofertas que o personal pode contratar agora
[**listPersonalSubscriptionRefundRequests**](PersonalSubscriptionAPI.md#listpersonalsubscriptionrefundrequests) | **GET** /personal/subscription/refund-requests | Listar os pedidos de reembolso e o andamento de cada um
[**payPersonalSubscriptionInvoice**](PersonalSubscriptionAPI.md#paypersonalsubscriptioninvoice) | **POST** /personal/subscription/invoices/{invoiceId}/payment-attempts | Pagar agora uma fatura em aberto
[**requestPersonalSubscriptionRefund**](PersonalSubscriptionAPI.md#requestpersonalsubscriptionrefund) | **POST** /personal/subscription/refund-requests | Pedir reembolso de uma cobrança
[**resolvePersonalSubscriptionProposal**](PersonalSubscriptionAPI.md#resolvepersonalsubscriptionproposal) | **POST** /personal/subscription/proposal-resolutions | Abrir uma proposta individual recebida por link privado
[**revokePersonalSubscriptionScheduledChange**](PersonalSubscriptionAPI.md#revokepersonalsubscriptionscheduledchange) | **POST** /personal/subscription/scheduled-changes/{scheduledChangeId}/revocation | Desfazer uma mudança agendada antes da virada
[**schedulePersonalSubscriptionChange**](PersonalSubscriptionAPI.md#schedulepersonalsubscriptionchange) | **POST** /personal/subscription/scheduled-changes | Agendar redução de vagas, troca para plano mais barato ou cancelamento
[**withdrawPersonalSubscription**](PersonalSubscriptionAPI.md#withdrawpersonalsubscription) | **POST** /personal/subscription/withdrawals | Desistir da contratação dentro do prazo de arrependimento


# **acceptPersonalSubscriptionContract**
```swift
    open class func acceptPersonalSubscriptionContract(idempotencyKey: String, acceptPersonalSubscriptionContractRequest: AcceptPersonalSubscriptionContractRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionContractAcceptanceView?, _ error: Error?) -> Void)
```

Aceitar a cotação de adesão e criar o contrato

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.1, §12.1 e §16 (ADE-36). O aceite cria o contrato com a cópia imutável das condições cotadas e a fatura da adesão. O perfil de cobrança (nome, CPF, CEP, endereço e e-mail) viaja só no corpo, é cifrado em repouso e nunca volta inteiro em leitura. O pagamento nunca é confirmado por esta resposta nem pelo retorno do checkout: o estado vem do backend e `nextAction` diz o que o personal precisa fazer (pagar o Pix, concluir o desafio do cartão, autorizar o Pix Automático no banco ou aguardar). Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let acceptPersonalSubscriptionContractRequest = AcceptPersonalSubscriptionContractRequest(quoteId: "quoteId_example", termsVersion: "termsVersion_example", termsAccepted: false, recurringChargeAuthorized: false, billingProfile: PersonalSubscriptionBillingProfileInput(fullName: "fullName_example", taxId: "taxId_example", address: PersonalSubscriptionAddressInput(postalCode: "postalCode_example", street: "street_example", number: "number_example", complement: "complement_example", district: "district_example", city: "city_example", state: "state_example")), payment: PersonalSubscriptionPaymentChoice(type: PersonalSubscriptionPaymentMethodType(), paymentMethodId: "paymentMethodId_example")) // AcceptPersonalSubscriptionContractRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Aceitar a cotação de adesão e criar o contrato
PersonalSubscriptionAPI.acceptPersonalSubscriptionContract(idempotencyKey: idempotencyKey, acceptPersonalSubscriptionContractRequest: acceptPersonalSubscriptionContractRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **acceptPersonalSubscriptionContractRequest** | [**AcceptPersonalSubscriptionContractRequest**](AcceptPersonalSubscriptionContractRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionContractAcceptanceView**](PersonalSubscriptionContractAcceptanceView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **addPersonalSubscriptionPaymentMethod**
```swift
    open class func addPersonalSubscriptionPaymentMethod(idempotencyKey: String, addPersonalSubscriptionPaymentMethodRequest: AddPersonalSubscriptionPaymentMethodRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionPaymentMethodView?, _ error: Error?) -> Void)
```

Cadastrar ou trocar o meio de pagamento da assinatura

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §6.2, §10.1–§10.3. Cartão: recebe a sessão de captura e o token de uso único do provedor, nunca número ou CVV. Pix Automático: inicia a autorização de valor variável com piso e política de três retentativas (ADE-29, ADE-30), devolvendo em `nextAction` o que o personal autoriza no banco. Pix por fatura: só registra a preferência. Trocar o meio gera nova tentativa imediata da fatura em aberto pelo mesmo executor; no Pix Automático com retentativa agendada, outro meio só é aceito nos dias finais da tolerância (409 `RETRY_SCHEDULED`). O meio fica preso ao provedor em que nasceu. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let addPersonalSubscriptionPaymentMethodRequest = AddPersonalSubscriptionPaymentMethodRequest(type: PersonalSubscriptionPaymentMethodType(), captureSessionId: "captureSessionId_example", cardToken: "cardToken_example") // AddPersonalSubscriptionPaymentMethodRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Cadastrar ou trocar o meio de pagamento da assinatura
PersonalSubscriptionAPI.addPersonalSubscriptionPaymentMethod(idempotencyKey: idempotencyKey, addPersonalSubscriptionPaymentMethodRequest: addPersonalSubscriptionPaymentMethodRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **addPersonalSubscriptionPaymentMethodRequest** | [**AddPersonalSubscriptionPaymentMethodRequest**](AddPersonalSubscriptionPaymentMethodRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionPaymentMethodView**](PersonalSubscriptionPaymentMethodView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **applyPersonalSubscriptionChange**
```swift
    open class func applyPersonalSubscriptionChange(idempotencyKey: String, applyPersonalSubscriptionChangeRequest: ApplyPersonalSubscriptionChangeRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionChangeView?, _ error: Error?) -> Void)
```

Acrescentar vagas ou trocar para plano mais caro agora

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.2 e §12.1 (D08, D09). Aplica uma cotação `SEAT_INCREASE` ou `PLAN_CHANGE` de diferença positiva: cria a fatura da diferença proporcional e só libera a nova capacidade com o pagamento confirmado; alunos existentes não são afetados por falha desse pagamento. Cotação vencida, de revisão antiga ou de outro propósito responde 409. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let applyPersonalSubscriptionChangeRequest = ApplyPersonalSubscriptionChangeRequest(quoteId: "quoteId_example") // ApplyPersonalSubscriptionChangeRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Acrescentar vagas ou trocar para plano mais caro agora
PersonalSubscriptionAPI.applyPersonalSubscriptionChange(idempotencyKey: idempotencyKey, applyPersonalSubscriptionChangeRequest: applyPersonalSubscriptionChangeRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **applyPersonalSubscriptionChangeRequest** | [**ApplyPersonalSubscriptionChangeRequest**](ApplyPersonalSubscriptionChangeRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionChangeView**](PersonalSubscriptionChangeView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createPersonalSubscriptionCardCaptureSession**
```swift
    open class func createPersonalSubscriptionCardCaptureSession(idempotencyKey: String, body: AnyCodable, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionCardCaptureSessionView?, _ error: Error?) -> Void)
```

Abrir uma sessão do componente de cartão do provedor

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §6.4 (ADE-23). Devolve a configuração do componente de cartão em iframe hospedado pelo provedor roteado para o cartão: a chave do provedor, a origem do iframe e um token de sessão de curta duração. O número do cartão e o CVV são digitados dentro do iframe e nunca passam pelo Pliora; o portal recebe do provedor um token de uso único e o envia a `addPersonalSubscriptionPaymentMethod`. Sem provedor habilitado com iframe hospedado para o cartão, a resposta é 503 `PAYMENT_METHOD_UNAVAILABLE`. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let body = "TODO" // AnyCodable |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Abrir uma sessão do componente de cartão do provedor
PersonalSubscriptionAPI.createPersonalSubscriptionCardCaptureSession(idempotencyKey: idempotencyKey, body: body, acceptLanguage: acceptLanguage) { (response, error) in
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
 **body** | **AnyCodable** |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionCardCaptureSessionView**](PersonalSubscriptionCardCaptureSessionView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createPersonalSubscriptionQuote**
```swift
    open class func createPersonalSubscriptionQuote(idempotencyKey: String, createPersonalSubscriptionQuoteRequest: CreatePersonalSubscriptionQuoteRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionQuoteView?, _ error: Error?) -> Void)
```

Cotar uma adesão, um acréscimo de vagas, uma troca de plano ou uma regularização

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §5.3–§5.5 e §12. O servidor calcula as linhas por dias civis no fuso America/Sao_Paulo, com o dia corrente incluído, e arredonda uma única vez o total, meio para cima (ADE-24 a ADE-26). Abaixo da cobrança mínima da oferta o total é zero e `waivedBelowMinimum` é verdadeiro (ADE-27). No Pix Automático, quando a cobrança do próximo dia 1 já não pode ser instruída, a cotação traz também a linha `NEXT_MONTH` (ADE-31). A cotação expira às 23:59:59 locais do dia e carrega a revisão da assinatura: mudou a revisão, o preço ou a capacidade, o aceite responde 409. Troca para plano mais barato ou redução de vagas não é cotada aqui: é `schedulePersonalSubscriptionChange`. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let createPersonalSubscriptionQuoteRequest = CreatePersonalSubscriptionQuoteRequest(purpose: PersonalSubscriptionQuotePurpose(), offerId: "offerId_example", offerVersion: 123, proposalId: "proposalId_example", seats: 123, paymentMethodType: PersonalSubscriptionPaymentMethodType()) // CreatePersonalSubscriptionQuoteRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Cotar uma adesão, um acréscimo de vagas, uma troca de plano ou uma regularização
PersonalSubscriptionAPI.createPersonalSubscriptionQuote(idempotencyKey: idempotencyKey, createPersonalSubscriptionQuoteRequest: createPersonalSubscriptionQuoteRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **createPersonalSubscriptionQuoteRequest** | [**CreatePersonalSubscriptionQuoteRequest**](CreatePersonalSubscriptionQuoteRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionQuoteView**](PersonalSubscriptionQuoteView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalSubscription**
```swift
    open class func getPersonalSubscription(acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionView?, _ error: Error?) -> Void)
```

Ler a assinatura do Pliora do próprio personal, com valores, para a área web

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.3, §12 e §17.1. Consumida só pela área de assinatura do portal web do personal (via BFF); os apps usam `getPersonalSubscriptionStatus`, que não carrega valor nem link. A identidade vem só da sessão. Personal sem contrato recebe o estado `PREPARATION` ou `TRIAL`, nunca 404. `planChangeSuggestion` aparece quando outra oferta que o personal pode contratar custa menos para o mesmo uso; é só informativa e nunca troca o plano (ADE-32). Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler a assinatura do Pliora do próprio personal, com valores, para a área web
PersonalSubscriptionAPI.getPersonalSubscription(acceptLanguage: acceptLanguage) { (response, error) in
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

[**PersonalSubscriptionView**](PersonalSubscriptionView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalSubscriptionInvoice**
```swift
    open class func getPersonalSubscriptionInvoice(invoiceId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionInvoiceView?, _ error: Error?) -> Void)
```

Ler uma fatura, com as linhas e o QR do Pix quando em aberto

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.3 e §10.2. Fatura de outro personal ou inexistente recebe o mesmo 404. O QR do Pix só aparece com a fatura em aberto e dentro da validade. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let invoiceId = "invoiceId_example" // String | Identificador opaco da fatura.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler uma fatura, com as linhas e o QR do Pix quando em aberto
PersonalSubscriptionAPI.getPersonalSubscriptionInvoice(invoiceId: invoiceId, acceptLanguage: acceptLanguage) { (response, error) in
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
 **invoiceId** | **String** | Identificador opaco da fatura. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionInvoiceView**](PersonalSubscriptionInvoiceView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalSubscriptionPaymentAttempt**
```swift
    open class func getPersonalSubscriptionPaymentAttempt(paymentAttemptId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionPaymentAttemptView?, _ error: Error?) -> Void)
```

Ler o estado de uma tentativa de pagamento

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.4 e §8. Leitura que a web usa depois do checkout, do Pix ou do desafio do cartão; é a única fonte do resultado. `UNKNOWN` significa que o servidor está conciliando com o provedor e ainda não sabe o resultado. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let paymentAttemptId = "paymentAttemptId_example" // String | Identificador opaco da tentativa.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler o estado de uma tentativa de pagamento
PersonalSubscriptionAPI.getPersonalSubscriptionPaymentAttempt(paymentAttemptId: paymentAttemptId, acceptLanguage: acceptLanguage) { (response, error) in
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
 **paymentAttemptId** | **String** | Identificador opaco da tentativa. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionPaymentAttemptView**](PersonalSubscriptionPaymentAttemptView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalSubscriptionStatus**
```swift
    open class func getPersonalSubscriptionStatus(acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionStatusView?, _ error: Error?) -> Void)
```

Ler só o estado da assinatura, para os apps

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §17.2 (ADE-03 = WEB_SEM_CTA, ADE-12 = MANTER_SEM_LINK). É a única operação desta tag que os apps iOS e Android consomem. O schema é fechado e não carrega valor, preço, moeda, link, URL, endereço web nem instrução para contratar fora: estado, plano, vagas, fim do teste, instante limite da tolerância, mudanças agendadas, modo somente leitura e se há sugestão de troca de plano, sem valores. A ação comercial acontece só na web. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler só o estado da assinatura, para os apps
PersonalSubscriptionAPI.getPersonalSubscriptionStatus(acceptLanguage: acceptLanguage) { (response, error) in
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

[**PersonalSubscriptionStatusView**](PersonalSubscriptionStatusView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalSubscriptionInvoices**
```swift
    open class func listPersonalSubscriptionInvoices(acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: PersonalSubscriptionInvoicePage?, _ error: Error?) -> Void)
```

Listar as faturas da assinatura

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.3 e §12. Faturas do próprio personal, da mais recente para a mais antiga, paginadas por cursor opaco. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco retornado por uma coleção paginada. (optional)
let limit = 987 // Int | Quantidade máxima de faturas na página. (optional) (default to 20)

// Listar as faturas da assinatura
PersonalSubscriptionAPI.listPersonalSubscriptionInvoices(acceptLanguage: acceptLanguage, cursor: cursor, limit: limit) { (response, error) in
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
 **limit** | **Int** | Quantidade máxima de faturas na página. | [optional] [default to 20]

### Return type

[**PersonalSubscriptionInvoicePage**](PersonalSubscriptionInvoicePage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalSubscriptionOffers**
```swift
    open class func listPersonalSubscriptionOffers(acceptLanguage: String? = nil, campaignCode: String? = nil, completion: @escaping (_ data: PersonalSubscriptionOfferList?, _ error: Error?) -> Void)
```

Listar as ofertas que o personal pode contratar agora

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.1 e §12.1. A elegibilidade é calculada no servidor (campanhas por lista nomeada ou código, ofertas abertas); a lista vem ordenada pela prioridade das campanhas e nenhuma regra escolhe a oferta mais cara pelo personal. Proposta individual não aparece aqui: ela é resolvida por `resolvePersonalSubscriptionProposal`. Preço, plano, teste, tolerância e meios são dados de oferta cadastrados no Admin (ADE-02/06, ADE-32). Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let campaignCode = "campaignCode_example" // String | Código de campanha digitado pelo personal; código inválido não é erro, só não amplia a lista. (optional)

// Listar as ofertas que o personal pode contratar agora
PersonalSubscriptionAPI.listPersonalSubscriptionOffers(acceptLanguage: acceptLanguage, campaignCode: campaignCode) { (response, error) in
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
 **campaignCode** | **String** | Código de campanha digitado pelo personal; código inválido não é erro, só não amplia a lista. | [optional]

### Return type

[**PersonalSubscriptionOfferList**](PersonalSubscriptionOfferList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalSubscriptionRefundRequests**
```swift
    open class func listPersonalSubscriptionRefundRequests(acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: PersonalSubscriptionRefundRequestPage?, _ error: Error?) -> Void)
```

Listar os pedidos de reembolso e o andamento de cada um

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §12.2. Pedidos do próprio personal, inclusive o reembolso da desistência, do mais recente para o mais antigo, paginados por cursor opaco. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco retornado por uma coleção paginada. (optional)
let limit = 987 // Int | Quantidade máxima de pedidos na página. (optional) (default to 20)

// Listar os pedidos de reembolso e o andamento de cada um
PersonalSubscriptionAPI.listPersonalSubscriptionRefundRequests(acceptLanguage: acceptLanguage, cursor: cursor, limit: limit) { (response, error) in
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
 **limit** | **Int** | Quantidade máxima de pedidos na página. | [optional] [default to 20]

### Return type

[**PersonalSubscriptionRefundRequestPage**](PersonalSubscriptionRefundRequestPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **payPersonalSubscriptionInvoice**
```swift
    open class func payPersonalSubscriptionInvoice(idempotencyKey: String, invoiceId: String, payPersonalSubscriptionInvoiceRequest: PayPersonalSubscriptionInvoiceRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionPaymentAttemptView?, _ error: Error?) -> Void)
```

Pagar agora uma fatura em aberto

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §8, §10 e §12.3. Cria uma tentativa de pagamento da fatura com o meio indicado. Com tentativa em `UNKNOWN` ou em andamento, a resposta é 409 `PAYMENT_IN_PROGRESS`: o servidor concilia antes de cobrar de novo. No Pix Automático com retentativa agendada, outro meio só é aceito nos dias finais da tolerância (409 `RETRY_SCHEDULED`). Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let invoiceId = "invoiceId_example" // String | Identificador opaco da fatura.
let payPersonalSubscriptionInvoiceRequest = PayPersonalSubscriptionInvoiceRequest(paymentMethodType: PersonalSubscriptionPaymentMethodType(), paymentMethodId: "paymentMethodId_example") // PayPersonalSubscriptionInvoiceRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Pagar agora uma fatura em aberto
PersonalSubscriptionAPI.payPersonalSubscriptionInvoice(idempotencyKey: idempotencyKey, invoiceId: invoiceId, payPersonalSubscriptionInvoiceRequest: payPersonalSubscriptionInvoiceRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **invoiceId** | **String** | Identificador opaco da fatura. |
 **payPersonalSubscriptionInvoiceRequest** | [**PayPersonalSubscriptionInvoiceRequest**](PayPersonalSubscriptionInvoiceRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionPaymentAttemptView**](PersonalSubscriptionPaymentAttemptView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **requestPersonalSubscriptionRefund**
```swift
    open class func requestPersonalSubscriptionRefund(idempotencyKey: String, requestPersonalSubscriptionRefundRequest: RequestPersonalSubscriptionRefundRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionRefundRequestView?, _ error: Error?) -> Void)
```

Pedir reembolso de uma cobrança

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §12.2 e §14.2 (D28). Fora da desistência, o personal escolhe a fatura e o motivo; a análise e a execução são do Admin. O pedido não promete devolução nem prazo. Fatura de outro personal recebe 404. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let requestPersonalSubscriptionRefundRequest = RequestPersonalSubscriptionRefundRequest(invoiceId: "invoiceId_example", reasonCode: PersonalSubscriptionRefundReasonCode(), note: "note_example") // RequestPersonalSubscriptionRefundRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Pedir reembolso de uma cobrança
PersonalSubscriptionAPI.requestPersonalSubscriptionRefund(idempotencyKey: idempotencyKey, requestPersonalSubscriptionRefundRequest: requestPersonalSubscriptionRefundRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **requestPersonalSubscriptionRefundRequest** | [**RequestPersonalSubscriptionRefundRequest**](RequestPersonalSubscriptionRefundRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionRefundRequestView**](PersonalSubscriptionRefundRequestView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolvePersonalSubscriptionProposal**
```swift
    open class func resolvePersonalSubscriptionProposal(resolvePersonalSubscriptionProposalRequest: ResolvePersonalSubscriptionProposalRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionOfferView?, _ error: Error?) -> Void)
```

Abrir uma proposta individual recebida por link privado

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.1 (fatia N0). O token da proposta viaja só no corpo, nunca em path ou query, para não parar em log de acesso. A proposta só abre para o personal destinatário; token de outro personal, expirado, retirado ou desconhecido recebe o mesmo 404, sem revelar qual caso. Abrir não aceita nada: o aceite é `acceptPersonalSubscriptionContract` com uma cotação. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let resolvePersonalSubscriptionProposalRequest = ResolvePersonalSubscriptionProposalRequest(proposalToken: "proposalToken_example") // ResolvePersonalSubscriptionProposalRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Abrir uma proposta individual recebida por link privado
PersonalSubscriptionAPI.resolvePersonalSubscriptionProposal(resolvePersonalSubscriptionProposalRequest: resolvePersonalSubscriptionProposalRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **resolvePersonalSubscriptionProposalRequest** | [**ResolvePersonalSubscriptionProposalRequest**](ResolvePersonalSubscriptionProposalRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionOfferView**](PersonalSubscriptionOfferView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokePersonalSubscriptionScheduledChange**
```swift
    open class func revokePersonalSubscriptionScheduledChange(idempotencyKey: String, scheduledChangeId: String, body: AnyCodable, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionScheduledChangeView?, _ error: Error?) -> Void)
```

Desfazer uma mudança agendada antes da virada

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.3 (ADE-10). Desfaz redução, troca ou cancelamento agendado até o instante da virada, sem custo, e restaura o estado anterior. Depois da virada, 409 `CHANGE_ALREADY_APPLIED`. No Pix Automático com instrução já enviada, a diferença vira fatura de ajuste (ADE-29). Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let scheduledChangeId = "scheduledChangeId_example" // String | Identificador opaco da mudança agendada.
let body = "TODO" // AnyCodable |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Desfazer uma mudança agendada antes da virada
PersonalSubscriptionAPI.revokePersonalSubscriptionScheduledChange(idempotencyKey: idempotencyKey, scheduledChangeId: scheduledChangeId, body: body, acceptLanguage: acceptLanguage) { (response, error) in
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
 **scheduledChangeId** | **String** | Identificador opaco da mudança agendada. |
 **body** | **AnyCodable** |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionScheduledChangeView**](PersonalSubscriptionScheduledChangeView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **schedulePersonalSubscriptionChange**
```swift
    open class func schedulePersonalSubscriptionChange(idempotencyKey: String, schedulePersonalSubscriptionChangeRequest: SchedulePersonalSubscriptionChangeRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionScheduledChangeView?, _ error: Error?) -> Void)
```

Agendar redução de vagas, troca para plano mais barato ou cancelamento

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §4.3 e §12 (D11, D12, D18). A mudança vale na próxima virada, às 00:00 locais do dia 1, sem crédito proporcional. Quando a carteira exceder o destino, `keptRelationshipIds` lista os vínculos que mantêm acesso; os demais ficam comercialmente restritos sem perder vínculo nem histórico, e nenhum aluno é escolhido em silêncio (422 se faltar a seleção). Cancelar não exige quitar. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let schedulePersonalSubscriptionChangeRequest = SchedulePersonalSubscriptionChangeRequest(kind: PersonalSubscriptionScheduledChangeKind(), targetSeats: 123, targetOfferId: "targetOfferId_example", targetOfferVersion: 123, keptRelationshipIds: ["keptRelationshipIds_example"]) // SchedulePersonalSubscriptionChangeRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Agendar redução de vagas, troca para plano mais barato ou cancelamento
PersonalSubscriptionAPI.schedulePersonalSubscriptionChange(idempotencyKey: idempotencyKey, schedulePersonalSubscriptionChangeRequest: schedulePersonalSubscriptionChangeRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **schedulePersonalSubscriptionChangeRequest** | [**SchedulePersonalSubscriptionChangeRequest**](SchedulePersonalSubscriptionChangeRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionScheduledChangeView**](PersonalSubscriptionScheduledChangeView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **withdrawPersonalSubscription**
```swift
    open class func withdrawPersonalSubscription(idempotencyKey: String, withdrawPersonalSubscriptionRequest: WithdrawPersonalSubscriptionRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalSubscriptionWithdrawalView?, _ error: Error?) -> Void)
```

Desistir da contratação dentro do prazo de arrependimento

pliora-docs DOC-SUBSCRIPTION-BILLING-TECH §12.2 (ADE-07, SUB-DEC-03). Autoatendida e sem aprovação humana: encerra o contrato e devolve integralmente o que foi pago, pelo mesmo meio. O prazo e o marco de contagem são parâmetros do servidor sujeitos ao advogado; fora do prazo, 409 `WITHDRAWAL_WINDOW_CLOSED`. O reembolso só conclui com a confirmação do provedor. Esta publicação não ativa rota no runtime.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | Chave opaca gerada pelo cliente para uma tentativa lógica de mutação.
let withdrawPersonalSubscriptionRequest = WithdrawPersonalSubscriptionRequest(confirmed: false) // WithdrawPersonalSubscriptionRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Desistir da contratação dentro do prazo de arrependimento
PersonalSubscriptionAPI.withdrawPersonalSubscription(idempotencyKey: idempotencyKey, withdrawPersonalSubscriptionRequest: withdrawPersonalSubscriptionRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **withdrawPersonalSubscriptionRequest** | [**WithdrawPersonalSubscriptionRequest**](WithdrawPersonalSubscriptionRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalSubscriptionWithdrawalView**](PersonalSubscriptionWithdrawalView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
