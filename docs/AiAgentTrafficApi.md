# \AiAgentTrafficApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_agent_traffic_export**](AiAgentTrafficApi.md#create_agent_traffic_export) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above)
[**create_url_segmentation**](AiAgentTrafficApi.md#create_url_segmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above)
[**delete_url_segmentation**](AiAgentTrafficApi.md#delete_url_segmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above)
[**get_agent_traffic**](AiAgentTrafficApi.md#get_agent_traffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above)
[**get_agent_traffic_diagnostics**](AiAgentTrafficApi.md#get_agent_traffic_diagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics & waste audit (Scale plan or above)
[**get_agent_traffic_export**](AiAgentTrafficApi.md#get_agent_traffic_export) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status & download URL (Scale plan or above)
[**get_agent_traffic_referrals**](AiAgentTrafficApi.md#get_agent_traffic_referrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)
[**get_agent_traffic_segments**](AiAgentTrafficApi.md#get_agent_traffic_segments) | **GET** /agent_traffic/segments | Segmented AI bot & crawler traffic (Scale plan or above)
[**get_ai_traffic**](AiAgentTrafficApi.md#get_ai_traffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above)
[**get_web_analytics_schema**](AiAgentTrafficApi.md#get_web_analytics_schema) | **GET** /web_analytics/schema | Web analytics query format (Growth+)
[**list_agent_bots**](AiAgentTrafficApi.md#list_agent_bots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above)
[**list_agent_traffic_urls**](AiAgentTrafficApi.md#list_agent_traffic_urls) | **GET** /agent_traffic/urls | Per-URL AI bot & crawler traffic (Scale plan or above)
[**list_url_segmentations**](AiAgentTrafficApi.md#list_url_segmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above)
[**preview_url_segmentation**](AiAgentTrafficApi.md#preview_url_segmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above)
[**query_web_analytics**](AiAgentTrafficApi.md#query_web_analytics) | **POST** /web_analytics/query | Live web analytics query (Growth+)
[**update_url_segmentation**](AiAgentTrafficApi.md#update_url_segmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above)



## create_agent_traffic_export

> models::AgentTrafficExportResponse create_agent_traffic_export(agent_traffic_export_create_request)
Create an Agent Analytics bulk export (Scale plan or above)

Creates an Agent Analytics bulk export in EU R2 storage (csv.gz, csv, or Enterprise-only parquet) across 6 datasets (per_url, bots_summary, segments_breakdown, crawl_x_logs, diagnostics_waste, referrals_ratio). Self-Serve accounts export up to 14 days and Googlebot + OAI-SearchBot in csv.gz/csv; Enterprise unlocks all 47 bots, 180 days, parquet, and crawl_x_logs. Requires a read_write API key and the Scale plan or above.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agent_traffic_export_create_request** | [**AgentTrafficExportCreateRequest**](AgentTrafficExportCreateRequest.md) |  | [required] |

### Return type

[**models::AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_url_segmentation

> models::UrlSegmentationMutationResponse create_url_segmentation(url_segmentation_create_request)
Create a Shared URL Segmentation (Scale plan or above)

Creates a Shared URL Segmentation dimension for a project from either structured rules or Segment Language DSL (dsl_source). Self-Serve plans (Scale through Partner++) support 1 dimension with up to 20 rules; Enterprise supports up to 10 dimensions with 50 rules each. Exceeding the dimension cap returns 422 ERR_LIMIT_REACHED. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**url_segmentation_create_request** | [**UrlSegmentationCreateRequest**](UrlSegmentationCreateRequest.md) |  | [required] |

### Return type

[**models::UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_url_segmentation

> models::UrlSegmentationDeleteResponse delete_url_segmentation(project_id, id)
Delete a Shared URL Segmentation (Scale plan or above)

Deletes a Shared URL Segmentation dimension and its rules irreversibly. Underlying bot logs are not affected. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**id** | **i32** | Dimension ID | [required] |

### Return type

[**models::UrlSegmentationDeleteResponse**](UrlSegmentationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_traffic

> models::AgentTrafficResponse get_agent_traffic(project_id, range, from, to, bot, company, group_by, granularity)
AI bot crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic hitting the project's origin server (Googlebot, OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, etc.). Sourced from Cloudflare, Bunny CDN, log drains, S3/CloudFront, EU R2 Dropzone, or log uploads. Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. Self-Serve plans (Scale through Partner++) return Googlebot and OAI-SearchBot over the last 14 days, while Enterprise unlocks all 47 bots and up to 180 days. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**bot** | Option<**String**> | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot) |  |
**company** | Option<**String**> | Filter by company (e.g. openai, anthropic, google) |  |
**group_by** | Option<**String**> |  |  |[default to bot]
**granularity** | Option<**String**> |  |  |

### Return type

[**models::AgentTrafficResponse**](AgentTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_traffic_diagnostics

> models::AgentTrafficDiagnosticsResponse get_agent_traffic_diagnostics(project_id, range, from, to, bot, bot_category, host, dimension, segment, verified_only, granularity)
Agent crawl diagnostics & waste audit (Scale plan or above)

Crawl health diagnostics for AI bots and search crawlers: waste scorecard (2xx/3xx/4xx/5xx), exact HTTP status codes, bot verification breakdown (RFC 9421, IP CIDR, edge, unverified), TTFB latency histogram, content-type buckets, cache statuses, HTTP methods, and slowest URLs. Requires the Scale plan or above and a connected or imported agent traffic source.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**bot** | Option<**String**> | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot). |  |
**bot_category** | Option<**String**> | Filter by bot intent category. |  |
**host** | Option<**String**> | Filter by exact host. |  |
**dimension** | Option<**String**> | Optional Shared URL segmentation dimension slug. |  |
**segment** | Option<**String**> | Optional segment slug filter within the dimension. |  |
**verified_only** | Option<**bool**> | Only include requests verified as authentic crawlers. |  |[default to false]
**granularity** | Option<**String**> |  |  |

### Return type

[**models::AgentTrafficDiagnosticsResponse**](AgentTrafficDiagnosticsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_traffic_export

> models::AgentTrafficExportResponse get_agent_traffic_export(project_id, export_id)
Get an Agent Analytics export status & download URL (Scale plan or above)

Returns the status, row count, file size, expiry, and a fresh presigned download URL for a completed Agent Analytics export. Requires the Scale plan or above.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**export_id** | **String** | Export public_id (e.g. aae_...). | [required] |

### Return type

[**models::AgentTrafficExportResponse**](AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_traffic_referrals

> models::AgentTrafficReferralsResponse get_agent_traffic_referrals(project_id, range, from, to, dimension, segment, output)
Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)

Compares AI bot crawl volume against human referral visits by operator (OpenAI, Anthropic, Perplexity, Google, Bing), combining server-log human referrers and connected GA4 AI referral sessions. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**dimension** | Option<**String**> | Optional Shared URL segmentation dimension slug. |  |
**segment** | Option<**String**> | Optional segment slug filter within the dimension. |  |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::AgentTrafficReferralsResponse**](AgentTrafficReferralsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_traffic_segments

> models::AgentTrafficSegmentsResponse get_agent_traffic_segments(project_id, range, from, to, dimension, bot, company, host, path, path_match, status, verified_only, active_pages_only, output)
Segmented AI bot & crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic grouped by a project's Shared URL Segmentation dimension. Returns requests, unique URL count, 4xx/5xx errors, bytes, average TTFB, and traffic/URL shares per segment (including __other__). When the project has no shared dimension configured, dimension is null and data is empty. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**dimension** | Option<**String**> | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension). |  |
**bot** | Option<**String**> | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). |  |
**company** | Option<**String**> | Filter by bot company (e.g. openai, anthropic, google, perplexity). |  |
**host** | Option<**String**> | Filter by exact host. |  |
**path** | Option<**String**> | Filter by URL path (substring match by default; exact match when path_match=exact). |  |
**path_match** | Option<**String**> | How to match the path filter. |  |[default to contains]
**status** | Option<**String**> | Filter to URLs with hits in a specific HTTP status class. |  |
**verified_only** | Option<**bool**> | Restrict to requests verified as authentic crawlers. |  |[default to false]
**active_pages_only** | Option<**bool**> | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). |  |[default to false]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::AgentTrafficSegmentsResponse**](AgentTrafficSegmentsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_ai_traffic

> models::AiTrafficResponse get_ai_traffic(project_id, range, from, to, source, granularity)
AI referral traffic (Scale plan or above)

AI referral traffic for a project: human visits arriving from AI assistants (ChatGPT, Perplexity, Gemini, Claude, etc.), measured from the connected web analytics provider (Google Analytics 4, Adobe Analytics, PostHog, Plausible, Matomo or Piano). Sessions with a paid medium (such as cpc) are left out on Google Analytics 4 and Piano, the providers that report one. Returns per-source users, sessions and conversions with totals and a conversion rate. Requires a connected provider and the Scale plan; otherwise returns ERR_AI_TRAFFIC_NOT_CONNECTED or ERR_PLAN_REQUIRED. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**source** | Option<**String**> | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude) |  |
**granularity** | Option<**String**> |  |  |

### Return type

[**models::AiTrafficResponse**](AiTrafficResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_web_analytics_schema

> models::WebAnalyticsSchemaResponse get_web_analytics_schema(project_id)
Web analytics query format (Growth+)

How to query the web analytics provider connected to the project, live: the provider, the property every query runs on, the native query format it accepts, the allowed top-level fields, the rules the bridge enforces (the connected property is always used, only reads run, row limits), a worked example and, where the provider offers it, its live field list. Cached for an hour. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |

### Return type

[**models::WebAnalyticsSchemaResponse**](WebAnalyticsSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agent_bots

> models::AgentBotsResponse list_agent_bots(project_id, output)
AI bot catalog (Scale plan or above)

Static catalog of AI bots and search crawlers that Agent Analytics identifies. Useful for rendering filter UIs that mirror our internal classification (slug, display name, company, category, Cloudflare verified-bot mapping, description). Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. The equivalent MCP tool list_agent_bots is available on the Scale plan or above.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked. | [required] |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::AgentBotsResponse**](AgentBotsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agent_traffic_urls

> models::AgentTrafficUrlsResponse list_agent_traffic_urls(project_id, range, from, to, view, bot, company, host, path, path_match, status, dimension, segment, verified_only, active_pages_only, sort, sort_dir, page, per_page, output)
Per-URL AI bot & crawler traffic (Scale plan or above)

Paginated per-URL AI bot and search crawler traffic hitting the project's origin server. Returns requests, HTTP status breakdown (2xx/3xx/4xx/5xx and errors), bytes, average TTFB, verified request count, active-page flag, per-bot counts, and matched URL segment. Filter by bot, company, host, path, HTTP status class, URL segmentation dimension/segment, verified crawlers, or active pages; view aggregated (per host+path) or by_day (per day+host+path). Supports output=flat and output=csv. Requires the Scale plan or above (Self-Serve: Googlebot and OAI-SearchBot over the last 14 days; Enterprise: all 47 bots over up to 180 days). Projects with no connected or imported agent traffic source receive ERR_AGENT_TRAFFIC_NOT_CONNECTED (404).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**i32**> | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. |  |
**from** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. |  |
**view** | Option<**String**> | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path). |  |[default to aggregated]
**bot** | Option<**String**> | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). |  |
**company** | Option<**String**> | Filter by bot company (e.g. openai, anthropic, google, perplexity). |  |
**host** | Option<**String**> | Filter by exact host (e.g. www.example.com). |  |
**path** | Option<**String**> | Filter by URL path (substring match by default; exact match when path_match=exact). |  |
**path_match** | Option<**String**> | How to match the path filter. |  |[default to contains]
**status** | Option<**String**> | Filter to URLs with hits in a specific HTTP status class. |  |
**dimension** | Option<**String**> | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension; pass none to disable). |  |
**segment** | Option<**String**> | Filter to a single segment slug within the active dimension (including __other__). |  |
**verified_only** | Option<**bool**> | Restrict to requests verified as authentic crawlers. |  |[default to false]
**active_pages_only** | Option<**bool**> | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). |  |[default to false]
**sort** | Option<**String**> | Sort field (default requests for aggregated, day for by_day; day is valid only when view=by_day). |  |
**sort_dir** | Option<**String**> | Sort direction. |  |[default to desc]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::AgentTrafficUrlsResponse**](AgentTrafficUrlsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_url_segmentations

> models::UrlSegmentationsListResponse list_url_segmentations(project_id, output)
List Shared URL Segmentations (Scale plan or above)

Lists the Shared URL Segmentation dimensions configured for a project, with their structured rules, Segment Language DSL source, version, rule counts, and account dimension/rule limits. Supports output=flat and output=csv. Requires the Scale plan or above; team members need Project Settings read permission.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::UrlSegmentationsListResponse**](UrlSegmentationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## preview_url_segmentation

> models::UrlSegmentationPreviewResponse preview_url_segmentation(url_segmentation_preview_request)
Preview Shared URL Segmentation rules (Scale plan or above)

Evaluates candidate Shared URL Segmentation rules or Segment Language DSL (dsl_source) against real project URLs (up to 50,000 log URLs or owned cited URLs) without saving. Returns per-segment URL and request coverage, sample matched URLs, and top unmatched URLs. Pass suggest_unmatched=true to receive validated additive AI rule suggestions (new_rule or extend_rule) covering unmatched URLs while keeping existing rules intact (requires an active spendable account, Project Settings update permission for team members, and is unavailable on client portals). Read-only POST: works with read-only API keys. Requires the Scale plan or above and Project Settings read permission for team members.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**url_segmentation_preview_request** | [**UrlSegmentationPreviewRequest**](UrlSegmentationPreviewRequest.md) |  | [required] |

### Return type

[**models::UrlSegmentationPreviewResponse**](UrlSegmentationPreviewResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## query_web_analytics

> models::WebAnalyticsQueryResponse query_web_analytics(query_web_analytics_request)
Live web analytics query (Growth+)

Runs a read-only query, written in the connected provider's native format, against the project's property and returns columns and rows: a GA4 Data API runReport body, an Adobe Analytics or Customer Journey Analytics report request, Matomo Reporting API parameters (get methods only), PostHog HogQL, a Plausible Stats API v2 query or a Piano getData body. The connected property, site, report suite or project is always used and any property field in the query is ignored. Rows default to 100 and are capped at 5,000. Identical queries are answered from a 10-minute cache (cached: true). A query the provider rejects returns ERR_WEB_ANALYTICS_INVALID_QUERY (422) with the provider's own validation message. Each uncached query spends the customer's provider API quota. A read: no writable key is needed. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**query_web_analytics_request** | [**QueryWebAnalyticsRequest**](QueryWebAnalyticsRequest.md) |  | [required] |

### Return type

[**models::WebAnalyticsQueryResponse**](WebAnalyticsQueryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_url_segmentation

> models::UrlSegmentationMutationResponse update_url_segmentation(id, url_segmentation_update_request)
Update a Shared URL Segmentation (Scale plan or above)

Updates a Shared URL Segmentation dimension's name, strip_www, other_label, and/or rules (or dsl_source). Changing the rules automatically increments the dimension version. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Dimension ID | [required] |
**url_segmentation_update_request** | [**UrlSegmentationUpdateRequest**](UrlSegmentationUpdateRequest.md) |  | [required] |

### Return type

[**models::UrlSegmentationMutationResponse**](UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

