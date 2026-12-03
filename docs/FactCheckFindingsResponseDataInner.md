# FactCheckFindingsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**title** | **String** | What the AI answers say | 
**truth** | Option<**String**> | What is true, from the brand's facts | [optional]
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**severity** | **Severity** |  (enum: high, medium, low) | 
**status** | **Status** |  (enum: confirmed, partly_true, not_error) | 
**fixed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When someone marked the source of the error fixed | [optional]
**answers** | **i32** | Answers in the window that repeat it | 
**share** | **f64** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**last_seen_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | The latest answer in the window that repeats it | [optional]
**own_site** | Option<**bool**> | A page of the brand's own site states it, so the fix is on that site | [optional]
**fact_id** | Option<**i32**> | The fact it contradicts (GET /fact_check/facts) | [optional]
**app_url** | Option<**String**> | The finding's page in the app | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


