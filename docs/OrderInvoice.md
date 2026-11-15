# OrderInvoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**order_id** | Option<**String**> |  | [optional]
**number** | Option<**String**> |  | [optional]
**status** | Option<**String**> |  | [optional]
**created_at** | Option<[**models::A2CDateTime**](A2CDateTime.md)> |  | [optional]
**modified_at** | Option<[**models::A2CDateTime**](A2CDateTime.md)> |  | [optional]
**currency** | Option<**String**> |  | [optional]
**totals** | Option<[**models::OrderInvoiceTotals**](Order_Invoice_Totals.md)> |  | [optional]
**items** | Option<[**Vec<models::OrderInvoiceItem>**](Order_Invoice_Item.md)> |  | [optional]
**comments** | Option<[**Vec<models::OrderInvoiceComment>**](Order_Invoice_Comment.md)> |  | [optional]
**additional_fields** | Option<[**serde_json::Value**](.md)> |  | [optional]
**custom_fields** | Option<[**serde_json::Value**](.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


