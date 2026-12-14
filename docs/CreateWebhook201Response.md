# CreateWebhook201Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**i32**> |  | [optional]
**project_id** | Option<**i32**> |  | [optional]
**event_type** | Option<**EventType**> |  (enum: mention.created, competitor_mention.created, citation.created, prompt_execution.completed, sentiment.negative_detected, recommendation.completed, intelligence_task.completed, intelligence_task.updated, geo_audit_run.completed, geo_audit_alert.triggered, tracking_run.completed, on_demand_batch.completed, site_crawl.completed, site_crawl.failed, site_crawl.regression_detected) | [optional]
**target_url** | Option<**String**> |  | [optional]
**disabled** | Option<**bool**> | True when the subscription receives no more events, including when the API key that created it was revoked or expired, the OAuth connection that created it was revoked, or that API key is limited to some projects and no longer covers the subscription's project. Creating it again with the same project, event and URL replaces it with a new subscription and secret. | [optional]
**failure_count** | Option<**i32**> |  | [optional]
**last_delivered_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**secret** | Option<**String**> | HMAC signing secret (whsec_...). Returned when the subscription is created, and on a re-post only to the API key or OAuth connection that created it; absent for any other credential. | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


