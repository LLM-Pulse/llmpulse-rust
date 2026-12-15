# CompetitorContentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**page** | **i32** |  | 
**per_page** | **i32** |  | 
**total** | **i32** | Rows matching the filters across every page | 
**request_id** | **String** |  | 
**from** | **chrono::NaiveDate** |  | 
**to** | **chrono::NaiveDate** |  | 
**competitor_id** | Option<**i32**> |  | 
**cited** | Option<**bool**> |  | 
**kpis** | [**models::CompetitorContentKpis**](CompetitorContentKpis.md) |  | 
**competitors** | [**Vec<models::CompetitorContentSiteStatus>**](CompetitorContentSiteStatus.md) |  | 
**total_pages** | **i32** |  | 
**data** | [**Vec<models::CompetitorContentPage>**](CompetitorContentPage.md) |  | 
**app_url** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


