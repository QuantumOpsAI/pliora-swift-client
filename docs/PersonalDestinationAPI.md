# PersonalDestinationAPI

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getPersonalStudentDiscomfortReport**](PersonalDestinationAPI.md#getpersonalstudentdiscomfortreport) | **GET** /personal/student-discomfort-reports/{discomfortReportId} | Ler um relato estruturado de desconforto, no contexto protegido do vínculo
[**getPersonalStudentWorkoutSessionIntensity**](PersonalDestinationAPI.md#getpersonalstudentworkoutsessionintensity) | **GET** /personal/students/{studentId}/workout-sessions/{sessionId}/intensity | Ler a intensidade de uma sessão do aluno
[**getPersonalStudentWorkoutSessionIntensityBreakdown**](PersonalDestinationAPI.md#getpersonalstudentworkoutsessionintensitybreakdown) | **GET** /personal/students/{studentId}/workout-sessions/{sessionId}/intensity/exercises | Ler o detalhe de intensidade por exercício e série de uma sessão do aluno
[**listPersonalStudentExerciseReportReferences**](PersonalDestinationAPI.md#listpersonalstudentexercisereportreferences) | **GET** /personal/students/{studentId}/exercise-report-references | Escolher um exercício comparável para o relatório pela Orientação
[**listPersonalStudentExerciseSessionHistory**](PersonalDestinationAPI.md#listpersonalstudentexercisesessionhistory) | **GET** /personal/students/{studentId}/exercise-session-history | Ler o histórico sessão a sessão de um exercício comparável do aluno
[**listPersonalStudentWorkoutIntensities**](PersonalDestinationAPI.md#listpersonalstudentworkoutintensities) | **GET** /personal/students/{studentId}/workout-intensities | Listar as intensidades compartilhadas de um aluno


# **getPersonalStudentDiscomfortReport**
```swift
    open class func getPersonalStudentDiscomfortReport(discomfortReportId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalStudentDiscomfortReportView?, _ error: Error?) -> Void)
```

Ler um relato estruturado de desconforto, no contexto protegido do vínculo

Leitura sem efeito colateral de **um relato individual**, endereçado pelo seu identificador e autorizada pelo **vínculo ativo** que o torna legível por este personal. É o contexto protegido de um relato — nunca \"os desconfortos do aluno\", nunca uma lista por pessoa e nunca uma agregação. **Ela existe porque o destino tem de ter leitura própria.** Abrir a prancha carregando apenas o que o item da fila já trazia transformaria a autorização do destino numa decisão de cliente, e faria a tela quebrar numa recarga, num retorno de segundo plano ou numa entrada direta. A autorização é verificada no servidor, a cada leitura, e **falha fechado**: sem decisão do servidor não há conteúdo. **Nenhum campo novo é criado para o fato do relato.** `report` é exatamente a mesma estrutura que a fila já publica em `PersonalAttentionDiscomfortParameters`, reusada sem alteração — `area`, `sensation` e `intensity` são os mesmos conjuntos de `ExecutionDiscomfortReportPayload`. Republicar esses mesmos campos numa forma própria criaria um segundo ponto de verdade sobre um fato que este contrato já descreve. **O texto livre escrito pelo aluno não trafega aqui, em hipótese nenhuma**, e nenhum campo sinaliza que ele existe: um \"o aluno escreveu uma observação\" devolveria, em forma de metadado, exatamente a informação que a regra retira. A observação permanece legível somente por quem a escreveu. A ausência é **por construção**, não filtro de cliente. **O que ela acrescenta ao fato são duas coisas, e só elas:** o contexto de execução daquele exercício naquela sessão, dentro do conteúdo mínimo já fixado para o acompanhamento, e o **estado de reconhecimento** daquele relato — autoria e instante, reusando a projeção que o próprio ato já publica, com `null` quando ninguém reconheceu ainda. `null` é ausência de ato, nunca negação e nunca zero. **Nada aqui é juízo.** A leitura não avalia, não classifica risco, não diagnostica, não declara ninguém liberado e não carrega rótulo de desfecho — \"resolvido\", \"tratado\", \"avaliado\", \"ok\", \"liberado\" não existem nesta superfície. Ela também não agrega relatos em gravidade: não há contagem, média de intensidade, área mais frequente nem série estatística. Intensidade é o valor declarado num relato. Um relato inexistente e um relato de outro personal respondem de forma indistinguível. Os `403` de perda de acesso nomeiam os três veredictos vigentes da norma — `RELATIONSHIP_PAUSED`, `RELATIONSHIP_INACTIVE` e `SHARING_GRANT_REQUIRED` — distintos de `FORBIDDEN` genérico e de `404 DISCOMFORT_REPORT_NOT_FOUND`: perda de acesso não é ausência de relato, e nenhum dos dois é indisponibilidade, que é `500 INTERNAL_ERROR`. **Falha nunca se apresenta como ausência de desconforto.**

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let discomfortReportId = "discomfortReportId_example" // String | Identificador público opaco do relato lido. É sempre um relato individual — o mesmo alvo que `acknowledgePersonalStudentDiscomfortReport` reconhece e que o item da fila publica. Não existe identificador de aluno, de sessão ou de coleção nesta posição.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler um relato estruturado de desconforto, no contexto protegido do vínculo
PersonalDestinationAPI.getPersonalStudentDiscomfortReport(discomfortReportId: discomfortReportId, acceptLanguage: acceptLanguage) { (response, error) in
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
 **discomfortReportId** | **String** | Identificador público opaco do relato lido. É sempre um relato individual — o mesmo alvo que &#x60;acknowledgePersonalStudentDiscomfortReport&#x60; reconhece e que o item da fila publica. Não existe identificador de aluno, de sessão ou de coleção nesta posição. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalStudentDiscomfortReportView**](PersonalStudentDiscomfortReportView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalStudentWorkoutSessionIntensity**
```swift
    open class func getPersonalStudentWorkoutSessionIntensity(studentId: String, sessionId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: PersonalWorkoutSessionIntensityView?, _ error: Error?) -> Void)
```

Ler a intensidade de uma sessão do aluno

Resumo minimizado de intensidade de uma sessão do aluno (`DOC-WEARABLE-HEALTH-RUNTIME-SERVER` §6). As portas são reavaliadas nesta chamada: capacidade de personal, vínculo ativo, consentimento de saúde efetivo e compartilhamento vigente. Aluno inexistente, de outro personal ou com vínculo pausado/encerrado é `404 STUDENT_NOT_FOUND`; consentimento fechado ou compartilhamento ausente é o mesmo `403 INTENSITY_SHARING_REQUIRED`, sem revelar qual porta fechou. Só então a sessão é endereçada: inexistente ou de outro vínculo é `404 SESSION_NOT_FOUND`; sem resumo, excluída ou começada antes do `sharedSince` vigente é `404 INTENSITY_NOT_FOUND`. A view nunca publica FC mínima, instantes nativos, `recordedAt`, fonte, modelo de zona, referência de FC máxima nem limites de zona em bpm.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let studentId = "studentId_example" // String | Aluno do vínculo ativo do personal autenticado.
let sessionId = "sessionId_example" // String | Sessão do aluno autenticado, com a mesma identidade adotada em `POST /student/workout-sessions`. Existência fora do escopo do ator nunca é revelada: ausência e falta de autorização respondem de forma indistinguível.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler a intensidade de uma sessão do aluno
PersonalDestinationAPI.getPersonalStudentWorkoutSessionIntensity(studentId: studentId, sessionId: sessionId, acceptLanguage: acceptLanguage) { (response, error) in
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
 **studentId** | **String** | Aluno do vínculo ativo do personal autenticado. |
 **sessionId** | **String** | Sessão do aluno autenticado, com a mesma identidade adotada em &#x60;POST /student/workout-sessions&#x60;. Existência fora do escopo do ator nunca é revelada: ausência e falta de autorização respondem de forma indistinguível. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**PersonalWorkoutSessionIntensityView**](PersonalWorkoutSessionIntensityView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPersonalStudentWorkoutSessionIntensityBreakdown**
```swift
    open class func getPersonalStudentWorkoutSessionIntensityBreakdown(studentId: String, sessionId: String, acceptLanguage: String? = nil, completion: @escaping (_ data: StudentWorkoutSessionIntensityBreakdownView?, _ error: Error?) -> Void)
```

Ler o detalhe de intensidade por exercício e série de uma sessão do aluno

Detalhe de intensidade por exercício e série lido pelo personal (`DOC-WEARABLE-HEALTH-RUNTIME-SERVER` §6.1 e §7.4), com as mesmas portas, ordem de negação e recorte `sharedSince` da leitura do resumo. A view é a mesma do aluno porque ela já não contém nenhum campo excluído da view do personal. Aluno inalcançável é `404 STUDENT_NOT_FOUND`; consentimento fechado ou compartilhamento ausente é `403 INTENSITY_SHARING_REQUIRED`; sessão inexistente ou de outro vínculo é `404 SESSION_NOT_FOUND`; sem detalhe, excluída ou anterior ao compartilhamento vigente é `404 INTENSITY_NOT_FOUND`.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let studentId = "studentId_example" // String | Aluno do vínculo ativo do personal autenticado.
let sessionId = "sessionId_example" // String | Sessão do aluno autenticado, com a mesma identidade adotada em `POST /student/workout-sessions`. Existência fora do escopo do ator nunca é revelada: ausência e falta de autorização respondem de forma indistinguível.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)

// Ler o detalhe de intensidade por exercício e série de uma sessão do aluno
PersonalDestinationAPI.getPersonalStudentWorkoutSessionIntensityBreakdown(studentId: studentId, sessionId: sessionId, acceptLanguage: acceptLanguage) { (response, error) in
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
 **studentId** | **String** | Aluno do vínculo ativo do personal autenticado. |
 **sessionId** | **String** | Sessão do aluno autenticado, com a mesma identidade adotada em &#x60;POST /student/workout-sessions&#x60;. Existência fora do escopo do ator nunca é revelada: ausência e falta de autorização respondem de forma indistinguível. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]

### Return type

[**StudentWorkoutSessionIntensityBreakdownView**](StudentWorkoutSessionIntensityBreakdownView.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalStudentExerciseReportReferences**
```swift
    open class func listPersonalStudentExerciseReportReferences(studentId: String, acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: PersonalStudentExerciseReportReferencesPage?, _ error: Error?) -> Void)
```

Escolher um exercício comparável para o relatório pela Orientação

Coleção delimitada ao vínculo ativo atual do personal com o aluno, autorizada pelo servidor a cada página. Não depende de atenção aberta. O `studentId` vem de `getPersonalStudentOperation.item.studentId`. Esta leitura acontece na ação de escolher exercício, não na composição da tela Orientação. O conjunto contém as chaves distintas de exercícios das versões publicadas para este vínculo e as chaves efetivamente executadas em sessões deste mesmo vínculo. Na referência, `exerciseId` é o `prescribedExerciseId` da versão publicada, a identidade que o relatório já recebe, nunca o identificador do catálogo. A chave prescrita usa `prescribedVariantId` como `variantId`, sem inventar contexto de equipamento quando a prescrição não o registra. Uma chave executada preserva a identidade prescrita, a variante efetivamente executada e o contexto registrado na execução; não os substitui pelos da variante prescrita. Rascunhos, modelos, planos de outro vínculo e histórico de outro personal nunca entram. A chave é exercício + variante + contexto de equipamento; contexto ausente não é curinga e não mistura equipamentos. O contexto publicado é o registrado para a chave — inclusive o contexto-padrão interno quando é ele que está registrado — e o cliente o devolve verbatim e nunca o interpreta. Rótulos vêm do conteúdo autorado preservado na versão da prescrição que identifica o exercício ou sua alternativa autorizada, nunca de cache do catálogo. Cada trio aparece uma vez. Um rótulo indispensável que não puder ser recuperado **omite a chave da página**, com a omissão registrada em log de auditoria no servidor (`exercise_report_reference_omitted`, código `EXERCISE_LABEL_UNRESOLVED`): a chave sem rótulo nunca foi navegável — o relatório a recusaria com `422` —, e derrubar a leitura inteira por uma posição isolada transformaria dado ruim em indisponibilidade. A página continua sendo preenchida com as posições seguintes, sem lacuna de ordenação nem de cursor; o servidor não inventa rótulo e nunca fabrica conjunto vazio — a omissão é por chave, nunca uma forma de esvaziar a coleção. O cliente escolhe uma chave recebida e chama `listPersonalStudentExerciseSessionHistory` usando o mesmo `studentId`, `exerciseId`, `variantId` e, somente se presente, `equipmentContextKey`, devolvido verbatim. Não inventa variante, equipamento, execução ou exercício padrão. O relatório relê e autoriza independentemente: referências não concedem acesso. Chave desconhecida e chave fora deste vínculo são recusadas de modo indistinguível, sem confirmar existência, no relatório. Ordem total crescente por `exerciseId`, `variantId` e `equipmentContextKey` (ausente antes de presente), sem duplicar a mesma chave. Paginação por cursor opaco emitido pelo servidor e vinculado à conta, vínculo e coleção; nunca offset. O cliente não fabrica cursor nem soma contagens. Página vazia tem `nextCursor` nulo e significa apenas ausência de referências nesta leitura, nunca zero de execução ou bem-estar. Indisponibilidade responde erro, nunca coleção vazia. A falha da projeção é `503 PERSONAL_STUDENT_OPERATIONS_UNAVAILABLE`; falha transversal de sessão é `503 SERVICE_UNAVAILABLE`, como na lista operacional. A autorização e as recusas reutilizam a leitura individual: aluno inexistente e aluno que nunca foi deste personal recebem o mesmo 404. Para vínculo próprio, os motivos da recusa não carregam categoria de compartilhamento, conteúdo protegido ou prosa sobre escolhas do aluno. Falha ou perda de acesso entre telas descarta conteúdo anterior; não há autorização por cache.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let studentId = "studentId_example" // String | Identificador recebido na leitura individual da Orientação.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco de continuação emitido nesta coleção para esta conta e vínculo. (optional)
let limit = 987 // Int | Quantidade solicitada por página, limitada pelo servidor. (optional) (default to 20)

// Escolher um exercício comparável para o relatório pela Orientação
PersonalDestinationAPI.listPersonalStudentExerciseReportReferences(studentId: studentId, acceptLanguage: acceptLanguage, cursor: cursor, limit: limit) { (response, error) in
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
 **studentId** | **String** | Identificador recebido na leitura individual da Orientação. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco de continuação emitido nesta coleção para esta conta e vínculo. | [optional]
 **limit** | **Int** | Quantidade solicitada por página, limitada pelo servidor. | [optional] [default to 20]

### Return type

[**PersonalStudentExerciseReportReferencesPage**](PersonalStudentExerciseReportReferencesPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalStudentExerciseSessionHistory**
```swift
    open class func listPersonalStudentExerciseSessionHistory(studentId: String, exerciseId: String, variantId: String, acceptLanguage: String? = nil, equipmentContextKey: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: PersonalStudentExerciseSessionHistoryPage?, _ error: Error?) -> Void)
```

Ler o histórico sessão a sessão de um exercício comparável do aluno

Leitura sem efeito colateral do **histórico sessão a sessão** de um exercício comparável de um aluno do vínculo ativo, paginada por cursor opaco, com `asOf` do servidor. Ela é a superfície que o destino `STUDENT_EXERCISE_EXECUTION_REPORT` abre **no exercício em questão**, não na visão geral do aluno. **Decisão do owner de 2026-09-20, e o estado que ela supera.** Até aquela data o histórico sessão a sessão **não tinha superfície nenhuma**, e este contrato o declarava na descrição de `PersonalAttentionLoadDivergenceParameters`: o item da fila publica o **fato agregado** que sustenta o limiar — a carga prescrita e a executada da ocorrência mais recente — e mais nada. O owner decidiu que o relatório mostra o histórico sessão a sessão, não apenas a divergência que motivou o item, e esta operação é essa superfície. **O item não mudou**: a série continua não entrando por ele, e continua sendo leitura própria de destino. **A chave de comparabilidade é o trio exercício + variante + contexto de equipamento.** Cargas de variantes ou de contextos de equipamento diferentes **nunca** são somadas, mediadas nem apresentadas como a mesma série, e unidade divergente nunca é convertida. O vocabulário de ausência é reusado, não recriado: `comparisonStatus` é o `ComparisonStatus` já publicado — o enum, não a leitura de sync em que ele aparece hoje. **A paginação é exclusivamente por cursor opaco**, na convenção do repositório: o cliente não interpreta o cursor, não o constrói, não o trata como offset e **não soma contagens entre páginas**. `nextCursor` é nulo na última página. A ordem é do servidor, do mais recente para o mais antigo, e é total. **O que esta leitura nunca publica, e a proibição é de contrato, não de tela:** **aderência** em nenhuma forma — nem percentual, nem semanal, nem \"X de Y treinos\"; **veredicto de melhor execução**, porque maior carga não é sinônimo de melhor resultado e o produto não ordena `30 kg x 3` contra `25 kg x 12`; **estatística de sessão promovida a métrica** — média, total ou tendência — nem escore; **classificação de risco**; e **texto livre de desconforto, conteúdo de anamnese, de triagem ou de consentimento**, em nenhum campo. Ela também não emite interpretação: \"aumentar a carga\", \"o aluno regrediu\" e equivalentes são decisão metodológica do personal, não do produto. O bloco `projections` publica somente as projeções determinísticas autorizadas — última execução comparável, divergência recorrente, direção numérica de progressão ou regressão e substituição recorrente —, sempre com selo `PROJECTION` e janela do servidor. A direção numérica nunca vira interpretação sobre a pessoa. **Ausência nunca vira zero e nunca afirma saúde.** Exercício sem carga prescrita não tem comparação, e nenhum valor presumido é preenchido para destravá-la: os dois lados do par são explicitamente anuláveis. Lista vazia é exatamente \"não há execução comparável nesta chave nesta leitura\" — nunca indisponibilidade, nunca \"está indo bem\" e nunca uma afirmação sobre a pessoa. Um aluno inexistente e um aluno de outra relação respondem de forma indistinguível. Os `403` de perda de acesso nomeiam `RELATIONSHIP_PAUSED`, `RELATIONSHIP_INACTIVE` e `SHARING_GRANT_REQUIRED`, distintos de `FORBIDDEN` genérico e de `404 STUDENT_NOT_FOUND`; nenhum deles é indisponibilidade, que é `500 INTERNAL_ERROR`. **Falha nunca se apresenta como série vazia.** Pela Orientação, os parâmetros vêm de `listPersonalStudentExerciseReportReferences`; pela fila de atenção, os itens `LOAD_DIVERGENCE_RECURRING` e `EXERCISE_SUBSTITUTION_RECURRING` publicam `equipmentContextKey` sempre que o contexto discrimina o par, e o cliente o repassa verbatim — sem ele a chamada responderia `422` justamente onde o contexto discrimina. A cada leitura o servidor verifica também que a chave pertence ao vínculo atual; chave desconhecida e chave de outro vínculo respondem o mesmo `422 VALIDATION_ERROR`, sem confirmar existência. Uma referência recebida antes não concede acesso. Contexto de equipamento ausente não é curinga: o servidor o resolve para o único contexto que o par exercício + variante registra neste vínculo, entre as chaves publicadas e as executadas; com dois ou mais contextos o par discrimina e a ausência responde `422 VALIDATION_ERROR` com `equipmentContextKey` em `fieldErrors`, igual à da chave desconhecida. Desconhecida é a chave que o vínculo não publica nem executa — e só ela: a chave publicada cujo contexto registrado é ausência permanece válida, e a consulta sem `equipmentContextKey` a alcança pela mesma regra, porque a ausência registrada não é ambiguidade. Nenhuma resposta nova de perda de acesso é acrescentada aqui por esta entrada de navegação.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let studentId = "studentId_example" // String | Aluno do vínculo ativo do personal autenticado.
let exerciseId = "exerciseId_example" // String | Exercício comparável. Primeiro membro da chave de comparabilidade; a leitura é sempre de um exercício, nunca do aluno inteiro.
let variantId = "variantId_example" // String | Variante do exercício. Segundo membro da chave: o histórico da variante A nunca traz execução da variante B, e a série jamais junta as duas.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let equipmentContextKey = "equipmentContextKey_example" // String | Contexto de equipamento que fecha a chave de comparabilidade, devolvido verbatim a partir de uma referência publicada ou de um item da fila. Código de máquina estável, **nunca nome de aparelho exibível**. Ausente, o servidor resolve a chave pelo único contexto que o par `exerciseId` + `variantId` registra neste vínculo, entre as chaves publicadas e as executadas. Com dois ou mais contextos o par discrimina e a ausência é ambígua: a resposta é `422 VALIDATION_ERROR`, com `equipmentContextKey` em `fieldErrors`, igual à da chave desconhecida. Desconhecida é a chave que o vínculo não publica nem executa — e só ela: a chave publicada cujo contexto registrado é ausência permanece válida e é alcançada pela consulta sem contexto. Ausência aqui nunca é curinga nem equipamento padrão presumido. (optional)
let cursor = "cursor_example" // String | Cursor opaco de continuação devolvido por uma página anterior; nunca é offset, ID interno ou dado a ser interpretado pelo cliente. Ele codifica a posição na ordenação total definida por esta operação. (optional)
let limit = 987 // Int | Tamanho de página solicitado pelo cliente; o padrão é 20 e o servidor impõe o máximo de 100, podendo devolver menos itens. (optional) (default to 20)

// Ler o histórico sessão a sessão de um exercício comparável do aluno
PersonalDestinationAPI.listPersonalStudentExerciseSessionHistory(studentId: studentId, exerciseId: exerciseId, variantId: variantId, acceptLanguage: acceptLanguage, equipmentContextKey: equipmentContextKey, cursor: cursor, limit: limit) { (response, error) in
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
 **studentId** | **String** | Aluno do vínculo ativo do personal autenticado. |
 **exerciseId** | **String** | Exercício comparável. Primeiro membro da chave de comparabilidade; a leitura é sempre de um exercício, nunca do aluno inteiro. |
 **variantId** | **String** | Variante do exercício. Segundo membro da chave: o histórico da variante A nunca traz execução da variante B, e a série jamais junta as duas. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **equipmentContextKey** | **String** | Contexto de equipamento que fecha a chave de comparabilidade, devolvido verbatim a partir de uma referência publicada ou de um item da fila. Código de máquina estável, **nunca nome de aparelho exibível**. Ausente, o servidor resolve a chave pelo único contexto que o par &#x60;exerciseId&#x60; + &#x60;variantId&#x60; registra neste vínculo, entre as chaves publicadas e as executadas. Com dois ou mais contextos o par discrimina e a ausência é ambígua: a resposta é &#x60;422 VALIDATION_ERROR&#x60;, com &#x60;equipmentContextKey&#x60; em &#x60;fieldErrors&#x60;, igual à da chave desconhecida. Desconhecida é a chave que o vínculo não publica nem executa — e só ela: a chave publicada cujo contexto registrado é ausência permanece válida e é alcançada pela consulta sem contexto. Ausência aqui nunca é curinga nem equipamento padrão presumido. | [optional]
 **cursor** | **String** | Cursor opaco de continuação devolvido por uma página anterior; nunca é offset, ID interno ou dado a ser interpretado pelo cliente. Ele codifica a posição na ordenação total definida por esta operação. | [optional]
 **limit** | **Int** | Tamanho de página solicitado pelo cliente; o padrão é 20 e o servidor impõe o máximo de 100, podendo devolver menos itens. | [optional] [default to 20]

### Return type

[**PersonalStudentExerciseSessionHistoryPage**](PersonalStudentExerciseSessionHistoryPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listPersonalStudentWorkoutIntensities**
```swift
    open class func listPersonalStudentWorkoutIntensities(studentId: String, acceptLanguage: String? = nil, cursor: String? = nil, limit: Int? = nil, completion: @escaping (_ data: PersonalStudentWorkoutIntensityPage?, _ error: Error?) -> Void)
```

Listar as intensidades compartilhadas de um aluno

Histórico de intensidade compartilhado neste vínculo (`DOC-WEARABLE-HEALTH-RUNTIME-SERVER` §6): um item por sessão com resumo gravado, do mais recente ao mais antigo, somente sessões deste vínculo e começadas a partir do `sharedSince` vigente. As portas são reavaliadas em cada página: vínculo inalcançável é `404 STUDENT_NOT_FOUND`; consentimento fechado ou compartilhamento ausente é `403 INTENSITY_SHARING_REQUIRED`, sem revelar qual porta fechou. O cursor opaco é selado com o `asOf` da primeira página, o vínculo e o `sharedSince`; cursor malformado, de outra rota, personal, vínculo ou `sharedSince` é `422` com `field = cursor`. `nextCursor` é nulo na última página; nenhuma página publica `total` nem contagem.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FitAppClientSwift

let studentId = "studentId_example" // String | Aluno do vínculo ativo do personal autenticado.
let acceptLanguage = "acceptLanguage_example" // String | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q=0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. (optional)
let cursor = "cursor_example" // String | Cursor opaco devolvido por uma página anterior desta rota; nunca é offset ou dado interpretável. (optional)
let limit = 987 // Int | Tamanho de página solicitado; o padrão é 20 e o máximo é 50. (optional) (default to 20)

// Listar as intensidades compartilhadas de um aluno
PersonalDestinationAPI.listPersonalStudentWorkoutIntensities(studentId: studentId, acceptLanguage: acceptLanguage, cursor: cursor, limit: limit) { (response, error) in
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
 **studentId** | **String** | Aluno do vínculo ativo do personal autenticado. |
 **acceptLanguage** | **String** | Preferência conforme RFC 9110. Canonicalizar tags BCP 47; descartar item inválido ou q&#x3D;0; ordenar por q decrescente e primeira posição no empate; consolidar duplicatas pela maior preferência e primeira posição associada a ela; selecionar somente match exato em {pt-BR, en-US}. pt, en, pt-PT e en-GB não implicam região. Wildcard elegível, ausência, valor integralmente inválido ou falta de match resolvem para pt-BR. Influencia somente server_localized e formatação autorizada; nunca altera client_owned, editorial, authored_preserved ou machine_code. | [optional]
 **cursor** | **String** | Cursor opaco devolvido por uma página anterior desta rota; nunca é offset ou dado interpretável. | [optional]
 **limit** | **Int** | Tamanho de página solicitado; o padrão é 20 e o máximo é 50. | [optional] [default to 20]

### Return type

[**PersonalStudentWorkoutIntensityPage**](PersonalStudentWorkoutIntensityPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
