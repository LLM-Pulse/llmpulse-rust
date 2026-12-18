# \SiteCrawlerApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**compare_site_crawls**](SiteCrawlerApi.md#compare_site_crawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs
[**control_site_crawl**](SiteCrawlerApi.md#control_site_crawl) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run
[**create_site_crawl_export**](SiteCrawlerApi.md#create_site_crawl_export) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export
[**create_site_crawl_extraction**](SiteCrawlerApi.md#create_site_crawl_extraction) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction
[**delete_site_crawl_extraction**](SiteCrawlerApi.md#delete_site_crawl_extraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction
[**get_site_crawl**](SiteCrawlerApi.md#get_site_crawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary
[**get_site_crawl_export**](SiteCrawlerApi.md#get_site_crawl_export) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status & download URL
[**get_site_crawl_inlinks**](SiteCrawlerApi.md#get_site_crawl_inlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL
[**get_site_crawl_issues**](SiteCrawlerApi.md#get_site_crawl_issues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff)
[**get_site_crawl_live_telemetry**](SiteCrawlerApi.md#get_site_crawl_live_telemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry
[**get_site_crawl_logs_join**](SiteCrawlerApi.md#get_site_crawl_logs_join) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report
[**get_site_crawl_page_content**](SiteCrawlerApi.md#get_site_crawl_page_content) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff)
[**get_site_crawl_segments**](SiteCrawlerApi.md#get_site_crawl_segments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment
[**get_site_crawl_structure**](SiteCrawlerApi.md#get_site_crawl_structure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report
[**inspect_site_crawl_url**](SiteCrawlerApi.md#inspect_site_crawl_url) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier)
[**list_site_crawl_extractions**](SiteCrawlerApi.md#list_site_crawl_extractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions
[**list_site_crawls**](SiteCrawlerApi.md#list_site_crawls) | **GET** /site_crawls | List Site Crawler runs
[**query_site_crawl_urls**](SiteCrawlerApi.md#query_site_crawl_urls) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs
[**run_site_crawl_extractions**](SiteCrawlerApi.md#run_site_crawl_extractions) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive
[**start_site_crawl**](SiteCrawlerApi.md#start_site_crawl) | **POST** /site_crawls | Start a Site Crawler run



## compare_site_crawls

> models::CompareSiteCrawls200Response compare_site_crawls(id, project_id, base_run_id, sample_limit)
Compare two Site Crawler runs

Compares a crawl run against `base_run_id` (defaults to `previous`), returning executive deltas, robots.txt diff and sample URL transitions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**base_run_id** | Option<**String**> |  |  |[default to previous]
**sample_limit** | Option<**u32**> |  |  |[default to 25]

### Return type

[**models::CompareSiteCrawls200Response**](compareSiteCrawls_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## control_site_crawl

> models::ControlSiteCrawl200Response control_site_crawl(id, control_site_crawl_request)
Control an active Site Crawler run

Sends a live control command (`pause`, `resume`, `cancel`, or `speed`) to an active crawl run.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**control_site_crawl_request** | [**ControlSiteCrawlRequest**](ControlSiteCrawlRequest.md) |  | [required] |

### Return type

[**models::ControlSiteCrawl200Response**](controlSiteCrawl_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_site_crawl_export

> models::CreateSiteCrawlExport201Response create_site_crawl_export(id, create_site_crawl_export_request)
Create a Site Crawler bulk export

Creates an async (or inline for small files) bulk export in Parquet or gzipped CSV format.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_site_crawl_export_request** | [**CreateSiteCrawlExportRequest**](CreateSiteCrawlExportRequest.md) |  | [required] |

### Return type

[**models::CreateSiteCrawlExport201Response**](createSiteCrawlExport_201_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_site_crawl_extraction

> models::CreateSiteCrawlExtraction201Response create_site_crawl_extraction(create_site_crawl_extraction_request)
Create a custom Site Crawler extraction

Creates a project custom extraction rule (`css`, `regex`, or `jsonld`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_site_crawl_extraction_request** | [**CreateSiteCrawlExtractionRequest**](CreateSiteCrawlExtractionRequest.md) |  | [required] |

### Return type

[**models::CreateSiteCrawlExtraction201Response**](createSiteCrawlExtraction_201_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_site_crawl_extraction

> models::DeleteSiteCrawlExtraction200Response delete_site_crawl_extraction(id, project_id)
Delete a custom Site Crawler extraction

Permanently deletes a custom extraction rule belonging to the project.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**project_id** | **i32** | Project ID | [required] |

### Return type

[**models::DeleteSiteCrawlExtraction200Response**](deleteSiteCrawlExtraction_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl

> models::GetSiteCrawl200Response get_site_crawl(id, project_id, include_overview, logs_days)
Get a Site Crawler run summary

Returns the complete summary for one crawl run (or `latest`), including category Health Scores, robots.txt diff and optional overview distributions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Crawl run numeric ID or `latest`. | [required] |
**project_id** | **i32** | Project ID | [required] |
**include_overview** | Option<**bool**> |  |  |[default to true]
**logs_days** | Option<**u32**> |  |  |[default to 30]

### Return type

[**models::GetSiteCrawl200Response**](getSiteCrawl_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_export

> models::CreateSiteCrawlExport201Response get_site_crawl_export(id, export_id, project_id)
Get Site Crawler export status & download URL

Returns the current status, row count, file size and a fresh download URL for an export.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**export_id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |

### Return type

[**models::CreateSiteCrawlExport201Response**](createSiteCrawlExport_201_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_inlinks

> models::GetSiteCrawlInlinks200Response get_site_crawl_inlinks(id, project_id, url_id, path, limit, offset, output)
List internal body inlinks for a URL

Lists internal body inlinks pointing to a target URL. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**url_id** | Option<**String**> |  |  |
**path** | Option<**String**> |  |  |
**limit** | Option<**u32**> |  |  |[default to 50]
**offset** | Option<**u32**> |  |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::GetSiteCrawlInlinks200Response**](getSiteCrawlInlinks_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_issues

> models::GetSiteCrawlIssues200Response get_site_crawl_issues(id, project_id, compare_run_id, issue_code, state, logs_days, limit, offset, output)
List Site Crawler issues (5-state diff)

Lists issues detected in a crawl run with optional 5-state diff against `compare_run_id`. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**compare_run_id** | Option<**String**> |  |  |
**issue_code** | Option<**String**> |  |  |
**state** | Option<**String**> |  |  |
**logs_days** | Option<**u32**> |  |  |[default to 30]
**limit** | Option<**u32**> |  |  |[default to 50]
**offset** | Option<**u32**> |  |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::GetSiteCrawlIssues200Response**](getSiteCrawlIssues_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_live_telemetry

> models::GetSiteCrawlLiveTelemetry200Response get_site_crawl_live_telemetry(id, project_id)
Get live Site Crawler telemetry

Returns a real-time telemetry snapshot for an active or recently finished crawl run.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |

### Return type

[**models::GetSiteCrawlLiveTelemetry200Response**](getSiteCrawlLiveTelemetry_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_logs_join

> models::GetSiteCrawlLogsJoin200Response get_site_crawl_logs_join(id, project_id, logs_days, sample_limit)
Get Crawl x Logs cross-join report

Cross-joins crawled pages with Agent Analytics server logs to measure bot coverage, crawl waste and orphan URLs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**logs_days** | Option<**u32**> |  |  |[default to 30]
**sample_limit** | Option<**u32**> |  |  |[default to 25]

### Return type

[**models::GetSiteCrawlLogsJoin200Response**](getSiteCrawlLogsJoin_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_page_content

> models::GetSiteCrawlPageContent200Response get_site_crawl_page_content(id, project_id, url_id, path, content_format, source, diff_mode, max_chars, compare_run_id)
Fetch archived page Markdown or HTML (+ optional diff)

Reads a single crawled page from the 30-day HTML archive (`source=raw` or `source=rendered`), returning clean Markdown (`content_format=markdown`) or HTML, plus an optional unified diff against `compare_run_id` (`diff_mode=previous_run`) or between raw HTTP and JavaScript-rendered HTML (`diff_mode=raw_vs_rendered`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**url_id** | Option<**String**> |  |  |
**path** | Option<**String**> |  |  |
**content_format** | Option<**String**> |  |  |[default to markdown]
**source** | Option<**String**> |  |  |[default to raw]
**diff_mode** | Option<**String**> |  |  |
**max_chars** | Option<**u32**> |  |  |[default to 12000]
**compare_run_id** | Option<**String**> |  |  |

### Return type

[**models::GetSiteCrawlPageContent200Response**](getSiteCrawlPageContent_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_segments

> models::GetSiteCrawlSegments200Response get_site_crawl_segments(id, project_id, dimension_id, logs_days, output)
Get Site Crawler metrics by URL Segment

Evaluates a project's Shared URL Segmentation dimension against the crawl run. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**dimension_id** | Option<**i32**> |  |  |
**logs_days** | Option<**u32**> |  |  |[default to 30]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::GetSiteCrawlSegments200Response**](getSiteCrawlSegments_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_site_crawl_structure

> models::GetSiteCrawlStructure200Response get_site_crawl_structure(id, project_id, section, compare_run_id, logs_days, limit, offset, output)
Get Site Crawler structure report

Returns one structural diagnostics table selected via `section`. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**section** | Option<**String**> |  |  |[default to robots]
**compare_run_id** | Option<**String**> |  |  |
**logs_days** | Option<**u32**> |  |  |[default to 30]
**limit** | Option<**u32**> |  |  |[default to 50]
**offset** | Option<**u32**> |  |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::GetSiteCrawlStructure200Response**](getSiteCrawlStructure_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## inspect_site_crawl_url

> models::InspectSiteCrawlUrl200Response inspect_site_crawl_url(id, project_id, url_id, url, path, logs_days)
Inspect a single crawled URL (360-degree dossier)

Returns the complete 360-degree diagnostic dossier for one URL identified by `url_id`, `url`, or `path`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**project_id** | **i32** | Project ID | [required] |
**url_id** | Option<**String**> |  |  |
**url** | Option<**String**> |  |  |
**path** | Option<**String**> |  |  |
**logs_days** | Option<**u32**> |  |  |[default to 30]

### Return type

[**models::InspectSiteCrawlUrl200Response**](inspectSiteCrawlUrl_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_site_crawl_extractions

> models::ListSiteCrawlExtractions200Response list_site_crawl_extractions(project_id, output)
List custom Site Crawler extractions

Lists custom extraction rules configured for the project. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::ListSiteCrawlExtractions200Response**](listSiteCrawlExtractions_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_site_crawls

> models::ListSiteCrawls200Response list_site_crawls(project_id, limit, output)
List Site Crawler runs

Lists Site Crawler runs for the specified project in reverse chronological order, along with non-secret crawler configuration and the account monthly URL crawl envelope. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**limit** | Option<**u32**> |  |  |[default to 50]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::ListSiteCrawls200Response**](listSiteCrawls_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## query_site_crawl_urls

> models::QuerySiteCrawlUrls200Response query_site_crawl_urls(id, query_site_crawl_urls_request, output)
Query crawled URLs

Read-only POST endpoint that queries crawled URLs using structured AND/OR filters, presets, or natural-language queries. Supports `output=flat` and `output=csv`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**query_site_crawl_urls_request** | [**QuerySiteCrawlUrlsRequest**](QuerySiteCrawlUrlsRequest.md) |  | [required] |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::QuerySiteCrawlUrls200Response**](querySiteCrawlUrls_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## run_site_crawl_extractions

> models::RunSiteCrawlExtractions200Response run_site_crawl_extractions(id, run_site_crawl_extractions_request)
Re-run custom extractions on 30-day HTML archive

Scans archived raw or JavaScript-rendered HTML snapshots (`source=raw|rendered`) for the crawl run and regenerates custom extraction results.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**run_site_crawl_extractions_request** | [**RunSiteCrawlExtractionsRequest**](RunSiteCrawlExtractionsRequest.md) |  | [required] |

### Return type

[**models::RunSiteCrawlExtractions200Response**](runSiteCrawlExtractions_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_site_crawl

> models::StartSiteCrawl200Response start_site_crawl(start_site_crawl_request)
Start a Site Crawler run

Starts a new Site Crawler run for the project in `standard`, `list`, or `sitemap_only` mode with optional JavaScript rendering (`render_mode`: `off`, `smart`, or `full`). Pass `dry_run: true` to validate monthly crawl envelope usage and RPS caps without starting a crawl.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start_site_crawl_request** | [**StartSiteCrawlRequest**](StartSiteCrawlRequest.md) |  | [required] |

### Return type

[**models::StartSiteCrawl200Response**](startSiteCrawl_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

