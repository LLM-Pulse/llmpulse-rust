# AgentTrafficExportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**i32**> |  | [optional]
**export_id** | Option<**String**> |  | [optional]
**project_id** | Option<**i32**> |  | [optional]
**dataset** | Option<**String**> |  | [optional]
**format** | Option<**String**> |  | [optional]
**status** | Option<**Status**> |  (enum: pending, processing, completed, failed) | [optional]
**rows_exported** | Option<**i32**> |  | [optional]
**file_bytes** | Option<**i32**> |  | [optional]
**download_url** | Option<**String**> |  | [optional]
**expires_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**error_message** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


