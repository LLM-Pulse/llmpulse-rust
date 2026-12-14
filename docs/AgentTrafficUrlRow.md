# AgentTrafficUrlRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | Option<**String**> |  | [optional]
**path** | Option<**String**> |  | [optional]
**day** | Option<**chrono::NaiveDate**> |  | [optional]
**segment** | Option<**String**> |  | [optional]
**segment_name** | Option<**String**> |  | [optional]
**requests** | Option<**i32**> |  | [optional]
**bytes** | Option<**i32**> |  | [optional]
**status_2xx** | Option<**i32**> |  | [optional]
**status_3xx** | Option<**i32**> |  | [optional]
**status_4xx** | Option<**i32**> |  | [optional]
**status_5xx** | Option<**i32**> |  | [optional]
**errors** | Option<**i32**> |  | [optional]
**first_seen** | Option<**chrono::NaiveDate**> |  | [optional]
**last_seen** | Option<**chrono::NaiveDate**> |  | [optional]
**avg_ttfb_ms** | Option<**i32**> |  | [optional]
**verified_requests** | Option<**i32**> |  | [optional]
**active_page** | Option<**bool**> |  | [optional]
**bots** | Option<[**Vec<models::AgentTrafficUrlBotCount>**](AgentTrafficUrlBotCount.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


