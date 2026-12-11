# CreateOnDemandBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompts** | **Vec<String>** | Non-empty array of prompt strings to execute. | 
**models** | **Vec<Models>** | Non-empty array of AI models to execute for each prompt. (enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview, baidu_wenxin, walmart_sparky) | 
**runs** | Option<**u32**> | Independent executions per prompt and model (1 to 10, default 1). | [optional]
**country_code** | Option<**String**> | 2-letter ISO country code (default US). | [optional]
**language_code** | Option<**String**> | ISO language code (default en). | [optional]
**project_id** | Option<**i32**> | Optional project ID to run brand and competitor mention detection against the project's configured matchers. | [optional]
**location_id** | Option<**i32**> | Optional saved tracking location ID belonging to project_id. | [optional]
**location** | Option<[**models::CreateOnDemandBatchRequestLocation**](CreateOnDemandBatchRequestLocation.md)> |  | [optional]
**brand** | Option<[**models::CreateOnDemandBatchRequestBrand**](CreateOnDemandBatchRequestBrand.md)> |  | [optional]
**competitors** | Option<[**Vec<models::CreateOnDemandBatchRequestCompetitorsInner>**](CreateOnDemandBatchRequestCompetitorsInner.md)> | Optional stateless list of up to 25 competitors for mention matching (REST also accepts plain strings). Cannot be combined with project_id. | [optional]
**webhook_url** | Option<**String**> | Optional public HTTPS URL notified when the batch finishes, signed with the `webhook_secret` returned by this call. | [optional]
**metadata** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Optional custom JSON object echoed back on batch reads and webhooks (max 8 KB). | [optional]
**idempotency_key** | Option<**String**> | Optional idempotency key if not passed in the Idempotency-Key header. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


