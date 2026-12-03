# FactCheckFact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**statement** | **String** |  | 
**topic** | **Topic** |  (enum: pricing, plans, product, policies, support, company, coverage, other) | 
**status** | **String** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding's fact may also be superseded or rejected | 
**period** | Option<**String**> | The period a fact sheet's figure covers, such as 9M 2026 or FY 2025; null for a fact that is simply true now and for every fact read from the website | [optional]
**origin** | **Origin** | site or verification: read from the brand's website; customer_choice, customer_edit, manual: set by the brand's team (enum: site, verification, customer_choice, customer_edit, manual) | 
**team** | **bool** | Set by the brand's team rather than read from the site | 
**source_url** | Option<**String**> |  | [optional]
**observed_on** | Option<**chrono::NaiveDate**> | When the site was read for it | [optional]
**original_statement** | Option<**String**> | The site's wording, when the team reworded the fact | [optional]
**conflict_key** | Option<**String**> | Groups a conflict's options (the team's fact and what the site says against it) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


