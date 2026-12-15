# FactCheckSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** |  | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**run** | Option<[**models::FactCheckRun**](FactCheckRun.md)> |  | [optional]
**in_flight_run** | Option<[**models::FactCheckRun**](FactCheckRun.md)> |  | [optional]
**quota** | Option<[**models::FactCheckQuota**](FactCheckQuota.md)> |  | [optional]
**model** | Option<**String**> |  | [optional]
**facts_status** | Option<**String**> |  | [optional]
**facts_refreshed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**answers_checked** | **i32** |  | 
**answers_with_error** | Option<**i32**> |  | [optional]
**accuracy** | Option<**f64**> |  | 
**findings** | [**models::FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**pages_stating_errors** | Option<**i32**> |  | [optional]
**diff** | Option<[**models::FactCheckDiffSummary**](FactCheckDiffSummary.md)> |  | [optional]
**app_url** | Option<**String**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


