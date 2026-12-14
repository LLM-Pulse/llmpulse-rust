# CustomReportWidget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** |  | 
**label** | **String** |  | 
**kind** | **Kind** |  (enum: kpi_grid, timeseries, donut, bar, table) | 
**width** | **Width** |  (enum: half, full) | 
**available** | **bool** | false when the widget's data source (web analytics, agent analytics, owned media) is not connected | 
**data** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Shaped by kind. timeseries: series [{ name, color, points [{ date, value }] }]. donut: slices [{ name, value, color }]. bar: bars [{ label, value, color }]. kpi_grid: values and changes (null unless the report compares with the previous period); performance_kpis values hold responses, weighted_visibility, citation_rate, avg_mention_position, top_1_mention_rate and top_3_mention_rate. table: rows, one object per row; the monthly_breakdown widget has one row per calendar month of the window with month, from, to, partial (a month the window cuts), responses, mentions, visibility, weighted_visibility, sov_share, citations, citation_rate, avg_mention_position, top_1_mention_rate and top_3_mention_rate. top_1_mention_rate and top_3_mention_rate are the percentage of answers to non-brand prompts that name the brand before any other tracked brand (the project and its competitors), or among the first three tracked brands, and null when the window holds no such answer. Null when the widget is not available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


