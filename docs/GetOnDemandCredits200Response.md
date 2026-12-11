# GetOnDemandCredits200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**unlimited** | **bool** |  | 
**soft_cap_enabled** | **bool** |  | 
**month** | **chrono::NaiveDate** |  | 
**resets_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**allowance** | Option<**i32**> |  | 
**used** | **i32** |  | 
**reserved** | **i32** |  | 
**remaining** | Option<**i32**> |  | 
**overage** | **i32** | Credits reserved past the allowance under a soft cap in this calendar month. | 
**monthly_allowance** | Option<**i32**> | Credits agreed with sales for this calendar month, renewed at resets_at. Null when unlimited. | 
**pack_allowance** | **i32** | Credit-pack credits for the current pack period, prorated when the pack was bought partway through it. 0 outside a paid pack period. | 
**pack_used** | **i32** |  | 
**pack_reserved** | **i32** |  | 
**pack_period_start** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**pack_period_end** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the pack credits of this period end. The next period's credits are granted once its renewal is paid. | 
**models** | [**Vec<models::GetOnDemandCredits200ResponseModelsInner>**](GetOnDemandCredits200ResponseModelsInner.md) |  | 
**request_id** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


