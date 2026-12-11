# OnDemandBatchCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**status** | **Status** |  (enum: queued, running, completed, partial, failed, expired) | 
**project_id** | Option<**i32**> |  | 
**models** | **Vec<Models>** |  (enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky) | 
**runs** | **i32** |  | 
**country_code** | **String** |  | 
**language_code** | **String** |  | 
**items_count** | **i32** |  | 
**completed_count** | **i32** |  | 
**failed_count** | **i32** |  | 
**pending_count** | **i32** |  | 
**progress_percent** | **i32** |  | 
**credits_reserved** | **i32** |  | 
**credits_charged** | **i32** |  | 
**credits_refunded** | **i32** |  | 
**credit_month** | **chrono::NaiveDate** |  | 
**metadata** | **std::collections::HashMap<String, serde_json::Value>** |  | 
**webhook_url** | Option<**String**> |  | 
**expires_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**completed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**replayed** | **bool** |  | 
**webhook_secret** | Option<**String**> | Secret that signs the `webhook_url` callback of this batch (`X-LLMPulse-Signature` is `sha256=` plus the hex HMAC-SHA256 of the raw request body with this secret). Returned only by this call; `null` without `webhook_url`. | 
**request_id** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


