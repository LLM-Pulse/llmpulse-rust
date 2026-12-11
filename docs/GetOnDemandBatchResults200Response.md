# GetOnDemandBatchResults200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_id** | **i32** |  | 
**batch_status** | **BatchStatus** |  (enum: queued, running, completed, partial, failed, expired) | 
**page** | **i32** |  | 
**per_page** | **i32** |  | 
**total** | **i32** |  | 
**data** | [**Vec<models::OnDemandItem>**](OnDemandItem.md) |  | 
**request_id** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


