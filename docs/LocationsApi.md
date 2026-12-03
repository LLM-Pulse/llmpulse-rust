# \LocationsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_location**](LocationsApi.md#create_location) | **POST** /locations | Create a location
[**delete_location**](LocationsApi.md#delete_location) | **DELETE** /locations/{id} | Delete a location
[**find_location**](LocationsApi.md#find_location) | **GET** /locations/lookup | Look up candidate locations
[**list_locations**](LocationsApi.md#list_locations) | **GET** /dimensions/locations | List locations
[**update_location**](LocationsApi.md#update_location) | **PATCH** /locations/{id} | Rename a location



## create_location

> models::LocationResponse create_location(location_create_request)
Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**location_create_request** | [**LocationCreateRequest**](LocationCreateRequest.md) |  | [required] |

### Return type

[**models::LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_location

> models::LocationDeleteResponse delete_location(project_id, id, delete_prompts)
Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts=true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**id** | **i32** | Saved location ID | [required] |
**delete_prompts** | Option<**bool**> | When true, also deletes tracked prompts attached to this location before discarding it |  |[default to false]

### Return type

[**models::LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## find_location

> models::LocationLookupResponse find_location(project_id, query, country_code)
Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**query** | **String** | City name to search for (at least 2 characters) | [required] |
**country_code** | Option<**String**> | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) |  |

### Return type

[**models::LocationLookupResponse**](LocationLookupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_locations

> models::LocationsListResponse list_locations(project_id, country_code, output)
List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location's tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **i32** | Project ID | [required] |
**country_code** | Option<**String**> | One ISO country code or a comma-separated list (e.g. US,GB,DE) |  |
**output** | Option<**String**> | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. |  |

### Return type

[**models::LocationsListResponse**](LocationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_location

> models::LocationResponse update_location(id, location_update_request)
Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Saved location ID | [required] |
**location_update_request** | [**LocationUpdateRequest**](LocationUpdateRequest.md) |  | [required] |

### Return type

[**models::LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

