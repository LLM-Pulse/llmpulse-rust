# UrlSegmentationSuggestedAddition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | Option<**Action**> |  (enum: new_rule, extend_rule) | [optional]
**reason** | Option<**String**> |  | [optional]
**target_slug** | Option<**String**> |  | [optional]
**target_name** | Option<**String**> |  | [optional]
**rule** | Option<[**models::UrlSegmentationRule**](UrlSegmentationRule.md)> |  | [optional]
**add_clauses** | Option<[**Vec<Vec<models::UrlSegmentationCondition>>**](Vec.md)> |  | [optional]
**dsl_snippet** | Option<**String**> |  | [optional]
**added_urls** | Option<**i32**> |  | [optional]
**added_requests** | Option<**i32**> |  | [optional]
**added_url_share_pct** | Option<**f64**> |  | [optional]
**added_request_share_pct** | Option<**f64**> |  | [optional]
**sample_matched_urls** | Option<[**Vec<models::UrlSegmentationSampleUrl>**](UrlSegmentationSampleUrl.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


