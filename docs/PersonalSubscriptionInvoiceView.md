# PersonalSubscriptionInvoiceView

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoiceId** | **String** | Identificador público opaco. O cliente não deve inferir semântica, ordem ou tipo interno. |
**kind** | [**PersonalSubscriptionInvoiceKind**](PersonalSubscriptionInvoiceKind.md) |  |
**status** | [**PersonalSubscriptionInvoiceStatus**](PersonalSubscriptionInvoiceStatus.md) |  |
**period** | [**PersonalSubscriptionPeriod**](PersonalSubscriptionPeriod.md) |  | [optional]
**lines** | [PersonalSubscriptionQuoteLine] |  |
**total** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) |  |
**refundedAmount** | [**PersonalSubscriptionMoney**](PersonalSubscriptionMoney.md) |  |
**dueDate** | **Date** | Data civil no calendário ISO 8601, sem horário ou timezone. |
**paidAt** | **Date** | Instante RFC 3339 / ISO 8601 com offset explícito. | [optional]
**paymentMethodType** | [**PersonalSubscriptionPaymentMethodType**](PersonalSubscriptionPaymentMethodType.md) |  | [optional]
**fiscalDocumentStatus** | [**PersonalSubscriptionFiscalDocumentStatus**](PersonalSubscriptionFiscalDocumentStatus.md) |  |
**pix** | [**PersonalSubscriptionPixInstructions**](PersonalSubscriptionPixInstructions.md) |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
