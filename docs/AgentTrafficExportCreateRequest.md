# AgentTrafficExportCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**dataset** | Option<**Dataset**> |  (enum: per_url, bots_summary, segments_breakdown, crawl_x_logs, diagnostics_waste, referrals_ratio) | [optional][default to PerUrl]
**file_format** | Option<**FileFormat**> |  (enum: csv.gz, csv, parquet) | [optional][default to CsvGz]
**range** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**bot** | Option<**String**> |  | [optional]
**company** | Option<**String**> |  | [optional]
**bot_category** | Option<**BotCategory**> |  (enum: ai_crawler, ai_assistant, ai_search, reference) | [optional]
**host** | Option<**String**> |  | [optional]
**status** | Option<**Status**> |  (enum: 2xx, 3xx, 4xx, 5xx) | [optional]
**verified_only** | Option<**bool**> |  | [optional][default to false]
**active_pages_only** | Option<**bool**> |  | [optional][default to false]
**path** | Option<**String**> |  | [optional]
**path_match** | Option<**PathMatch**> |  (enum: contains, exact) | [optional][default to Contains]
**dimension** | Option<**String**> |  | [optional]
**segment** | Option<**String**> |  | [optional]
**inline** | Option<**bool**> |  | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


