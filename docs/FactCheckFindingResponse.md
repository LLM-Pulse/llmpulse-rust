# FactCheckFindingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**title** | **String** | What the AI answers say | 
**truth** | Option<**String**> | What is true, from the brand's facts | [optional]
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**severity** | **Severity** |  (enum: high, medium, low) | 
**status** | **Status** |  (enum: confirmed, partly_true, not_error) | 
**fixed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When someone marked the source of the error fixed | [optional]
**project_id** | **i32** |  | 
**fact_sheet** | Option<[**models::FactCheckSheetRef**](FactCheckSheetRef.md)> |  | [optional]
**from** | Option<**chrono::NaiveDate**> |  | [optional]
**to** | Option<**chrono::NaiveDate**> |  | [optional]
**explanation** | Option<**String**> | Why the claim is wrong | [optional]
**evidence_quote** | Option<**String**> | What the brand's site says | [optional]
**evidence_url** | Option<**String**> |  | [optional]
**outdated** | Option<**bool**> | The claim was true once; the site has since changed | [optional]
**first_seen_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**last_seen_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**own_site** | Option<**bool**> | A page of the brand's own site states it | [optional]
**fact** | Option<[**models::FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md)> |  | [optional]
**answers** | **i32** | Answers in the window that repeat it | 
**share** | **f64** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**models** | [**Vec<models::FactCheckFindingResponseAllOfModels>**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time | 
**examples** | [**Vec<models::FactCheckFindingResponseAllOfExamples>**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) | 
**pages_checked** | Option<**bool**> | False while the cited pages are still being read | [optional]
**pages** | [**Vec<models::FactCheckFindingResponseAllOfPages>**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error | 
**granularity** | Option<**String**> | The tracking period of series: day, week or month; null for a not_error finding | [optional]
**series** | [**Vec<models::FactCheckSeriesPoint>**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period | 
**fix_impact** | Option<[**models::FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md)> |  | [optional]
**app_url** | Option<**String**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


