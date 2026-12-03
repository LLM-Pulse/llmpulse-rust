# FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** | Pass it as fact_sheet_id to the other Fact Check endpoints | 
**name** | **String** |  | 
**period** | Option<**String**> | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional]
**status** | **Status** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results (enum: draft, active, archived) | 
**checks_from** | **chrono::NaiveDate** | It checks answers from this day | 
**checks_until** | Option<**chrono::NaiveDate**> | The last day it checks answers, or null to check until another fact sheet replaces it | [optional]
**collection** | Option<[**models::FactCheckSheetCollection**](FactCheckSheetCollection.md)> |  | [optional]
**facts** | **i32** | Accepted facts it checks answers against | 
**answers_checked** | **i32** | Answers it checked to date | 
**errors** | **i32** | Its confirmed errors | 
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**app_url** | Option<**String**> | The fact sheet's results in the app | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


