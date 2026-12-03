# LocationCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** |  | 
**query** | Option<**String**> | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional]
**label** | Option<**String**> | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional]
**kind** | Option<**Kind**> | Location precision. Only city (~10 km) can be created; defaults to city (enum: city) | [optional]
**latitude** | Option<**f64**> | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional]
**longitude** | Option<**f64**> | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional]
**country_code** | Option<**String**> | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional]
**region** | Option<**String**> | Optional state, province or region name | [optional]
**city** | Option<**String**> | Optional city name | [optional]
**district** | Option<**String**> | Optional district or neighborhood name (not stored for a city) | [optional]
**postal_code** | Option<**String**> | Optional postal code (not stored for a city) | [optional]
**timezone** | Option<**String**> | Optional IANA timezone identifier (e.g. America/New_York) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


