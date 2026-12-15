# FactCheckFindingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**title** | **String** |  | 
**truth** | Option<**String**> |  | [optional]
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**severity** | **Severity** |  (enum: high, medium, low) | 
**status** | **Status** |  (enum: confirmed, partly_true, not_error) | 
**project_id** | **i32** |  | 
**run_id** | Option<**i32**> |  | [optional]
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**diff_status** | Option<**DiffStatus**> |  (enum: new, persists) | [optional]
**explanation** | Option<**String**> |  | [optional]
**evidence_quote** | Option<**String**> |  | [optional]
**evidence_url** | Option<**String**> |  | [optional]
**outdated** | Option<**bool**> |  | [optional]
**first_seen_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**last_seen_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**own_site** | Option<**bool**> |  | [optional]
**fact** | Option<[**models::FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md)> |  | [optional]
**answers** | **i32** |  | 
**share** | **f64** |  | 
**models** | [**Vec<models::FactCheckFindingResponseAllOfModels>**](FactCheckFindingResponseAllOfModels.md) |  | 
**examples** | [**Vec<models::FactCheckFindingResponseAllOfExamples>**](FactCheckFindingResponseAllOfExamples.md) |  | 
**pages_checked** | Option<**bool**> |  | [optional]
**pages** | [**Vec<models::FactCheckFindingResponseAllOfPages>**](FactCheckFindingResponseAllOfPages.md) |  | 
**app_url** | Option<**String**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


