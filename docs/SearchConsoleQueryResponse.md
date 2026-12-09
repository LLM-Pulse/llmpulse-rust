# SearchConsoleQueryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**property** | Option<[**models::SearchConsoleQueryResponseProperty**](SearchConsoleQueryResponseProperty.md)> |  | [optional]
**query** | Option<**std::collections::HashMap<String, serde_json::Value>**> |  | [optional]
**cached** | Option<**bool**> |  | [optional]
**fetched_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**response_aggregation_type** | Option<**String**> |  | [optional]
**metadata** | Option<[**models::SearchConsoleQueryResponseMetadata**](SearchConsoleQueryResponseMetadata.md)> |  | [optional]
**columns** | Option<[**Vec<models::SearchConsoleQueryResponseColumnsInner>**](SearchConsoleQueryResponseColumnsInner.md)> |  | [optional]
**rows** | Option<[**Vec<models::SearchConsoleQueryResponseRowsInner>**](SearchConsoleQueryResponseRowsInner.md)> |  | [optional]
**row_count** | Option<**i32**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


