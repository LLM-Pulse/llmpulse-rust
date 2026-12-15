# FactCheckRun

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**mode** | **Mode** |  (enum: website, fact_sheet) | 
**status** | **Status** |  (enum: pending, processing, completed, failed) | 
**stage** | **Stage** |  (enum: queued, facts, detecting, grouping, verifying, pages, done) | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**window_from** | **chrono::NaiveDate** |  | 
**window_to** | **chrono::NaiveDate** |  | 
**sample_size** | **i32** |  | 
**answers_total** | **i32** |  | 
**answers_checked** | **i32** |  | 
**answers_with_error** | **i32** |  | 
**accuracy** | Option<**f64**> |  | [optional]
**confirmed_count** | **i32** |  | 
**partly_true_count** | **i32** |  | 
**not_error_count** | **i32** |  | 
**started_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**completed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**error_message** | Option<**String**> |  | [optional]
**app_url** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


