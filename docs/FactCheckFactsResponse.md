# FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** |  | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**filters** | Option<[**models::FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md)> |  | [optional]
**max_facts** | Option<**i32**> |  | [optional]
**facts_status** | Option<**String**> |  | [optional]
**facts_refreshed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**total** | **i32** |  | 
**data** | [**Vec<models::FactCheckFact>**](FactCheckFact.md) |  | 
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


