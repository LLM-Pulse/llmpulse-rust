# AgentTrafficUrlsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**view** | Option<**View**> |  (enum: aggregated, by_day) | [optional]
**tier** | Option<**Tier**> |  (enum: self_serve, grandfathered, enterprise) | [optional]
**clamped** | Option<**bool**> |  | [optional]
**dimension** | Option<**String**> |  | [optional]
**segment** | Option<**String**> |  | [optional]
**sort** | Option<**Sort**> |  (enum: requests, errors, bytes, avg_ttfb_ms, last_seen, first_seen, day) | [optional]
**sort_dir** | Option<**SortDir**> |  (enum: asc, desc) | [optional]
**page** | Option<**i32**> |  | [optional]
**per_page** | Option<**i32**> |  | [optional]
**total** | Option<**i32**> |  | [optional]
**unique_url_count** | Option<**i32**> |  | [optional]
**totals** | Option<[**models::AgentTrafficTotals**](AgentTrafficTotals.md)> |  | [optional]
**facets** | Option<[**models::AgentTrafficUrlsFacets**](AgentTrafficUrlsFacets.md)> |  | [optional]
**data** | Option<[**Vec<models::AgentTrafficUrlRow>**](AgentTrafficUrlRow.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


