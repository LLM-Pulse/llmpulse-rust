# AgentTrafficDiagnosticsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**tier** | Option<**Tier**> |  (enum: self_serve, enterprise) | [optional]
**clamped** | Option<**bool**> |  | [optional]
**waste_scorecard** | Option<[**models::AgentTrafficDiagnosticsResponseWasteScorecard**](AgentTrafficDiagnosticsResponseWasteScorecard.md)> |  | [optional]
**status_codes** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseStatusCodesInner>**](AgentTrafficDiagnosticsResponseStatusCodesInner.md)> |  | [optional]
**verification_methods** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseVerificationMethodsInner>**](AgentTrafficDiagnosticsResponseVerificationMethodsInner.md)> |  | [optional]
**ttfb_distribution** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseTtfbDistributionInner>**](AgentTrafficDiagnosticsResponseTtfbDistributionInner.md)> |  | [optional]
**content_types** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseContentTypesInner>**](AgentTrafficDiagnosticsResponseContentTypesInner.md)> |  | [optional]
**cache_statuses** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseCacheStatusesInner>**](AgentTrafficDiagnosticsResponseCacheStatusesInner.md)> |  | [optional]
**http_methods** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseHttpMethodsInner>**](AgentTrafficDiagnosticsResponseHttpMethodsInner.md)> |  | [optional]
**top_slow_urls** | Option<[**Vec<models::AgentTrafficDiagnosticsResponseTopSlowUrlsInner>**](AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


