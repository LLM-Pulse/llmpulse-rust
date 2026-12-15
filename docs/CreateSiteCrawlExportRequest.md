# CreateSiteCrawlExportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**dataset** | Option<**Dataset**> |  (enum: urls, logs_join, inlinks, issues, hreflang) | [optional][default to Urls]
**file_format** | Option<**FileFormat**> |  (enum: parquet, csv.gz) | [optional][default to CsvGz]
**filter_groups** | Option<[**Vec<Vec<serde_json::Value>>**](Vec.md)> |  | [optional]
**preset** | Option<**Preset**> |  (enum: ai_blocked, ai_training_blocked, crawl_waste, non_indexable, indexable, js_parity_gaps, broken_4xx_5xx, redirect_chains, duplicate_titles, duplicate_content, thin_content, robots_blocked, slow_pages, orphans, orphans_in_logs, ai_cited, high_value_deep) | [optional]
**issue_code** | Option<**String**> |  | [optional]
**search** | Option<**String**> |  | [optional]
**dimension_id** | Option<**i32**> |  | [optional]
**segment** | Option<**String**> |  | [optional]
**select** | Option<**Vec<String>**> |  | [optional]
**include_extractions** | Option<**bool**> |  | [optional][default to false]
**inline** | Option<**bool**> |  | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


