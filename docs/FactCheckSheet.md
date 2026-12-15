# FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**name** | **String** |  | 
**period** | Option<**String**> |  | [optional]
**status** | **Status** |  (enum: draft, active, archived) | 
**checks_from** | **chrono::NaiveDate** |  | 
**checks_until** | Option<**chrono::NaiveDate**> |  | [optional]
**collection** | Option<[**models::FactCheckSheetCollection**](FactCheckSheetCollection.md)> |  | [optional]
**facts** | **i32** |  | 
**runs** | **i32** | Completed Fact Check runs using this sheet | 
**answers_checked** | **i32** | Answers checked in its latest completed run | 
**errors** | **i32** | Confirmed errors in its latest completed run | 
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**app_url** | Option<**String**> | The fact sheet's page in the app | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


