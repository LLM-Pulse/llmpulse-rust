# UrlSegmentationPreviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**valid** | Option<**bool**> |  | [optional]
**total_urls** | Option<**i32**> |  | [optional]
**total_requests** | Option<**i32**> |  | [optional]
**matched_urls** | Option<**i32**> |  | [optional]
**matched_requests** | Option<**i32**> |  | [optional]
**coverage_urls_pct** | Option<**f64**> |  | [optional]
**coverage_requests_pct** | Option<**f64**> |  | [optional]
**sample_source** | Option<**String**> |  | [optional]
**truncated** | Option<**bool**> |  | [optional]
**query_stripped_warning** | Option<**bool**> |  | [optional]
**duration_ms** | Option<**f64**> |  | [optional]
**dsl_source** | Option<**String**> |  | [optional]
**segments** | Option<[**Vec<models::UrlSegmentationPreviewSegment>**](UrlSegmentationPreviewSegment.md)> |  | [optional]
**unmatched_urls** | Option<[**Vec<models::UrlSegmentationSampleUrl>**](UrlSegmentationSampleUrl.md)> |  | [optional]
**suggested_additions** | Option<[**Vec<models::UrlSegmentationSuggestedAddition>**](UrlSegmentationSuggestedAddition.md)> | Present when suggest_unmatched=true; validated additive AI rule suggestions covering unmatched URLs. | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


