# \SearchConsoleApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_search_console_ai_comparison**](SearchConsoleApi.md#get_search_console_ai_comparison) | **GET** /search_console/ai_comparison | Search Console Generative AI vs Classic comparison (Growth+)
[**get_search_console_ai_visibility_gaps**](SearchConsoleApi.md#get_search_console_ai_visibility_gaps) | **GET** /search_console/ai_visibility_gaps | Search Console queries vs AI tracking (Growth+)
[**get_search_console_brand_split**](SearchConsoleApi.md#get_search_console_brand_split) | **GET** /search_console/brand_split | Search Console branded vs non-branded split (Growth+)
[**get_search_console_cannibalization**](SearchConsoleApi.md#get_search_console_cannibalization) | **GET** /search_console/cannibalization | Search Console keyword cannibalization (Growth+)
[**get_search_console_decay**](SearchConsoleApi.md#get_search_console_decay) | **GET** /search_console/decay | Search Console content decay (Growth+)
[**get_search_console_opportunities**](SearchConsoleApi.md#get_search_console_opportunities) | **GET** /search_console/opportunities | Search Console ranking opportunities (Growth+)
[**get_search_console_pages**](SearchConsoleApi.md#get_search_console_pages) | **GET** /search_console/pages | Top Search Console pages (Growth+)
[**get_search_console_queries**](SearchConsoleApi.md#get_search_console_queries) | **GET** /search_console/queries | Top Search Console queries (Growth+)
[**get_search_console_rows**](SearchConsoleApi.md#get_search_console_rows) | **GET** /search_console/rows | Search Console rows by several dimensions (Growth+)
[**get_search_console_schema**](SearchConsoleApi.md#get_search_console_schema) | **GET** /search_console/schema | Search Console live query format (Growth+)
[**get_search_console_summary**](SearchConsoleApi.md#get_search_console_summary) | **GET** /search_console/summary | Search Console summary (Growth+)
[**get_search_console_timeseries**](SearchConsoleApi.md#get_search_console_timeseries) | **GET** /search_console/timeseries | Search Console time series (Growth+)
[**list_search_console_properties**](SearchConsoleApi.md#list_search_console_properties) | **GET** /search_console/properties | List Search Console properties (Growth+)
[**query_search_console**](SearchConsoleApi.md#query_search_console) | **POST** /search_console/query | Live native Search Console query (Growth+)



## get_search_console_ai_comparison

> models::SearchConsoleAiComparisonResponse get_search_console_ai_comparison(project_id, property, range, from, to, search_type, country, device, filters, data_state, compare, view, section, search, sort, direction, min_impressions, page, per_page, output)
Search Console Generative AI vs Classic comparison (Growth+)

Compares Google Search Console Generative AI performance (scope=generativeAi, available since 2026-05-18 across web, webMultimodal and discover) against Overall and derived Classic (non-AI) Search for the project over a date range. Classic figures are derived as Overall minus Generative AI (clamped at zero). Returns headline totals, AI share of impressions and clicks, CTR gap (AI minus Classic in percentage points), optional period-over-period deltas against the preceding window of equal length, device and country comparisons, URL section rollups, page coverage stats and paginated fragment-folded pages. Use view to focus on all pages, gaps (high classic impressions, low or zero AI share), zero_click (high AI impressions with lower CTR than classic), winners (strong AI CTR or click share), gainers or losers (period-over-period AI momentum). Requires a connected Search Console property (Growth+) and live reads. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access and ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google is unavailable or over quota; wait for Retry-After seconds before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**search_type** | Option<**String**> | Search surface that supports Generative AI performance. |  |[default to web]
**country** | Option<**String**> | Optional ISO 3166-1 alpha-3 country filter (e.g. usa, esp, gbr). |  |
**device** | Option<**String**> | Optional device filter (not supported when search_type=discover). |  |
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**compare** | Option<**bool**> | Compare headline totals against the preceding window of equal length. |  |[default to true]
**view** | Option<**String**> | Page filter preset (all, gaps, zero_click, winners, gainers or losers). |  |[default to all]
**section** | Option<**String**> | Filter pages to one top-level URL section (e.g. /blog/, /solutions/, /). |  |
**search** | Option<**String**> | Case-insensitive substring filter on page URL. |  |
**sort** | Option<**String**> | Sort key for pages (defaults to the best column for the selected view). |  |
**direction** | Option<**String**> | Sort direction. |  |[default to desc]
**min_impressions** | Option<**u32**> | Optional minimum impressions threshold for gaps and zero_click views. |  |
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::SearchConsoleAiComparisonResponse**](SearchConsoleAiComparisonResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_ai_visibility_gaps

> models::SearchConsoleAiVisibilityGapsResponse get_search_console_ai_visibility_gaps(project_id, property, range, from, to, min_impressions, unmatched_only, page, per_page, output, search_type, filters, data_state, aggregation_type)
Search Console queries vs AI tracking (Growth+)

The property's queries with at least min_impressions impressions, most impressions first, each matched against the project's prompts. A query matches a prompt with the same text (match_type prompt), failing that a prompt whose AI answers ran that same search in the window (match_type fan_out), and failing both a prompt whose AI answers ran a search that contains every word of the query, in any order (match_type fan_out_words). The first two are exact and deliberately conservative: the same text once both are lowercased, accents and similar letters folded the way AI answers are matched for brand mentions, spacing squeezed and leading or trailing punctuation dropped (best crm for agencies matches Best CRM for agencies?, but not What is the best CRM for agencies, and matches a search only when the answer ran exactly that search). fan_out_words is approximate: each word of the query, short words and numbers included, must appear as a whole word in one search, compared the same way, and the query needs at least two words that are neither a number nor a common short word such as for, de or und, so a one-word query such as crm never matches this way. The search can still ask something narrower than the query, which is why these rows have a match_type of their own. When two prompts share a text (other countries or languages), the oldest is the match. When several prompts ran a matching search, the match is the one whose answers ran such searches most often, then the oldest. Searches are read from the successful answers of the project's live prompts in the window, over the account's enabled models; only some models report them, mainly ChatGPT, and they are usually much longer than a Google query, so exact fan_out matches are few. A matched query carries its prompt_id, match_type, responses (the prompt's AI answers in the same window, over the account's enabled models) and brand_visibility, the percent of those answers that mention the brand (null before any answer), as /metrics/prompt_summary computes it. unmatched_only=true lists only the queries no prompt matches, approximately or exactly: search demand the AI tracking does not cover yet, the strongest candidates to add as prompts. Rows with a prompt and a low brand_visibility are queries people search for where AI answers rarely mention the brand; how low is low is the caller's choice. matched_count counts the qualifying queries a prompt matches, whatever the match_type. A team member also needs read access to the Overview, which holds prompt-level Brand Visibility, or gets ERR_INSUFFICIENT_PERMISSION; one without read access to Query Fan-Out gets only the text matches. Reads Google's top 25,000 queries per property (truncated: true when reached) and excludes anonymized queries. Requires a connected Search Console property (Growth+). Live reads only: under stored reads it returns ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**min_impressions** | Option<**u32**> | Smallest impressions a query needs. |  |[default to 100]
**unmatched_only** | Option<**bool**> | List only the queries no prompt of the project matches (true or false). |  |[default to false]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]

### Return type

[**models::SearchConsoleAiVisibilityGapsResponse**](SearchConsoleAiVisibilityGapsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_brand_split

> models::SearchConsoleBrandSplitResponse get_search_console_brand_split(project_id, property, range, from, to, search_type, filters, data_state, aggregation_type)
Search Console branded vs non-branded split (Growth+)

Splits the property's impressions and clicks into branded queries, which contain one of the project's brand terms as a whole word, case-insensitively (brand_terms: its brand name, matching names, app names and domain, each also matched with its accents folded and with either apostrophe, so Nestlé also matches nestle and L’Oréal matches l'oreal), and non-branded ones, next to the unfiltered totals. Google applies the split itself as a regular-expression query filter, so it covers every query Google counts, not only the 25,000 rows one read lists. Use it to see how much search traffic comes from people who already know the brand and how much from discovery searches, and how each side evolves across date ranges. Google leaves anonymized queries out of any query filter, so unclassified holds the impressions and clicks neither side counts. Returns ERR_INVALID_PARAM when the brand terms are too long for one Google filter (4,096 characters, Google's documented limit), and ERR_SEARCH_CONSOLE_UPSTREAM (503) if Google refuses the filter built from them; our team is alerted in that case. Requires a connected Search Console property (Growth+). Live reads only: under stored reads it returns ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]

### Return type

[**models::SearchConsoleBrandSplitResponse**](SearchConsoleBrandSplitResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_cannibalization

> models::SearchConsoleCannibalizationResponse get_search_console_cannibalization(project_id, property, range, from, to, min_impressions, min_share, page, per_page, output, search_type, filters, data_state, aggregation_type)
Search Console keyword cannibalization (Growth+)

Queries with at least min_impressions impressions for which two or more pages each take at least min_share (default 0.1) of the query's impressions, most impressions first, each with its competing pages (share, impressions, clicks, ctr, position). Use it to find the keywords several of the site's pages fight over, and decide which pages to merge, redirect or differentiate. Google counts page-by-query impressions per page, so a query's impressions here can exceed its property-wide figure. Reads Google's top 25,000 page-query rows per property (truncated: true when reached). With output=flat or csv, each competing page is its own row, with its URL in page_url. Requires a connected Search Console property (Growth+). Live reads only: under stored reads it returns ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. Jump links of one page (/post/#section) are merged into its base URL before the shares are computed, so a page never competes with itself; the query string stays.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**min_impressions** | Option<**u32**> | Smallest impressions a query needs. |  |[default to 100]
**min_share** | Option<**f64**> | Smallest fraction (0.01 to 0.5) of the query's impressions a page needs to count as competing. |  |[default to 0.1]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]

### Return type

[**models::SearchConsoleCannibalizationResponse**](SearchConsoleCannibalizationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_decay

> models::SearchConsoleDecayResponse get_search_console_decay(project_id, property, range, from, to, dimension, min_clicks, page, per_page, output, search_type, scope, filters, data_state, aggregation_type)
Search Console content decay (Growth+)

Pages (or queries, with dimension=query) that had at least min_clicks clicks in the window just before the requested one (previous_from to previous_to, the same length) and lost clicks since, biggest loss first, with clicks, impressions and average position in both windows. Use it to find the pages losing traffic and to tell lost rankings (a worse position) from lost demand (fewer impressions at a stable position). The requested window ends at compared_through, the last day Google has published when that is before to, so days Google has not filled in yet never read as a loss. Reads Google's top 25,000 rows per window and property (truncated: true when reached); when the requested window reaches that cap, a page or query missing from it is left out rather than read as a loss. Requires a connected Search Console property (Growth+). Live reads only: under stored reads it returns ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. With dimension=page, a URL with a fragment (/post/#section) is merged into its base URL in both windows; the query string stays.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**dimension** | Option<**String**> | Compare pages or queries. |  |[default to page]
**min_clicks** | Option<**u32**> | Smallest clicks in the previous window. |  |[default to 10]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**scope** | Option<**String**> | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). |  |[default to overall]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]

### Return type

[**models::SearchConsoleDecayResponse**](SearchConsoleDecayResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_opportunities

> models::SearchConsoleOpportunitiesResponse get_search_console_opportunities(project_id, property, range, from, to, min_impressions, min_position, max_position, page, per_page, output, search_type, filters, data_state, aggregation_type)
Search Console ranking opportunities (Growth+)

Queries whose average position is between min_position and max_position (default 4 to 20) with at least min_impressions impressions, ranked by potential_clicks: the clicks a move into the top 3 would add at top_ctr, the CTR the property's own queries averaging position 3 or better get in the same window. Use it to find the queries where a small ranking gain would add the most traffic. No outside CTR curve is used: with no top-3 query in the window, top_ctr and potential_clicks are null. Reads Google's top 25,000 queries per property (truncated: true when reached) and excludes anonymized queries. Requires a connected Search Console property (Growth+). Live reads only: under stored reads it returns ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**min_impressions** | Option<**u32**> | Smallest impressions a query needs. |  |[default to 100]
**min_position** | Option<**f64**> | Best average position to include. |  |[default to 4]
**max_position** | Option<**f64**> | Worst average position to include; at least min_position. |  |[default to 20]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]

### Return type

[**models::SearchConsoleOpportunitiesResponse**](SearchConsoleOpportunitiesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_pages

> models::SearchConsoleListResponse get_search_console_pages(project_id, range, from, to, sort, page, per_page, start_row, output, search_type, scope, filters, data_state, aggregation_type, property)
Top Search Console pages (Growth+)

Top Google Search Console landing pages over a date range, ranked by impressions, clicks, ctr or position, paginated. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies stored or live reads. Stored reads use synced data without contacting Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. total counts the rows returned by one Google request, up to 25,000; truncated: true means that limit was reached, and start_row reads the next block. Page rows are counted per page rather than per property, so they can differ from the totals. Sorting and pagination apply to the available set. Stored reads cannot answer this endpoint and return ERR_INVALID_PARAM. A page URL that Google reports with a fragment (/post/#section, a table-of-contents jump link) is merged into its base URL (impressions and clicks summed, position impression-weighted, ctr recomputed) before ranking and paging; the query string stays.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**sort** | Option<**String**> |  |  |[default to impressions]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**start_row** | Option<**u32**> | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**scope** | Option<**String**> | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). |  |[default to overall]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |

### Return type

[**models::SearchConsoleListResponse**](SearchConsoleListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_queries

> models::SearchConsoleListResponse get_search_console_queries(project_id, range, from, to, sort, page, per_page, start_row, output, search_type, filters, data_state, aggregation_type, property)
Top Search Console queries (Growth+)

Top Google Search Console search queries over a date range, ranked by impressions, clicks, ctr or position, paginated. Excludes anonymized queries; for headline totals use /search_console/summary. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies stored or live reads. Stored reads use synced data without contacting Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. total counts the rows returned by one Google request, up to 25,000; truncated: true means that limit was reached, so the rows add up to less than the totals, and start_row reads the next block. Sorting and pagination apply to the available set. Stored reads cannot answer this endpoint and return ERR_INVALID_PARAM.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**sort** | Option<**String**> |  |  |[default to impressions]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**start_row** | Option<**u32**> | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |

### Return type

[**models::SearchConsoleListResponse**](SearchConsoleListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_rows

> models::SearchConsoleRowsResponse get_search_console_rows(project_id, dimensions, range, from, to, sort, page, per_page, start_row, output, search_type, scope, filters, data_state, aggregation_type, property)
Search Console rows by several dimensions (Growth+)

Google Search Console rows grouped by 1 to 3 dimensions (date, country, device, page, query, searchAppearance, property) over a date range, each row carrying its dimension values as fields plus impressions, clicks, ctr (0..1) and position, ranked by impressions, clicks, ctr or position, paginated. Google ranks rows by clicks and returns at most 25,000 per request (truncated: true when reached); start_row moves that window. Query rows exclude anonymized queries, so rows add up to less than the summary totals. Requires a connected Search Console property (Growth+) and live reads: stored reads return ERR_INVALID_PARAM. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access and ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. A combination Google refuses comes back as ERR_INVALID_PARAM with its reason. Page values are merged the same way: a URL with a fragment (/post/#section) counts in its base URL's row, with impressions and clicks summed and position impression-weighted; the query string stays.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**dimensions** | **String** | Comma-separated dimensions to group by, 1 to 3 of date, country, device, page, query, searchAppearance, brandedClassification, property. Each becomes a field of every row; country and device values are lowercase. property is the Search Console property the row comes from (see the property parameter). | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**sort** | Option<**String**> |  |  |[default to impressions]
**page** | Option<**u32**> |  |  |[default to 1]
**per_page** | Option<**u32**> |  |  |[default to 20]
**start_row** | Option<**u32**> | Google ranks rows by clicks and returns at most 25,000 per request. start_row moves that window down the ranking (e.g. 25000 for the next block); sort and pagination apply within the window. |  |[default to 0]
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**scope** | Option<**String**> | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). |  |[default to overall]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |

### Return type

[**models::SearchConsoleRowsResponse**](SearchConsoleRowsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_schema

> models::SearchConsoleSchemaResponse get_search_console_schema(project_id)
Search Console live query format (Growth+)

Describes how to run native Google Search Console Search Analytics API v1 queries against the project via POST /search_console/query: the project's connected properties (website and platform properties), the allowed request body fields, supported types (including webMultimodal), scopes (overall and generativeAi), dimensions (including hour and brandedClassification), filter operators, aggregation types, data states (including hourly_all), enforced rules and worked examples. Requires a connected Search Console property and the Growth plan or above; otherwise returns ERR_SEARCH_CONSOLE_NOT_CONNECTED (404) or ERR_PLAN_REQUIRED (403).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |

### Return type

[**models::SearchConsoleSchemaResponse**](SearchConsoleSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_summary

> models::SearchConsoleSummaryResponse get_search_console_summary(project_id, range, from, to, dimension, limit, search_type, scope, filters, data_state, aggregation_type, property)
Search Console summary (Growth+)

Google Search Console headline totals (impressions, clicks, ctr as a 0..1 fraction, average position) for the project over a date range. Pass dimension=country, device, page, query or searchAppearance to also receive the breakdown aggregated over the range, capped by limit, or dimension=property for one row per property read (with a property list or property=all). With filters and no dimension, totals are the complete figure Google reports for that filter. Breakdown rows are capped by limit and by Google's 25,000-row maximum; breakdown_truncated: true means rows were left out. Query rows exclude anonymized queries, and page and searchAppearance rows are counted per page rather than per property, so breakdown rows can differ from the totals. Requires the project to have a connected Search Console property and the Growth plan or above; otherwise returns ERR_SEARCH_CONSOLE_NOT_CONNECTED or ERR_PLAN_REQUIRED. X-Search-Console-Backend identifies stored or live reads. Stored reads use synced data without contacting Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying. A page URL that Google reports with a fragment (/post/#section, a table-of-contents jump link) is merged into its base URL before the breakdown is ranked and limited; the query string stays.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**dimension** | Option<**String**> | Optional breakdown aggregated over the range. country and device are lowercased; page and query keep the casing Google returns, because a page URL is case sensitive. brandedClassification groups Google''s native branded vs non-branded split (not available with scope=generativeAi). property gives one row per property read (see the property parameter). |  |
**limit** | Option<**u32**> | Maximum breakdown rows, sorted by impressions descending. Default and maximum 1000. Use /search_console/queries or /search_console/pages to page through up to 25,000 rows. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**scope** | Option<**String**> | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). |  |[default to overall]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |

### Return type

[**models::SearchConsoleSummaryResponse**](SearchConsoleSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_search_console_timeseries

> models::SearchConsoleTimeseriesResponse get_search_console_timeseries(project_id, range, from, to, granularity, output, search_type, scope, filters, data_state, aggregation_type, property)
Search Console time series (Growth+)

Google Search Console series (impressions, clicks, ctr, position) bucketed by day, week or month, property-wide unless filters narrows it. Requires a connected Search Console property (Growth+). X-Search-Console-Backend identifies stored or live reads. Stored reads use synced data without contacting Google. Live reads return ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) for revoked Google access; reconnect the property in Preferences > Project Settings > Connections. They return ERR_SEARCH_CONSOLE_UPSTREAM (503) when Google Search Console is unavailable or over quota; wait for the number of seconds in Retry-After before retrying.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**range** | Option<**u32**> | Number of days to look back, today included (alternative to from/to, which win when both are given). No upper window limit; synced Search Console history is retained indefinitely while live Google reads cover Google's 16-month retention. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. |  |
**from** | Option<**chrono::NaiveDate**> | Start date (YYYY-MM-DD). Defaults to 30 days ago. |  |
**to** | Option<**chrono::NaiveDate**> | End date (YYYY-MM-DD), inclusive. Defaults to today. Google publishes data with a 2-3 day lag, so data_through in the response says how far it reaches. |  |
**granularity** | Option<**String**> |  |  |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |
**search_type** | Option<**String**> | Which search surface to measure. Defaults to web. webMultimodal covers Google Lens, Circle to Search and image search. discover and googleNews carry no query dimension, so Google rejects /search_console/queries for them. |  |[default to web]
**scope** | Option<**String**> | Performance scope. overall (default) includes all results including generative AI features; generativeAi returns performance in generative AI features only (AI Overviews, AI Mode and Discover AI; supported for search_type web, webMultimodal and discover; available since 2026-05-18; position is null and query, searchAppearance and brandedClassification dimensions are unsupported). |  |[default to overall]
**filters** | Option<**String**> | Narrow the query; every entry must match (AND). Send the whole list as one JSON value: filters=[{\"dimension\":\"page\",\"operator\":\"contains\",\"expression\":\"/blog/\"}] (URL-encoded). An array of objects has no query-parameter form a generated client can produce, so the string is what the official SDKs send; see the SearchConsoleFilters schema for the shape it encodes. includingRegex and excludingRegex take RE2 syntax. At most 10 entries, expression at most 500 characters. The bracket form filters[][dimension]=page&filters[][operator]=contains&filters[][expression]=/blog/ is also accepted. |  |
**data_state** | Option<**String**> | final (default) counts only rows Google has finalized. all also counts the most recent days, which are still being filled in and will change. |  |[default to final]
**aggregation_type** | Option<**String**> | How Google counts impressions. auto (default) is what Search Console shows (by page when page is grouped or filtered, else by property). Google rejects byProperty with a page dimension or filter. |  |[default to auto]
**property** | Option<**String**> | Which Search Console properties to read; /search_console/properties lists them. Omit it for the primary property, or pass one property id (e.g. sc-domain:example.com) to read that one; both answer with property. A comma-separated list of ids, or all, combines several and answers with properties, excluded_properties and property_errors instead: excluded_properties are left out because another selected property already counts them (a URL-prefix property under a domain property), so no click is counted twice; property_errors are properties Google refused, left out of the figures and also named in the X-Search-Console-Property-Errors header. When Google refuses every property, the request fails as a single-property read would. |  |

### Return type

[**models::SearchConsoleTimeseriesResponse**](SearchConsoleTimeseriesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_search_console_properties

> models::SearchConsolePropertiesResponse list_search_console_properties(project_id, output)
List Search Console properties (Growth+)

The Google Search Console properties connected to the project, up to max_properties, from one or more Google accounts, primary first. Each id is a value the property parameter of the other /search_console endpoints accepts: omit it for the primary property, pass one id, or a comma-separated list or all to combine several. type is domain (sc-domain:example.com, which counts every subdomain and protocol), url_prefix, or platform (sc-creator-profile:... for YouTube, Instagram, TikTok or X creator profiles, which also include platform and handle). status reconnect_required means Google refused the stored access; reconnect the property in Preferences > Project Settings > Connections. An empty data list means the project has no Search Console connection. Requires the Growth plan or above.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::SearchConsolePropertiesResponse**](SearchConsolePropertiesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## query_search_console

> models::SearchConsoleQueryResponse query_search_console(query_search_console_request)
Live native Search Console query (Growth+)

Runs a live, read-only query written in Google Search Console's native Search Analytics API v1 searchAnalytics.query JSON format against one of the project's connected properties (primary by default, or one property id from GET /search_console/properties). Any siteUrl in the query body is ignored so only connected properties can be read. Supports every native Search Analytics feature, including scope=generativeAi, type=webMultimodal, brandedClassification, filterLists, hourly_all / hour breakdowns and platform properties (sc-creator-profile:...). rowLimit defaults to 100 and is capped at 25,000. Identical queries are served from a short cache (2 hours for recent final data, 6 hours for historical final data, 5 minutes for all/hourly_all; cached: true). A query Google rejects returns ERR_INVALID_PARAM (422) with Google's validation message. A read: no writable API key is needed and it does not count against the write rate limit. Requires a connected Search Console property (Growth+). Returns ERR_SEARCH_CONSOLE_ACCESS_REVOKED (403) when Google refused stored access and ERR_SEARCH_CONSOLE_UPSTREAM (503 with Retry-After) when Google is unavailable, over quota, or the project exceeds 30 uncached native queries per minute.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**query_search_console_request** | [**QuerySearchConsoleRequest**](QuerySearchConsoleRequest.md) |  | [required] |

### Return type

[**models::SearchConsoleQueryResponse**](SearchConsoleQueryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

