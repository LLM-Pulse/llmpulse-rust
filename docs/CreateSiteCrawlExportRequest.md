# CreateSiteCrawlExportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**dataset** | Option<**Dataset**> |  (enum: urls, logs_join, inlinks, issues) | [optional][default to Urls]
**file_format** | Option<**FileFormat**> |  (enum: parquet, csv.gz) | [optional][default to CsvGz]
**filter_groups** | Option<[**Vec<Vec<serde_json::Value>>**](Vec.md)> |  | [optional]
**preset** | Option<**String**> |  | [optional]
**search** | Option<**String**> |  | [optional]
**select** | Option<**Vec<String>**> |  | [optional]
**inline** | Option<**bool**> |  | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


