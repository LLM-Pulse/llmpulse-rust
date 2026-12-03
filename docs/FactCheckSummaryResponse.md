# FactCheckSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**enabled** | **bool** | Fact Check is on for the project. When false every count is zero. | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**from** | **chrono::NaiveDate** |  | 
**to** | **chrono::NaiveDate** |  | 
**model** | Option<**String**> | The AI model the counts are narrowed to, or null for all | [optional]
**facts_status** | Option<**String**> | The read of the brand's site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet | [optional]
**facts_refreshed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**first_results_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the first check against the website finished. Null until then, and for a fact sheet. | [optional]
**first_check** | Option<[**models::FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md)> |  | [optional]
**answers_checked** | **i32** | Answers checked in the window | 
**answers_with_error** | Option<**i32**> | Checked answers holding at least one confirmed error | [optional]
**accuracy** | Option<**f64**> | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. | 
**answers_waiting** | Option<**i32**> | Answers queued for a check, project-wide | [optional]
**findings_verifying** | Option<**i32**> | Findings waiting for the second pass against the live site, project-wide | [optional]
**findings** | [**models::FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**pages_stating_errors** | Option<**i32**> | Cited pages that state a confirmed error seen in the window | [optional]
**granularity** | Option<**String**> | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off | [optional]
**accuracy_series** | [**Vec<models::FactCheckSeriesPoint>**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers | 
**app_url** | Option<**String**> | The Fact Check page in the app | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


