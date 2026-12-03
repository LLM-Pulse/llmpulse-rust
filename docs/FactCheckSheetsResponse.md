# FactCheckSheetsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**filters** | Option<[**models::FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md)> |  | [optional]
**page** | Option<**i32**> |  | [optional]
**per_page** | Option<**i32**> |  | [optional]
**total** | **i32** |  | 
**data** | [**Vec<models::FactCheckSheet>**](FactCheckSheet.md) |  | 
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


