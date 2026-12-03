# FactCheckFindingFields

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**title** | **String** | What the AI answers say | 
**truth** | Option<**String**> | What is true, from the brand's facts | [optional]
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**severity** | **Severity** |  (enum: high, medium, low) | 
**status** | **Status** |  (enum: confirmed, partly_true, not_error) | 
**fixed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When someone marked the source of the error fixed | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


