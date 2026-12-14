# QuerySiteCrawlUrlsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**filter_groups** | Option<[**Vec<Vec<serde_json::Value>>**](Vec.md)> |  | [optional]
**preset** | Option<**Preset**> |  (enum: ai_blocked, non_indexable, crawl_waste, orphans_in_logs, ai_cited, slow_pages, high_value_deep) | [optional]
**nl_query** | Option<**String**> |  | [optional]
**search** | Option<**String**> |  | [optional]
**dimension_id** | Option<**i32**> |  | [optional]
**segment** | Option<**String**> |  | [optional]
**select** | Option<**Vec<String>**> |  | [optional]
**sort** | Option<**String**> |  | [optional]
**direction** | Option<**Direction**> |  (enum: asc, desc) | [optional]
**limit** | Option<**u32**> |  | [optional][default to 50]
**offset** | Option<**u32**> |  | [optional][default to 0]
**logs_days** | Option<**u32**> |  | [optional][default to 30]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


