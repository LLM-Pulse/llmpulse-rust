# FactCheckRunLaunchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **i32** | The project id to check | 
**mode** | Option<**Mode**> | website (default) checks against the brand's website facts; fact_sheet checks against a custom fact sheet (requires fact_sheet_id) (enum: website, fact_sheet) | [optional][default to Website]
**fact_sheet_id** | Option<**i32**> | Required when mode is fact_sheet. Id from GET /fact_check/sheets | [optional]
**refresh_facts** | Option<**bool**> | When mode is website, force re-reading facts from the brand's website even if facts were read within the last 14 days | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


