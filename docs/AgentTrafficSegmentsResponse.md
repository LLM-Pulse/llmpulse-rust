# AgentTrafficSegmentsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**tier** | Option<**Tier**> |  (enum: self_serve, grandfathered, enterprise) | [optional]
**clamped** | Option<**bool**> |  | [optional]
**dimension** | Option<[**models::AgentTrafficSegmentsDimension**](AgentTrafficSegmentsDimension.md)> |  | [optional]
**totals** | Option<[**models::AgentTrafficTotals**](AgentTrafficTotals.md)> |  | [optional]
**unique_url_count** | Option<**i32**> |  | [optional]
**data** | Option<[**Vec<models::AgentTrafficSegmentSummary>**](AgentTrafficSegmentSummary.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


