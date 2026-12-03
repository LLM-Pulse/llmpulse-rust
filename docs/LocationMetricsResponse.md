# LocationMetricsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**filters** | Option<[**models::MetricsFiltersEcho**](MetricsFiltersEcho.md)> |  | [optional]
**kpis** | Option<[**models::LocationMetricsKpis**](LocationMetricsKpis.md)> |  | [optional]
**data** | Option<[**Vec<models::LocationMetricsItem>**](LocationMetricsItem.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


