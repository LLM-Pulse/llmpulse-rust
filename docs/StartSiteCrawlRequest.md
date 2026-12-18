# StartSiteCrawlRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**start_url** | Option<**String**> |  | [optional]
**mode** | Option<**Mode**> |  (enum: standard, list, sitemap_only) | [optional]
**render_mode** | Option<**RenderMode**> |  (enum: off, smart, full) | [optional]
**max_rendered_urls** | Option<**u32**> |  | [optional]
**max_urls** | Option<**u32**> |  | [optional]
**max_depth** | Option<**u32**> |  | [optional]
**max_rps** | Option<**f64**> |  | [optional]
**adaptive_speed** | Option<**bool**> |  | [optional]
**respect_robots_txt** | Option<**bool**> |  | [optional]
**capture_html_archive** | Option<**bool**> |  | [optional]
**user_agent** | Option<**String**> |  | [optional]
**virtual_robots_txt** | Option<**String**> |  | [optional]
**seed_urls** | Option<**Vec<String>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


