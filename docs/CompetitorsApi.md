# \CompetitorsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_competitor**](CompetitorsApi.md#create_competitor) | **POST** /competitors | Add a competitor
[**delete_competitor**](CompetitorsApi.md#delete_competitor) | **DELETE** /competitors/{id} | Delete a competitor
[**get_competitor_details**](CompetitorsApi.md#get_competitor_details) | **GET** /dimensions/competitors/{id} | Competitor details
[**list_competitor_content**](CompetitorsApi.md#list_competitor_content) | **GET** /competitors/content | List newly published competitor pages
[**list_competitor_suggestions**](CompetitorsApi.md#list_competitor_suggestions) | **GET** /competitors/suggestions | List competitor suggestions
[**list_competitors**](CompetitorsApi.md#list_competitors) | **GET** /dimensions/competitors | List competitors
[**update_competitor**](CompetitorsApi.md#update_competitor) | **PATCH** /competitors/{id} | Update a competitor



## create_competitor

> models::CompetitorCreateResponse create_competitor(create_competitor_request)
Add a competitor

Adds a competitor with its own citation URL matching rule. Honours the per-plan max competitors cap. A `domain` rule on the project's own domain, or one of its subdomains, or a `host` rule on the project's own host, returns ERR_INVALID_PARAM; a `path_prefix` rule on it is accepted. Requires a `read_write` scope API key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_competitor_request** | [**CreateCompetitorRequest**](CreateCompetitorRequest.md) |  | [required] |

### Return type

[**models::CompetitorCreateResponse**](CompetitorCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_competitor

> models::CompetitorDeleteResponse delete_competitor(project_id, id)
Delete a competitor

Deletes a competitor (irreversible). It disappears immediately and frees a competitor slot; a background job then deletes its mentions, citations, sentiment and share of voice history. Its ads, shopping products, local businesses and brand entities are kept and move to the project or another competitor they match, or stay unattributed. Requires a `read_write` scope API key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::CompetitorDeleteResponse**](CompetitorDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_competitor_details

> models::CompetitorDetails get_competitor_details(project_id, id)
Competitor details

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**id** | **i32** |  | [required] |

### Return type

[**models::CompetitorDetails**](CompetitorDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_competitor_content

> models::CompetitorContentResponse list_competitor_content(project_id, range, from, to, competitor_id, cited, page, per_page, output)
List newly published competitor pages

Lists newly published pages detected on tracked competitor domains, newest first, along with whether this project's AI answers already cite each page (`cited`, `citations_count`), summary KPIs, and monitoring status per competitor. History is retained for 90 days. Available on all plans (MCP via OAuth works on every plan; REST API keys require Scale or above, or a grant), on white-label portals, and requires GEO Audits read permission for team members. When two tracked competitors share the same canonical site, unfiltered pages attribute to the first competitor alphabetically (pass `competitor_id` to filter to a specific competitor).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 90. Default 30. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. |  |
**competitor_id** | Option<**u32**> | Filter newly published pages to one tracked competitor id in the project. |  |
**cited** | Option<**bool**> | When true, returns only newly published competitor pages already cited in this project's AI answers; when false, returns only uncited pages. |  |
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::CompetitorContentResponse**](CompetitorContentResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_competitor_suggestions

> models::CompetitorSuggestionsResponse list_competitor_suggestions(project_id, basis, query, page, per_page, output)
List competitor suggestions

The two lists of the Suggested tab of the Competitors page. `basis=brands` (default) returns the competing brands the AI discovery proposed that are not tracked or rejected yet, with the names it would match and, when counted, how many answers name it (`mentions`). `basis=citations` returns the domains AI answers cite most that are not your own or tracked yet, with how many answers cite each (`citations`). `discovery` tells whether a discovery run is still loading. Read-only: it never starts a discovery run, which the page starts from its Discover button. Add a suggestion with POST /competitors.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**basis** | Option<**String**> |  |  |[default to brands]
**query** | Option<**String**> | Only suggestions whose brand name or domain contains this text |  |
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::CompetitorSuggestionsResponse**](CompetitorSuggestionsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_competitors

> models::ListCompetitors200Response list_competitors(project_id, include_project_brand, output)
List competitors

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**include_project_brand** | Option<**bool**> | When true, prepends the project brand with actor_type=project and is_own=true |  |[default to false]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::ListCompetitors200Response**](listCompetitors_200_response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_competitor

> models::CompetitorUpdateResponse update_competitor(id, update_competitor_request)
Update a competitor

Updates brand_name, the competitor website domain or host, matching_names (full replacement list; the brand name is always included automatically), color and/or the citation URL matching rule. Website domain/host and citation-rule changes share one seven-day cooldown per competitor; other fields remain editable during the cooldown. Moving to a `domain` rule on the project's own domain, or a `host` rule on its own host, returns ERR_INVALID_PARAM. Name, website or citation-rule changes re-run historical matching in the background: the competitor shows processing=true for a few minutes and further edits are rejected meanwhile. Requires a `read_write` scope API key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**update_competitor_request** | [**UpdateCompetitorRequest**](UpdateCompetitorRequest.md) |  | [required] |

### Return type

[**models::CompetitorUpdateResponse**](CompetitorUpdateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

