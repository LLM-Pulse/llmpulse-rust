# QuerySearchConsoleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**property** | Option<**String**> | Optional single Search Console property id from GET /search_console/properties (omit for primary). | [optional]
**query** | Option<**serde_json::Value**> | Google Search Analytics API v1 searchAnalytics.query JSON body (see GET /search_console/schema). Deliberately untyped so generated clients accept native camelCase objects. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


