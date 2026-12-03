# FactCheckFindingResponseAllOfPages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | Option<**String**> |  | [optional]
**domain** | Option<**String**> |  | [optional]
**title** | Option<**String**> |  | [optional]
**ownership** | Option<**Ownership**> |  (enum: owned, competitor, third_party) | [optional]
**verdict** | Option<**Verdict**> | states_wrong: the page states the error; both: it states the error and the truth (enum: states_wrong, both) | [optional]
**cited_in** | Option<**i32**> | Answers that cite the page next to the error | [optional]
**quote** | Option<**String**> |  | [optional]
**action** | Option<**Action**> |  (enum: update_page, request_correction, publish_correction) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


