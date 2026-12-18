# AgentTrafficReferralsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**tier** | Option<**Tier**> |  (enum: self_serve, enterprise) | [optional]
**clamped** | Option<**bool**> |  | [optional]
**totals** | Option<[**models::AgentTrafficReferralsResponseTotals**](AgentTrafficReferralsResponseTotals.md)> |  | [optional]
**data** | Option<[**Vec<models::AgentTrafficReferralOperator>**](AgentTrafficReferralOperator.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


