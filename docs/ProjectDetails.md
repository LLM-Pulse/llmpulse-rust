# ProjectDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**i32**> |  | [optional]
**name** | Option<**String**> | Internal project label (sidebar, settings, admin) | [optional]
**brand_name** | Option<**String**> | LLM-facing brand label (used in prompts and customer-facing charts). Null when not set, in which case prompts and charts use `name`. | [optional]
**tracked** | **bool** | Whether scheduled runs include this project. False when it is a pitch project, which runs once, when it is paused, or when the plan's project limit leaves it out (the oldest projects up to the limit run), so its prompts do not run | 
**untracked_reason** | Option<**String**> | Why tracked is false: pitch_project, paused or project_limit. Null when tracked | 
**pitch** | Option<**bool**> | Whether this is a pitch project, a one-off snapshot that runs its prompts once, takes no project slot and is deleted at pitch_expires_at unless it is converted (PATCH /projects/{id} with pitch false) | [optional]
**pitch_expires_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When a pitch project is deleted, with its data, unless it is converted first. Null for a tracked project, and for a pitch project on a full white-label or embed account, which is kept until someone deletes it | [optional]
**url** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**matching_names** | Option<**Vec<String>**> |  | [optional]
**additional_owned_domains** | Option<**Vec<String>**> | Other domains the brand owns (at most 10, each a website's own domain covering its subdomains), whose citations count as owned like the project website. Empty when none | [optional]
**owned_platform_paths** | Option<**Vec<String>**> | The brand's own accounts on platforms many companies share (at most 10, host and path in lowercase, such as github.com/acme or medium.com/@acme), as in Brand channels > Other platforms. Links on that host under that path count as owned like the project website; the rest of the platform does not. Empty when none | [optional]
**industry** | Option<**serde_json::Value**> | Industry as stored: one key as a string (e.g. SAAS), or an array of key strings when the project was created with a list or the in-app multi-select. Deliberately untyped so generated clients decode either shape | [optional]
**business_model** | Option<**String**> |  | [optional]
**business_model_other** | Option<**String**> | Set only when business_model is OTHER | [optional]
**primary_products** | Option<**Vec<String>**> |  | [optional]
**target_audience** | Option<**String**> |  | [optional]
**brand_voice** | Option<**String**> |  | [optional]
**goals** | Option<**String**> |  | [optional]
**country_code** | Option<**String**> |  | [optional]
**language_code** | Option<**String**> |  | [optional]
**paused** | Option<**bool**> |  | [optional]
**google_play_id** | Option<**String**> |  | [optional]
**app_store_id** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**prompt_limit** | Option<**i32**> | The most prompts this project can hold, set by the account owner or a co-owner (Account Settings > Prompt Limits). Null when the project has no limit of its own; the account's plan allowance applies either way | [optional]
**project_type** | Option<**String**> | The project type it is billed as under the account's pricing agreement, such as core or lean (its own, else the account's default type). Null for accounts without per-project types and for pitch projects | [optional]
**stats** | Option<[**models::ProjectDetailsAllOfStats**](ProjectDetailsAllOfStats.md)> |  | [optional]
**pitch_run** | Option<[**models::ProjectDetailsAllOfPitchRun**](ProjectDetailsAllOfPitchRun.md)> |  | [optional]
**data_coverage** | Option<[**models::ProjectDetailsAllOfDataCoverage**](ProjectDetailsAllOfDataCoverage.md)> |  | [optional]
**search_console** | Option<[**models::ProjectDetailsAllOfSearchConsole**](ProjectDetailsAllOfSearchConsole.md)> |  | [optional]
**bing_webmaster** | Option<[**models::ProjectDetailsAllOfBingWebmaster**](ProjectDetailsAllOfBingWebmaster.md)> |  | [optional]
**ai_traffic** | Option<[**models::ProjectDetailsAllOfAiTraffic**](ProjectDetailsAllOfAiTraffic.md)> |  | [optional]
**agent_traffic** | Option<[**models::ProjectDetailsAllOfAgentTraffic**](ProjectDetailsAllOfAgentTraffic.md)> |  | [optional]
**request_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


