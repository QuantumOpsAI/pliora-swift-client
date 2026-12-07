# StudentInvitationAcceptanceContextRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **String** | Credencial curta da jornada; nunca deve ser enviada em path, query, logs ou analytics. Apresentá-la aqui não consome o convite. |
**invitationId** | **String** | Conferência cruzada **opcional**. Quando presente tem de ser o convite daquele token; divergir responde &#x60;404 INVITATION_NOT_FOUND&#x60;. | [optional]
**platformSignal** | [**StudentPlatformAgeSignalInput**](StudentPlatformAgeSignalInput.md) | Sinal Apple/Google opcional transportado sem interpretação já na leitura do contexto, para o servidor calcular o estado de idade e dizer qual evidência ainda é exigida. A resposta nunca devolve este sinal nem publica limite, data ou idade: quem decide é o servidor. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
