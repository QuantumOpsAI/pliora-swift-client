# PersonalRelationshipsAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**listPersonalStudents**](PersonalRelationshipsAPI.md#listpersonalstudents) | **GET** /personal/students | Listar a carteira de relacionamentos do personal por estado


# **listPersonalStudents**
```swift
    open class func listPersonalStudents(status: RelationshipStatus, acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, q: String? = nil, completion: @escaping (_ data: PersonalStudentPage?, _ error: Error?) -> Void)
```

Listar a carteira de relacionamentos do personal por estado

Carteira de relacionamentos do personal autenticado, **sempre filtrada por um único estado**. `status` é obrigatório de propósito: `ACTIVE`, `PAUSED` e `ENDED` são estados distintos e nenhuma página os mistura, de modo que `PAUSED` não pode ser somado a `ACTIVE` nem a `ENDED` por acidente de leitura. Os contadores de `PersonalRelationshipSummary` usam exatamente os mesmos estados e a mesma semântica desta lista. A paginação é exclusivamente por cursor opaco: o cliente não interpreta o cursor, não existe offset e o servidor é a autoridade exclusiva da ordenação, do limite efetivo e da continuação. O padrão é 20 itens e o máximo é 100. `studentLabel` é **somente** o nome opcional autorado no convite que originou o vínculo. Ele nunca é lido do perfil atual do aluno, e por isso uma relação encerrada não depende do perfil mutável do ex-aluno: o rótulo de uma relação `ENDED` permanece como estava quando a relação existia. `studentName` é outro dado, de outro dono: o nome que o **próprio aluno** informou no Perfil (`getStudentProfile`/`saveStudentProfile`), como ele escreveu, para o personal identificá-lo com mais facilidade (`DEC-HOME-5`). Só vem nos vínculos `ACTIVE` e `PAUSED`, onde **nunca é nulo** — o nome é obrigatório no onboarding do aluno, antes do vínculo (`DEC-PHOME-6`) —; em `ENDED` é sempre `null`, porque o nome é do aluno e não acompanha um vínculo encerrado — o `studentLabel` de uma relação `ENDED` continua como estava. Não é o `studentDisplayName` dos convites, que é metadado privado do personal. **A tela mostra `studentName` quando houver, com `studentLabel` como linha secundária quando os dois existem e diferem; sem `studentName`, mostra só `studentLabel` — em `ENDED`, ou como caso defensivo.** Nenhuma tela traduz o nome, o trunca sem reticências ou o usa como chave. A projeção não publica e-mail, telefone, destino do convite, cidade, avatar, contador nem qualquer dado de saúde. **`pausedBy` (desde 0.93.0)** acompanha exatamente os itens `PAUSED` e diz, por papel, de que lado veio a pausa: é o que a lista `Vínculos pausados` da aba Alunos (`DOC-RELATIONSHIP-LIFECYCLE` §6.2) lê com `status = PAUSED`. Dizer ao personal que foi o aluno quem pausou é `P7`, decisão do owner (2026-10-17, opção A). Cada linha abre `getPersonalStudentRelationship` pelo `relationshipId`. **Busca por nome (`q`, desde 0.156.0).** Sem `q`, a leitura é a mesma de antes. Com `q`, servidor e alvos são normalizados (minúsculas, sem acento) e `q` é dividido por espaços em até 5 palavras; o vínculo casa quando **toda** palavra é prefixo de alguma palavra do nome do perfil **ou** do rótulo do convite. Com `status = ENDED`, só o rótulo do convite é considerado e o nome nunca é devolvido. Primeiro vem quem tem alguma palavra de `q` como prefixo do **início** do nome exibido (nome do perfil, senão rótulo); depois, a ordem alfabética do nome exibido normalizado, com desempate por `relationshipId`. Aluno de outro personal nunca aparece: o resultado é vazio, igual ao de um nome inexistente. A paginação usa os mesmos `cursor` e `limit`; o cursor de busca é selado também com o `q` normalizado, e cursor de outra busca, ou de lista sem `q`, é `422` no campo `cursor`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let status = RelationshipStatus() // RelationshipStatus | Estado do vínculo projetado por esta página. Obrigatório: não existe leitura que misture estados, porque uma página mista permitiria somar `PAUSED` a `ACTIVE` ou a `ENDED`.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco de continuação devolvido por uma página anterior; nunca é offset, ID interno ou dado a ser interpretado pelo cliente. (optional)
let limit = 987 // Int | Tamanho de página solicitado pelo cliente; o padrão é 20 e o servidor impõe o máximo de 100, podendo devolver menos itens. (optional) (default to 20)
let q = "q_example" // String | Trecho do nome a procurar. Depois de aparado, de 2 a 100 caracteres e no máximo 5 palavras; fora disso a resposta é `422` com `fieldErrors[].field = q`. (optional)

// Listar a carteira de relacionamentos do personal por estado
PersonalRelationshipsAPI.listPersonalStudents(status: status, acceptLanguage: acceptLanguage, cursor: cursor, limit: limit, q: q) { (response, error) in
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
 **status** | [**RelationshipStatus**](.md) | Estado do vínculo projetado por esta página. Obrigatório: não existe leitura que misture estados, porque uma página mista permitiria somar &#x60;PAUSED&#x60; a &#x60;ACTIVE&#x60; ou a &#x60;ENDED&#x60;. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco de continuação devolvido por uma página anterior; nunca é offset, ID interno ou dado a ser interpretado pelo cliente. | [optional]
 **limit** | **Int** | Tamanho de página solicitado pelo cliente; o padrão é 20 e o servidor impõe o máximo de 100, podendo devolver menos itens. | [optional] [default to 20]
 **q** | **String** | Trecho do nome a procurar. Depois de aparado, de 2 a 100 caracteres e no máximo 5 palavras; fora disso a resposta é &#x60;422&#x60; com &#x60;fieldErrors[].field &#x3D; q&#x60;. | [optional]

### Return type

[**PersonalStudentPage**](PersonalStudentPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
