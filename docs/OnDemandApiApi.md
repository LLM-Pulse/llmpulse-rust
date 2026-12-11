# \OnDemandApiApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_on_demand_batch**](OnDemandApiApi.md#create_on_demand_batch) | **POST** /on_demand/batches | Create an On-Demand batch
[**get_on_demand_batch**](OnDemandApiApi.md#get_on_demand_batch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch
[**get_on_demand_batch_results**](OnDemandApiApi.md#get_on_demand_batch_results) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results
[**get_on_demand_credits**](OnDemandApiApi.md#get_on_demand_credits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog
[**list_on_demand_batches**](OnDemandApiApi.md#list_on_demand_batches) | **GET** /on_demand/batches | List On-Demand batches



## create_on_demand_batch

> models::OnDemandBatchCreated create_on_demand_batch(create_on_demand_batch_request, idempotency_key)
Create an On-Demand batch

Submits a batch of 1 to 1,000 prompt executions (`prompts × models × runs`) across any supported AI models without creating tracked project prompts. Atomically reserves monthly On-Demand credits, dispatches items asynchronously, refunds failed or unanswered items automatically, and notifies an optional `webhook_url` and any project `on_demand_batch.completed` webhook subscriptions upon completion. The `webhook_url` callback is a POST with the `{event, occurred_at, project_id, batch_id, data}` body and the `X-LLMPulse-Event`, `X-LLMPulse-Delivery` and `X-LLMPulse-Signature` headers; verify the signature with the `webhook_secret` returned by this call. A callback that does not answer 2xx is retried up to 5 times. Supply an `Idempotency-Key` header (or `idempotency_key` body field) to safely deduplicate retries; a replay returns `200 OK` with `replayed=true`. Requires a `read_write` account-wide API key, Scale plan or above, and an active On-Demand credit allowance.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_on_demand_batch_request** | [**CreateOnDemandBatchRequest**](CreateOnDemandBatchRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. |  |

### Return type

[**models::OnDemandBatchCreated**](OnDemandBatchCreated.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_on_demand_batch

> models::GetOnDemandBatch200Response get_on_demand_batch(id)
Get an On-Demand batch

Returns the current status, item progress counts, credit accounting (reserved, charged, refunded), metadata, and timestamps of one On-Demand batch. Requires the Scale plan or above and an account-wide API key; not available on white-label portals.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::GetOnDemandBatch200Response**](getOnDemandBatch_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_on_demand_batch_results

> models::GetOnDemandBatchResults200Response get_on_demand_batch_results(id, model, status, page, per_page, output)
Get On-Demand batch results

Returns paginated item-level results for one On-Demand batch, including raw AI answers, cited URLs, query fan-outs, shopping products, local businesses, ads, optional brand/competitor mention analysis, and per-item credit settlement state. Supports `output=flat` and `output=csv`. Requires the Scale plan or above and an account-wide API key; not available on white-label portals.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**model** | Option<**String**> | Filter results to one AI model. |  |
**status** | Option<**String**> | Filter results by item execution status. |  |
**page** | Option<**i32**> |  |  |
**per_page** | Option<**i32**> | Max 100 (default 50). |  |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::GetOnDemandBatchResults200Response**](getOnDemandBatchResults_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_on_demand_credits

> models::GetOnDemandCredits200Response get_on_demand_credits()
Get On-Demand credit balance and model catalog

Returns the account's On-Demand API credit balance (enabled status, allowance, used, reserved, remaining, overage and soft-cap flag) together with the full catalog of supported AI models and their credit multipliers (1x core, 2x commerce, 4x premium). Credits come from two sources, and the totals add both. Credit-pack credits belong to the current billing period of the pack subscription (`pack_period_start` to `pack_period_end`, one month at a time for a yearly pack). A pack bought partway through a period gets the share of the period left. Credits agreed with sales (`monthly_allowance`) renew every calendar month (`month`, `resets_at`). New batches use pack credits first. Requires the Scale plan or above and an account-wide API key; not available on white-label portals.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetOnDemandCredits200Response**](getOnDemandCredits_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_on_demand_batches

> models::ListOnDemandBatches200Response list_on_demand_batches(status, project_id, page, per_page, output)
List On-Demand batches

Lists the account's On-Demand API batches newest first, with status, progress counts, reserved/charged/refunded credits, and timestamps. Supports `output=flat` and `output=csv`. Requires the Scale plan or above and an account-wide API key; not available on white-label portals.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> | Filter by batch status. |  |
**project_id** | Option<**i32**> | Filter batches linked to this project ID. |  |
**page** | Option<**i32**> |  |  |
**per_page** | Option<**i32**> | Max 100 (default 20). |  |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::ListOnDemandBatches200Response**](listOnDemandBatches_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

