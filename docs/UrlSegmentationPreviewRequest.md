# UrlSegmentationPreviewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**rules** | Option<[**Vec<models::UrlSegmentationRule>**](UrlSegmentationRule.md)> |  | [optional]
**dsl_source** | Option<**String**> |  | [optional]
**strip_www** | Option<**bool**> |  | [optional][default to true]
**other_label** | Option<**String**> |  | [optional]
**suggest_unmatched** | Option<**bool**> | When true, generates validated additive AI rule suggestions covering unmatched URLs while keeping existing rules intact. | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


