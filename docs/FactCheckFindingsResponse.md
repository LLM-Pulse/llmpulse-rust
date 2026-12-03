# FactCheckFindingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**filters** | Option<[**models::FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md)> |  | [optional]
**page** | Option<**i32**> |  | [optional]
**per_page** | Option<**i32**> |  | [optional]
**total** | **i32** |  | 
**data** | [**Vec<models::FactCheckFindingsResponseDataInner>**](FactCheckFindingsResponseDataInner.md) |  | 
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


