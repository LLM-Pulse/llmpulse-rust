# FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**filters** | Option<[**models::FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md)> |  | [optional]
**max_facts** | Option<**i32**> | The most facts that can be active at once | [optional]
**facts_status** | Option<**String**> | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional]
**facts_refreshed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**total** | **i32** |  | 
**data** | [**Vec<models::FactCheckFact>**](FactCheckFact.md) |  | 
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


