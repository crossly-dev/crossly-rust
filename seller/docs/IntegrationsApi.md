# \IntegrationsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_crm_integration**](IntegrationsApi.md#create_crm_integration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**create_crm_integration_test**](IntegrationsApi.md#create_crm_integration_test) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**create_design_tool_import**](IntegrationsApi.md#create_design_tool_import) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**create_email_provider**](IntegrationsApi.md#create_email_provider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**create_email_provider_test**](IntegrationsApi.md#create_email_provider_test) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**create_email_provider_webhook_url**](IntegrationsApi.md#create_email_provider_webhook_url) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**create_integration_linear_issue**](IntegrationsApi.md#create_integration_linear_issue) | **POST** /v1/integrations/linear/issues | Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.
[**create_integration_notion_connect_url**](IntegrationsApi.md#create_integration_notion_connect_url) | **POST** /v1/integrations/notion/connect-url | The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.
[**create_integration_notion_sync**](IntegrationsApi.md#create_integration_notion_sync) | **POST** /v1/integrations/notion/sync | Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
[**create_integration_quickbook_account_default**](IntegrationsApi.md#create_integration_quickbook_account_default) | **POST** /v1/integrations/quickbooks/accounts/defaults | Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.
[**create_integration_quickbook_connect_url**](IntegrationsApi.md#create_integration_quickbook_connect_url) | **POST** /v1/integrations/quickbooks/connect-url | Intuit's consent URL to open in a browser. Connecting lands on the QuickBooks settings page.
[**create_integration_quickbook_doc_repost**](IntegrationsApi.md#create_integration_quickbook_doc_repost) | **POST** /v1/integrations/quickbooks/docs/{id}/repost | Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).
[**create_integration_quickbook_start**](IntegrationsApi.md#create_integration_quickbook_start) | **POST** /v1/integrations/quickbooks/start | Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.
[**create_integration_quickbook_sync**](IntegrationsApi.md#create_integration_quickbook_sync) | **POST** /v1/integrations/quickbooks/sync | Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).
[**create_integration_slack_test**](IntegrationsApi.md#create_integration_slack_test) | **POST** /v1/integrations/slack/{id}/test | Post a test message to the chosen channel.
[**create_integration_supabase_connect_url**](IntegrationsApi.md#create_integration_supabase_connect_url) | **POST** /v1/integrations/supabase/connect-url | The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
[**create_integration_supabase_sync**](IntegrationsApi.md#create_integration_supabase_sync) | **POST** /v1/integrations/supabase/sync | Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
[**create_notification_integration**](IntegrationsApi.md#create_notification_integration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**create_notification_integration_test**](IntegrationsApi.md#create_notification_integration_test) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**create_notify_action**](IntegrationsApi.md#create_notify_action) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**create_print_mail_credential**](IntegrationsApi.md#create_print_mail_credential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**create_print_mail_credential_test**](IntegrationsApi.md#create_print_mail_credential_test) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**create_print_mail_credential_test_by_id**](IntegrationsApi.md#create_print_mail_credential_test_by_id) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**delete_crm_integration**](IntegrationsApi.md#delete_crm_integration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**delete_design_tool**](IntegrationsApi.md#delete_design_tool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**delete_discord**](IntegrationsApi.md#delete_discord) | **DELETE** /v1/discord | Disconnect your Discord account: alerts and store commands stop.
[**delete_discord_feed**](IntegrationsApi.md#delete_discord_feed) | **DELETE** /v1/discord/feeds/{id} | Turn off a store feed you set up in a Discord channel.
[**delete_email_provider**](IntegrationsApi.md#delete_email_provider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**delete_integration_linear**](IntegrationsApi.md#delete_integration_linear) | **DELETE** /v1/integrations/linear | Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
[**delete_integration_notion**](IntegrationsApi.md#delete_integration_notion) | **DELETE** /v1/integrations/notion | Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
[**delete_integration_quickbook**](IntegrationsApi.md#delete_integration_quickbook) | **DELETE** /v1/integrations/quickbooks | Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.
[**delete_integration_sentry**](IntegrationsApi.md#delete_integration_sentry) | **DELETE** /v1/integrations/sentry | Disconnect the store's Sentry integration (its tokens are deleted).
[**delete_integration_sentry_link**](IntegrationsApi.md#delete_integration_sentry_link) | **DELETE** /v1/integrations/sentry/links/{id} | Unlink one Sentry issue from its Crossly record.
[**delete_integration_slack**](IntegrationsApi.md#delete_integration_slack) | **DELETE** /v1/integrations/slack/{id} | Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
[**delete_integration_supabase**](IntegrationsApi.md#delete_integration_supabase) | **DELETE** /v1/integrations/supabase | Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
[**delete_notification_integration**](IntegrationsApi.md#delete_notification_integration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**delete_print_mail_credential**](IntegrationsApi.md#delete_print_mail_credential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**get_design_tool**](IntegrationsApi.md#get_design_tool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**get_discord**](IntegrationsApi.md#get_discord) | **GET** /v1/discord | Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.
[**get_integration**](IntegrationsApi.md#get_integration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**get_integration_linear**](IntegrationsApi.md#get_integration_linear) | **GET** /v1/integrations/linear | The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.
[**get_integration_notion**](IntegrationsApi.md#get_integration_notion) | **GET** /v1/integrations/notion | The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
[**get_integration_quickbook**](IntegrationsApi.md#get_integration_quickbook) | **GET** /v1/integrations/quickbooks | The store's QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.
[**get_integration_sentry**](IntegrationsApi.md#get_integration_sentry) | **GET** /v1/integrations/sentry | The store's Sentry integration: configured, install link, linked org and status.
[**get_integration_slack**](IntegrationsApi.md#get_integration_slack) | **GET** /v1/integrations/slack | The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.
[**get_integration_slack_channel**](IntegrationsApi.md#get_integration_slack_channel) | **GET** /v1/integrations/slack/{id}/channels | Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
[**get_integration_supabase**](IntegrationsApi.md#get_integration_supabase) | **GET** /v1/integrations/supabase | Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
[**get_print_mail_estimate**](IntegrationsApi.md#get_print_mail_estimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.
[**list_crm_integration_logs**](IntegrationsApi.md#list_crm_integration_logs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection's delivery log, newest first, paged; filter by status.
[**list_crm_integrations**](IntegrationsApi.md#list_crm_integrations) | **GET** /v1/crm/integrations | The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**list_integration_linear_issues**](IntegrationsApi.md#list_integration_linear_issues) | **GET** /v1/integrations/linear/issues | Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.
[**list_integration_linear_team_labels**](IntegrationsApi.md#list_integration_linear_team_labels) | **GET** /v1/integrations/linear/teams/{teamId}/labels | A Linear team's labels and the workspace's labels, for `labelIds`.
[**list_integration_linear_team_projects**](IntegrationsApi.md#list_integration_linear_team_projects) | **GET** /v1/integrations/linear/teams/{teamId}/projects | A Linear team's projects, for `projectId`.
[**list_integration_linear_teams**](IntegrationsApi.md#list_integration_linear_teams) | **GET** /v1/integrations/linear/teams | Teams in the connected Linear workspace, for `teamId`.
[**list_integration_notion_pages**](IntegrationsApi.md#list_integration_notion_pages) | **GET** /v1/integrations/notion/pages | The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
[**list_integration_quickbook_accounts**](IntegrationsApi.md#list_integration_quickbook_accounts) | **GET** /v1/integrations/quickbooks/accounts | The QuickBooks company's active accounts (id, name, type), for the account mapping.
[**list_integration_quickbook_docs**](IntegrationsApi.md#list_integration_quickbook_docs) | **GET** /v1/integrations/quickbooks/docs | Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with `cursor`.
[**list_integration_quickbook_tax_codes**](IntegrationsApi.md#list_integration_quickbook_tax_codes) | **GET** /v1/integrations/quickbooks/tax-codes | The QuickBooks company's tax codes (companies outside the US pick the exempt one every line carries).
[**list_integration_sentry_actions**](IntegrationsApi.md#list_integration_sentry_actions) | **GET** /v1/integrations/sentry/actions | The Sentry Alert Action log: each alert event Crossly acted on and what it did.
[**list_integration_sentry_links**](IntegrationsApi.md#list_integration_sentry_links) | **GET** /v1/integrations/sentry/links | Sentry issues linked to the store's listings, orders and workflow runs.
[**list_integration_supabase_projects**](IntegrationsApi.md#list_integration_supabase_projects) | **GET** /v1/integrations/supabase/projects | The connected Supabase account's projects (ref, name, region, status), to pick one.
[**list_notification_integrations**](IntegrationsApi.md#list_notification_integrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**list_print_mail_credentials**](IntegrationsApi.md#list_print_mail_credentials) | **GET** /v1/print-mail/credentials | The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**update_crm_integration**](IntegrationsApi.md#update_crm_integration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**update_design_tool**](IntegrationsApi.md#update_design_tool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**update_discord_alert**](IntegrationsApi.md#update_discord_alert) | **PATCH** /v1/discord/alerts | Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.
[**update_email_provider**](IntegrationsApi.md#update_email_provider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**update_integration_linear**](IntegrationsApi.md#update_integration_linear) | **PATCH** /v1/integrations/linear | Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).
[**update_integration_notion_page**](IntegrationsApi.md#update_integration_notion_page) | **PUT** /v1/integrations/notion/page | Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
[**update_integration_notion_setting**](IntegrationsApi.md#update_integration_notion_setting) | **PATCH** /v1/integrations/notion/settings | Turn the optional Crossly Listings database on or off.
[**update_integration_quickbook_setting**](IntegrationsApi.md#update_integration_quickbook_setting) | **PATCH** /v1/integrations/quickbooks/settings | Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.
[**update_integration_slack**](IntegrationsApi.md#update_integration_slack) | **PATCH** /v1/integrations/slack/{id} | Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).
[**update_integration_supabase_project**](IntegrationsApi.md#update_integration_supabase_project) | **PUT** /v1/integrations/supabase/project | Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
[**update_notification_integration**](IntegrationsApi.md#update_notification_integration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**update_print_mail_credential**](IntegrationsApi.md#update_print_mail_credential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).



## create_crm_integration

> crate::models::CreateCrmIntegrationResponse create_crm_integration(create_crm_integration_request)
Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_crm_integration_request** | Option<**CreateCrmIntegrationRequest**> |  |  |

### Return type

**crate::models::CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_crm_integration_test

> crate::models::CreateCrmIntegrationTestResponse create_crm_integration_test(id)
Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateCrmIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_design_tool_import

> crate::models::CreateDesignToolImportResponse create_design_tool_import(create_design_tool_import_request)
Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_design_tool_import_request** | Option<**CreateDesignToolImportRequest**> |  |  |

### Return type

**crate::models::CreateDesignToolImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_email_provider

> crate::models::CreateEmailProviderResponse create_email_provider(create_email_provider_request)
Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_email_provider_request** | Option<**CreateEmailProviderRequest**> |  |  |

### Return type

**crate::models::CreateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_email_provider_test

> crate::models::CreateEmailProviderTestResponse create_email_provider_test(id, create_email_provider_test_request)
Send a real test email through the sender; the result is one sanitized line.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_email_provider_test_request** | Option<**CreateEmailProviderTestRequest**> |  |  |

### Return type

**crate::models::CreateEmailProviderTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_email_provider_webhook_url

> crate::models::CreateEmailProviderWebhookUrlResponse create_email_provider_webhook_url(id)
Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateEmailProviderWebhookUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_linear_issue

> crate::models::CreateIntegrationLinearIssueResponse create_integration_linear_issue(create_integration_linear_issue_request)
Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_integration_linear_issue_request** | Option<**CreateIntegrationLinearIssueRequest**> |  |  |

### Return type

**crate::models::CreateIntegrationLinearIssueResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_notion_connect_url

> crate::models::IntegrationResponse create_integration_notion_connect_url()
The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_notion_sync

> crate::models::IntegrationResponse2 create_integration_notion_sync()
Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_quickbook_account_default

> crate::models::CreateIntegrationQuickbookStartResponse create_integration_quickbook_account_default()
Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateIntegrationQuickbookStartResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_quickbook_connect_url

> crate::models::IntegrationResponse create_integration_quickbook_connect_url()
Intuit's consent URL to open in a browser. Connecting lands on the QuickBooks settings page.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_quickbook_doc_repost

> crate::models::CreateIntegrationQuickbookDocRepostResponse create_integration_quickbook_doc_repost(id)
Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateIntegrationQuickbookDocRepostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_quickbook_start

> crate::models::CreateIntegrationQuickbookStartResponse create_integration_quickbook_start()
Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateIntegrationQuickbookStartResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_quickbook_sync

> crate::models::IntegrationResponse2 create_integration_quickbook_sync()
Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_slack_test

> crate::models::CreateIntegrationSlackTestResponse create_integration_slack_test(id)
Post a test message to the chosen channel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateIntegrationSlackTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_supabase_connect_url

> crate::models::IntegrationResponse create_integration_supabase_connect_url()
The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_integration_supabase_sync

> crate::models::IntegrationResponse2 create_integration_supabase_sync()
Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_notification_integration

> crate::models::CreateNotificationIntegrationResponse create_notification_integration(create_notification_integration_request)
Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_notification_integration_request** | **CreateNotificationIntegrationRequest** |  | [required] |

### Return type

**crate::models::CreateNotificationIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_notification_integration_test

> crate::models::CreateNotificationIntegrationTestResponse create_notification_integration_test(id)
Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateNotificationIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_notify_action

> crate::models::CreateNotifyActionResponse create_notify_action(token_object)
Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_object** | **TokenObject** |  | [required] |

### Return type

**crate::models::CreateNotifyActionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_print_mail_credential

> crate::models::CreatePrintMailCredentialResponse create_print_mail_credential(create_print_mail_credential_request)
Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_print_mail_credential_request** | Option<**CreatePrintMailCredentialRequest**> |  |  |

### Return type

**crate::models::CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_print_mail_credential_test

> crate::models::CreatePrintMailCredentialTestResponse create_print_mail_credential_test(create_print_mail_credential_test_request)
Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_print_mail_credential_test_request** | Option<**CreatePrintMailCredentialTestRequest**> |  |  |

### Return type

**crate::models::CreatePrintMailCredentialTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_print_mail_credential_test_by_id

> crate::models::CreatePrintMailCredentialTestByIdResponse create_print_mail_credential_test_by_id(id)
Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreatePrintMailCredentialTestByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_crm_integration

> crate::models::DeleteLiveClipResponse delete_crm_integration(id)
Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_design_tool

> crate::models::DeleteLiveClipResponse delete_design_tool(tool)
Disconnect Figma or Canva for the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tool** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_discord

> crate::models::DeleteDiscordResponse delete_discord()
Disconnect your Discord account: alerts and store commands stop.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::DeleteDiscordResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_discord_feed

> crate::models::DeleteLiveClipResponse delete_discord_feed(id)
Turn off a store feed you set up in a Discord channel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_email_provider

> crate::models::DeleteLiveClipResponse delete_email_provider(id)
Disconnect an email sender. The next newest becomes the default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_linear

> crate::models::DeleteIntegrationLinearResponse delete_integration_linear()
Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::DeleteIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_notion

> crate::models::IntegrationResponse3 delete_integration_notion()
Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_quickbook

> crate::models::IntegrationResponse3 delete_integration_quickbook()
Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_sentry

> crate::models::DeleteIntegrationSentryResponse delete_integration_sentry()
Disconnect the store's Sentry integration (its tokens are deleted).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::DeleteIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_sentry_link

> crate::models::SuccessResponse delete_integration_sentry_link(id)
Unlink one Sentry issue from its Crossly record.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_slack

> crate::models::OkResponse delete_integration_slack(id)
Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_integration_supabase

> crate::models::IntegrationResponse3 delete_integration_supabase()
Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_notification_integration

> crate::models::OkResponse delete_notification_integration(id)
Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_print_mail_credential

> crate::models::DeleteLiveClipResponse delete_print_mail_credential(id)
Remove a print and mail account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_design_tool

> crate::models::GetDesignToolResponse get_design_tool(tool)
Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tool** | **String** |  | [required] |

### Return type

**crate::models::GetDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_discord

> crate::models::GetDiscordResponse get_discord()
Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetDiscordResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration

> crate::models::GetIntegrationResponse get_integration()
Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_linear

> crate::models::GetIntegrationLinearResponse get_integration_linear()
The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_notion

> crate::models::IntegrationNotionResponse get_integration_notion()
The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_quickbook

> crate::models::GetIntegrationQuickbookResponse get_integration_quickbook()
The store's QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationQuickbookResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_sentry

> crate::models::GetIntegrationSentryResponse get_integration_sentry()
The store's Sentry integration: configured, install link, linked org and status.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_slack

> crate::models::GetIntegrationSlackResponse get_integration_slack()
The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_slack_channel

> crate::models::GetIntegrationSlackChannelResponse get_integration_slack_channel(id)
Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetIntegrationSlackChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_integration_supabase

> crate::models::GetIntegrationSupabaseResponse get_integration_supabase()
Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_print_mail_estimate

> crate::models::GetPrintMailEstimateResponse get_print_mail_estimate(lookbook_id, count, credential_id, format)
Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**lookbook_id** | **String** |  | [required] |
**count** | **f32** |  | [required] |
**credential_id** | Option<**String**> |  |  |
**format** | Option<**String**> |  |  |

### Return type

**crate::models::GetPrintMailEstimateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_crm_integration_logs

> crate::models::ListCrmIntegrationLogsResponse list_crm_integration_logs(id, page, page_size, status)
A CRM connection's delivery log, newest first, paged; filter by status.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |
**status** | Option<**String**> |  |  |

### Return type

**crate::models::ListCrmIntegrationLogsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_crm_integrations

> crate::models::ListCrmIntegrationsResponse list_crm_integrations()
The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListCrmIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_linear_issues

> crate::models::ListIntegrationLinearIssuesResponse list_integration_linear_issues(record_type, record_id, state, limit)
Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**record_type** | Option<**String**> |  |  |
**record_id** | Option<**String**> |  |  |
**state** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |

### Return type

**crate::models::ListIntegrationLinearIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_linear_team_labels

> crate::models::ListIntegrationLinearTeamLabelsResponse list_integration_linear_team_labels(team_id)
A Linear team's labels and the workspace's labels, for `labelIds`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**team_id** | **String** |  | [required] |

### Return type

**crate::models::ListIntegrationLinearTeamLabelsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_linear_team_projects

> crate::models::ListIntegrationQuickbookTaxCodesResponse list_integration_linear_team_projects(team_id)
A Linear team's projects, for `projectId`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**team_id** | **String** |  | [required] |

### Return type

**crate::models::ListIntegrationQuickbookTaxCodesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_linear_teams

> crate::models::ListIntegrationLinearTeamsResponse list_integration_linear_teams()
Teams in the connected Linear workspace, for `teamId`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationLinearTeamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_notion_pages

> crate::models::ListIntegrationNotionPagesResponse list_integration_notion_pages()
The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationNotionPagesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_quickbook_accounts

> crate::models::ListIntegrationQuickbookAccountsResponse list_integration_quickbook_accounts()
The QuickBooks company's active accounts (id, name, type), for the account mapping.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationQuickbookAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_quickbook_docs

> crate::models::ListIntegrationQuickbookDocsResponse list_integration_quickbook_docs(status, limit, cursor)
Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with `cursor`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**cursor** | Option<**String**> |  |  |

### Return type

**crate::models::ListIntegrationQuickbookDocsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_quickbook_tax_codes

> crate::models::ListIntegrationQuickbookTaxCodesResponse list_integration_quickbook_tax_codes()
The QuickBooks company's tax codes (companies outside the US pick the exempt one every line carries).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationQuickbookTaxCodesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_sentry_actions

> crate::models::ListIntegrationSentryActionsResponse list_integration_sentry_actions()
The Sentry Alert Action log: each alert event Crossly acted on and what it did.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationSentryActionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_sentry_links

> crate::models::ListIntegrationSentryLinksResponse list_integration_sentry_links(record_type, record_id, limit)
Sentry issues linked to the store's listings, orders and workflow runs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**record_type** | Option<**String**> |  |  |
**record_id** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |

### Return type

**crate::models::ListIntegrationSentryLinksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_integration_supabase_projects

> crate::models::ListIntegrationSupabaseProjectsResponse list_integration_supabase_projects()
The connected Supabase account's projects (ref, name, region, status), to pick one.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListIntegrationSupabaseProjectsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_notification_integrations

> crate::models::ListNotificationIntegrationsResponse list_notification_integrations()
Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListNotificationIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_print_mail_credentials

> crate::models::ListPrintMailCredentialsResponse list_print_mail_credentials()
The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListPrintMailCredentialsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_crm_integration

> crate::models::CreateCrmIntegrationResponse update_crm_integration(id, update_crm_integration_request)
Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_crm_integration_request** | Option<**UpdateCrmIntegrationRequest**> |  |  |

### Return type

**crate::models::CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_design_tool

> crate::models::UpdateDesignToolResponse update_design_tool(tool, token_object)
Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tool** | **String** |  | [required] |
**token_object** | Option<**TokenObject**> |  |  |

### Return type

**crate::models::UpdateDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_discord_alert

> crate::models::UpdateDiscordAlertResponse update_discord_alert(update_discord_alert_request)
Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_discord_alert_request** | Option<**UpdateDiscordAlertRequest**> |  |  |

### Return type

**crate::models::UpdateDiscordAlertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_email_provider

> crate::models::UpdateEmailProviderResponse update_email_provider(id, update_email_provider_request)
Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_email_provider_request** | Option<**UpdateEmailProviderRequest**> |  |  |

### Return type

**crate::models::UpdateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_linear

> crate::models::UpdateIntegrationLinearResponse update_integration_linear(update_integration_linear_request)
Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_integration_linear_request** | Option<**UpdateIntegrationLinearRequest**> |  |  |

### Return type

**crate::models::UpdateIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_notion_page

> crate::models::IntegrationNotionResponse update_integration_notion_page(update_integration_notion_page_request)
Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_integration_notion_page_request** | Option<**UpdateIntegrationNotionPageRequest**> |  |  |

### Return type

**crate::models::IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_notion_setting

> crate::models::IntegrationNotionResponse update_integration_notion_setting(update_integration_notion_setting_request)
Turn the optional Crossly Listings database on or off.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_integration_notion_setting_request** | Option<**UpdateIntegrationNotionSettingRequest**> |  |  |

### Return type

**crate::models::IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_quickbook_setting

> crate::models::GetIntegrationQuickbookResponse update_integration_quickbook_setting(update_integration_quickbook_setting_request)
Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_integration_quickbook_setting_request** | Option<**UpdateIntegrationQuickbookSettingRequest**> |  |  |

### Return type

**crate::models::GetIntegrationQuickbookResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_slack

> crate::models::UpdateIntegrationSlackResponse update_integration_slack(id, update_integration_slack_request)
Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_integration_slack_request** | Option<**UpdateIntegrationSlackRequest**> |  |  |

### Return type

**crate::models::UpdateIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_integration_supabase_project

> crate::models::GetIntegrationSupabaseResponse update_integration_supabase_project(update_integration_supabase_project_request)
Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_integration_supabase_project_request** | Option<**UpdateIntegrationSupabaseProjectRequest**> |  |  |

### Return type

**crate::models::GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_notification_integration

> crate::models::OkResponse update_notification_integration(id, update_notification_integration_request)
Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_notification_integration_request** | **UpdateNotificationIntegrationRequest** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_print_mail_credential

> crate::models::CreatePrintMailCredentialResponse update_print_mail_credential(id, update_print_mail_credential_request)
Change a print and mail account: label, return address, per-piece prices (cents per format).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_print_mail_credential_request** | Option<**UpdatePrintMailCredentialRequest**> |  |  |

### Return type

**crate::models::CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

