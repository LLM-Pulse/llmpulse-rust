# TrackingLocationListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**label** | **String** | Display label unique within the project | 
**kind** | **Kind** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) (enum: city, neighborhood, point) | 
**latitude** | **f64** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places | 
**longitude** | **f64** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places | 
**radius_m** | **i32** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) | 
**country_code** | **String** | ISO 3166-1 alpha-2 country code | 
**region** | Option<**String**> | State, province or region name | 
**city** | Option<**String**> | City name | 
**district** | Option<**String**> | District or neighborhood name | 
**postal_code** | Option<**String**> | Postal code | 
**timezone** | Option<**String**> | IANA timezone identifier (e.g. Europe/Madrid) | 
**prompts_count** | **i32** | Active prompts attached to this location | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


