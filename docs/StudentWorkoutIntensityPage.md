# StudentWorkoutIntensityPage

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asOf** | **Date** | Instante do servidor da primeira página; as seguintes só trazem resumo gravado até ele. |
**items** | [StudentWorkoutIntensityHistoryItem] | Os resumos da página, um por sessão; sessões com marca de exclusão nunca aparecem. |
**nextCursor** | **String** | Cursor opaco da próxima página, **nulo na última**. Nunca é offset, índice ou dado a ser interpretado pelo cliente; é base64url, sem espaço nem pontuação. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
