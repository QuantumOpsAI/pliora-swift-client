# ReferenceDataAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**searchBrazilianMunicipalities**](ReferenceDataAPI.md#searchbrazilianmunicipalities) | **GET** /reference/br/states/{state}/municipalities | Buscar municípios brasileiros por UF


# **searchBrazilianMunicipalities**
```swift
    open class func searchBrazilianMunicipalities(state: BrazilianState, query: String, acceptLanguage: String? = nil, limit: Int? = nil, completion: @escaping (_ data: BrazilianMunicipalitySearchView?, _ error: Error?) -> Void)
```

Buscar municípios brasileiros por UF

Busca autenticada no catálogo oficial de municípios brasileiros mantido pelo servidor a partir do IBGE. O termo tem 3 a 60 code points depois de trim, é normalizado sem acento nem distinção de maiúsculas e casa por prefixo do nome ou pelo início de uma palavra. Lista vazia é `200` com `items` vazio, nunca `404`. O limite é de 60 requisições por minuto por conta. O termo buscado nunca vai para log, métrica, trace nem analytics.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let state = BrazilianState() // BrazilianState | Sigla da UF brasileira cujos municípios serão buscados.
let query = "query_example" // String | Termo de 3 a 60 code points depois de trim. A busca não diferencia acento nem maiúsculas e casa por prefixo do nome ou pelo início de uma palavra. O termo nunca vai para log, métrica, trace nem analytics.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let limit = 987 // Int | Quantidade máxima de municípios devolvidos, de 1 a 20; o padrão é 20. (optional) (default to 20)

// Buscar municípios brasileiros por UF
ReferenceDataAPI.searchBrazilianMunicipalities(state: state, query: query, acceptLanguage: acceptLanguage, limit: limit) { (response, error) in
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
 **state** | [**BrazilianState**](.md) | Sigla da UF brasileira cujos municípios serão buscados. |
 **query** | **String** | Termo de 3 a 60 code points depois de trim. A busca não diferencia acento nem maiúsculas e casa por prefixo do nome ou pelo início de uma palavra. O termo nunca vai para log, métrica, trace nem analytics. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **limit** | **Int** | Quantidade máxima de municípios devolvidos, de 1 a 20; o padrão é 20. | [optional] [default to 20]

### Return type

[**BrazilianMunicipalitySearchView**](BrazilianMunicipalitySearchView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
