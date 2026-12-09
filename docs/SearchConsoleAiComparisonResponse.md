# SearchConsoleAiComparisonResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**i32**> |  | [optional]
**property** | Option<[**models::SearchConsoleProperty**](SearchConsoleProperty.md)> |  | [optional]
**properties** | Option<[**Vec<models::SearchConsoleProperty>**](SearchConsoleProperty.md)> |  | [optional]
**excluded_properties** | Option<[**Vec<models::SearchConsoleExcludedProperty>**](SearchConsoleExcludedProperty.md)> |  | [optional]
**property_errors** | Option<[**Vec<models::SearchConsolePropertyError>**](SearchConsolePropertyError.md)> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**data_through** | Option<**chrono::NaiveDate**> |  | [optional]
**search_type** | Option<**SearchType**> |  (enum: web, webMultimodal, discover) | [optional]
**generative_ai_available_since** | Option<**chrono::NaiveDate**> |  | [optional]
**window_predates_generative_ai** | Option<**bool**> |  | [optional]
**totals** | Option<[**models::SearchConsoleAiComparisonResponseTotals**](SearchConsoleAiComparisonResponseTotals.md)> |  | [optional]
**previous** | Option<[**models::SearchConsoleAiComparisonResponsePrevious**](SearchConsoleAiComparisonResponsePrevious.md)> |  | [optional]
**by_device** | Option<[**Vec<models::SearchConsoleAiComparisonSlice>**](SearchConsoleAiComparisonSlice.md)> |  | [optional]
**by_country** | Option<[**Vec<models::SearchConsoleAiComparisonSlice>**](SearchConsoleAiComparisonSlice.md)> |  | [optional]
**sections** | Option<[**Vec<models::SearchConsoleAiComparisonSection>**](SearchConsoleAiComparisonSection.md)> |  | [optional]
**page_coverage** | Option<[**models::SearchConsoleAiComparisonResponsePageCoverage**](SearchConsoleAiComparisonResponsePageCoverage.md)> |  | [optional]
**view** | Option<**String**> |  | [optional]
**sort** | Option<**String**> |  | [optional]
**direction** | Option<**String**> |  | [optional]
**page** | Option<**i32**> |  | [optional]
**per_page** | Option<**i32**> |  | [optional]
**total** | Option<**i32**> |  | [optional]
**truncated** | Option<**bool**> |  | [optional]
**data** | Option<[**Vec<models::SearchConsoleAiComparisonPageRow>**](SearchConsoleAiComparisonPageRow.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


