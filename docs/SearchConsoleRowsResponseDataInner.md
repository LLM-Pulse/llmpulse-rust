# SearchConsoleRowsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | Option<**chrono::NaiveDate**> |  | [optional]
**country** | Option<**String**> |  | [optional]
**device** | Option<**String**> |  | [optional]
**page** | Option<**String**> |  | [optional]
**query** | Option<**String**> |  | [optional]
**search_appearance** | Option<**String**> |  | [optional]
**branded_classification** | Option<**String**> |  | [optional]
**impressions** | Option<**i32**> |  | [optional]
**clicks** | Option<**i32**> |  | [optional]
**ctr** | Option<**f64**> | 0..1 fraction | [optional]
**position** | Option<**f64**> | Impression-weighted average position (null when Google omits position) | [optional]
**property** | Option<**String**> | Present when grouped by property | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


