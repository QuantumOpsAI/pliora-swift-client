# PlatformLeadsAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getPlatformContactChannelText**](PlatformLeadsAPI.md#getplatformcontactchanneltext) | **GET** /platform-leads/contact-channel-texts | Ler o texto vigente de permissão de um canal de contato
[**submitPlatformContactRequest**](PlatformLeadsAPI.md#submitplatformcontactrequest) | **POST** /platform-leads/contact-requests | Receber pedido de contato de interessado na plataforma


# **getPlatformContactChannelText**
```swift
    open class func getPlatformContactChannelText(channel: PlatformContactChannel, acceptLanguage: String? = nil, completion: @escaping (_ data: PlatformContactChannelTextView?, _ error: Error?) -> Void)
```

Ler o texto vigente de permissão de um canal de contato

Leitura pública do texto aprovado e vigente da permissão de um canal de contato, exatamente como o backend já serve. Nenhum canal vem pré-marcado e nenhum texto padrão existe: o site só pode oferecer a seleção explícita com o texto e a versão lidos aqui. `channel` é o único parâmetro de consulta aceito, uma única vez; corpo, `Idempotency-Key`, consulta duplicada, canal desconhecido ou origem fora das origens institucionais configuradas são `400 INVALID_REQUEST`. O texto lido não prova posse, não consente por si e não vincula conta; a decisão explícita é enviada depois em `submitPlatformContactRequest` com o mesmo `textVersion`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let channel = PlatformContactChannel() // PlatformContactChannel | Canal cuja permissão vigente será lida.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler o texto vigente de permissão de um canal de contato
PlatformLeadsAPI.getPlatformContactChannelText(channel: channel, acceptLanguage: acceptLanguage) { (response, error) in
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
 **channel** | [**PlatformContactChannel**](.md) | Canal cuja permissão vigente será lida. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PlatformContactChannelTextView**](PlatformContactChannelTextView.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submitPlatformContactRequest**
```swift
    open class func submitPlatformContactRequest(idempotencyKey: String, platformContactRequest: PlatformContactRequest, acceptLanguage: String? = nil, completion: @escaping (_ data: PlatformContactReceipt?, _ error: Error?) -> Void)
```

Receber pedido de contato de interessado na plataforma

Recepção pública sem autenticação e sem enumeração de cadastro. A resposta 202 só ocorre após commit durável e é idêntica para pedido novo, duplicado, fechado, suprimido ou conta já existente. A mesma Idempotency-Key com o mesmo pedido recupera o recibo; pedido divergente com a chave responde 409. O corpo tem teto de 16 KiB antes do parse. UTF-8 válido, chaves JSON duplicadas, conteúdo após o objeto, controles em name, timezone IANA, unicidade de channelGrants por channel e catálogos publicados de originCode/textVersion exigem validação no runtime: o schema não a prova. A seleção de canais é explícita; este pedido não consente newsletter, não prova posse do e-mail e não vincula conta. CORS admite só origens institucionais configuradas e sem credenciais/cookies do Admin. Nenhum endereço, corpo ou hash de PII é refletido em resposta ou log.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let idempotencyKey = "idempotencyKey_example" // String | UUID canônico minúsculo não nil, gerado por tentativa lógica.
let platformContactRequest = PlatformContactRequest(name: "name_example", email: "email_example", phone: "phone_example", interest: "interest_example", originCode: "originCode_example", timezone: "timezone_example", channelGrants: [PlatformContactChannelGrant(channel: PlatformContactChannel(), textVersion: "textVersion_example")]) // PlatformContactRequest |
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Receber pedido de contato de interessado na plataforma
PlatformLeadsAPI.submitPlatformContactRequest(idempotencyKey: idempotencyKey, platformContactRequest: platformContactRequest, acceptLanguage: acceptLanguage) { (response, error) in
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
 **idempotencyKey** | **String** | UUID canônico minúsculo não nil, gerado por tentativa lógica. |
 **platformContactRequest** | [**PlatformContactRequest**](PlatformContactRequest.md) |  |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PlatformContactReceipt**](PlatformContactReceipt.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
