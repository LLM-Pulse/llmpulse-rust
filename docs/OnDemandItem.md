# OnDemandItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**batch_id** | **i32** |  | 
**prompt_index** | **i32** |  | 
**run_index** | **i32** |  | 
**prompt** | **String** |  | 
**model** | **Model** |  (enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky) | 
**country_code** | **String** |  | 
**language_code** | **String** |  | 
**status** | **Status** |  (enum: pending, submitted, completed, failed, no_result) | 
**credits_cost** | **i32** |  | 
**credit_state** | **CreditState** |  (enum: reserved, charged, refunded) | 
**raw_response** | Option<**String**> |  | 
**citations** | **Vec<std::collections::HashMap<String, serde_json::Value>>** |  | 
**fan_out_queries** | **Vec<String>** |  | 
**shopping_products** | **Vec<std::collections::HashMap<String, serde_json::Value>>** |  | 
**local_businesses** | **Vec<std::collections::HashMap<String, serde_json::Value>>** |  | 
**ads** | **Vec<std::collections::HashMap<String, serde_json::Value>>** |  | 
**mentions** | Option<**std::collections::HashMap<String, serde_json::Value>**> |  | 
**error_code** | Option<**String**> |  | 
**duration** | Option<**f64**> |  | 
**executed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


