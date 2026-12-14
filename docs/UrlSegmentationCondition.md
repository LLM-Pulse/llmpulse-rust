# UrlSegmentationCondition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **Field** |  (enum: path, host, query, url, ext, depth) | 
**op** | **Op** |  (enum: equals, not_equals, starts_with, not_starts_with, ends_with, not_ends_with, contains, not_contains, regex, not_regex, gt, gte, lt, lte) | 
**value** | Option<**serde_json::Value**> | String literal/regex pattern, or non-negative integer when field is depth. Deliberately untyped so generated clients accept either shape. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


