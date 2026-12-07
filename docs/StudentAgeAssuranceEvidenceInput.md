# StudentAgeAssuranceEvidenceInput

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dateOfBirth** | **Date** | Data de nascimento declarada pela pessoa, no calendário civil; opcional quando o sinal da plataforma é a evidência. | [optional]
**platformSignal** | [**StudentPlatformAgeSignalInput**](StudentPlatformAgeSignalInput.md) | Sinal Apple/Google normalizado. Presente quando a plataforma expõe a API de faixa etária; ausente quando ela não existe no ambiente. Nunca é síntese, estimativa ou classificação calculada pelo aplicativo. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
