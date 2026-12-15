# FactCheckFindingResponseAllOfFact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**statement** | **String** |  | 
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**status** | **String** |  | 
**period** | Option<**String**> |  | [optional]
**origin** | **Origin** |  (enum: site, verification, customer_choice, customer_edit, manual) | 
**team** | **bool** |  | 
**source_url** | Option<**String**> |  | [optional]
**observed_on** | Option<**chrono::NaiveDate**> |  | [optional]
**original_statement** | Option<**String**> |  | [optional]
**conflict_key** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


