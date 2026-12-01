# \MarketingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_marketing_campaign**](MarketingApi.md#create_marketing_campaign) | **POST** /v1/marketing/campaigns | Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
[**create_marketing_campaign_cancel**](MarketingApi.md#create_marketing_campaign_cancel) | **POST** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
[**create_marketing_campaign_preview**](MarketingApi.md#create_marketing_campaign_preview) | **POST** /v1/marketing/campaigns/preview | Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
[**create_marketing_campaign_preview_by_id**](MarketingApi.md#create_marketing_campaign_preview_by_id) | **POST** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.
[**create_marketing_campaign_send**](MarketingApi.md#create_marketing_campaign_send) | **POST** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
[**create_marketing_campaign_test**](MarketingApi.md#create_marketing_campaign_test) | **POST** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.
[**create_marketing_segment**](MarketingApi.md#create_marketing_segment) | **POST** /v1/marketing/segments | Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
[**create_marketing_segment_member**](MarketingApi.md#create_marketing_segment_member) | **POST** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.
[**create_marketing_segment_preview**](MarketingApi.md#create_marketing_segment_preview) | **POST** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.
[**create_marketing_subscriber**](MarketingApi.md#create_marketing_subscriber) | **POST** /v1/marketing/subscribers | Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
[**create_marketing_subscriber_import**](MarketingApi.md#create_marketing_subscriber_import) | **POST** /v1/marketing/subscribers/import | Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
[**create_marketing_subscriber_unsubscribe**](MarketingApi.md#create_marketing_subscriber_unsubscribe) | **POST** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
[**delete_marketing_campaign**](MarketingApi.md#delete_marketing_campaign) | **DELETE** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results.
[**delete_marketing_segment**](MarketingApi.md#delete_marketing_segment) | **DELETE** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked.
[**get_marketing_campaign**](MarketingApi.md#get_marketing_campaign) | **GET** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts.
[**get_marketing_segment**](MarketingApi.md#get_marketing_segment) | **GET** /v1/marketing/segments/{id} | One segment.
[**list_marketing_campaign_sends**](MarketingApi.md#list_marketing_campaign_sends) | **GET** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).
[**list_marketing_campaigns**](MarketingApi.md#list_marketing_campaigns) | **GET** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).
[**list_marketing_flows**](MarketingApi.md#list_marketing_flows) | **GET** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
[**list_marketing_segments**](MarketingApi.md#list_marketing_segments) | **GET** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count.
[**list_marketing_subscribers**](MarketingApi.md#list_marketing_subscribers) | **GET** /v1/marketing/subscribers | The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).
[**update_marketing_campaign**](MarketingApi.md#update_marketing_campaign) | **PUT** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
[**update_marketing_flow**](MarketingApi.md#update_marketing_flow) | **PUT** /v1/marketing/flows/{kind} | Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
[**update_marketing_segment**](MarketingApi.md#update_marketing_segment) | **PUT** /v1/marketing/segments/{id} | Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.
[**update_marketing_subscriber_tag**](MarketingApi.md#update_marketing_subscriber_tag) | **PUT** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).



## create_marketing_campaign

> crate::models::MarketingCampaignResponse create_marketing_campaign()
Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_campaign_cancel

> crate::models::MarketingCampaignResponse create_marketing_campaign_cancel(id)
Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_campaign_preview

> crate::models::CreateMarketingCampaignPreviewResponse create_marketing_campaign_preview(create_marketing_campaign_preview_request)
Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_marketing_campaign_preview_request** | Option<**CreateMarketingCampaignPreviewRequest**> |  |  |

### Return type

**crate::models::CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_campaign_preview_by_id

> crate::models::CreateMarketingCampaignPreviewResponse create_marketing_campaign_preview_by_id(id, create_marketing_campaign_preview_request)
Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_marketing_campaign_preview_request** | Option<**CreateMarketingCampaignPreviewRequest**> |  |  |

### Return type

**crate::models::CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_campaign_send

> crate::models::MarketingCampaignResponse create_marketing_campaign_send(id)
Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_campaign_test

> crate::models::CreateMarketingCampaignTestResponse create_marketing_campaign_test(id)
Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateMarketingCampaignTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_segment

> crate::models::MarketingSegmentResponse create_marketing_segment()
Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_segment_member

> crate::models::MarketingSegmentResponse create_marketing_segment_member(id)
Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_segment_preview

> crate::models::CreateMarketingSegmentPreviewResponse create_marketing_segment_preview()
Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateMarketingSegmentPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_subscriber

> crate::models::MarketingSubscriberResponse create_marketing_subscriber()
Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_subscriber_import

> crate::models::CreateMarketingSubscriberImportResponse create_marketing_subscriber_import()
Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateMarketingSubscriberImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_marketing_subscriber_unsubscribe

> crate::models::MarketingSubscriberResponse create_marketing_subscriber_unsubscribe(id)
Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_marketing_campaign

> delete_marketing_campaign(id)
Delete a draft or canceled campaign. A sent campaign keeps its results.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_marketing_segment

> delete_marketing_segment(id)
Delete a segment. A discount code kept to it stops applying until another segment is picked.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_marketing_campaign

> crate::models::MarketingCampaignResponse get_marketing_campaign(id)
One campaign: its content, audience, status and counts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_marketing_segment

> crate::models::MarketingSegmentResponse get_marketing_segment(id)
One segment.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_marketing_campaign_sends

> crate::models::ListMarketingCampaignSendsResponse list_marketing_campaign_sends(id)
The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListMarketingCampaignSendsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_marketing_campaigns

> crate::models::ListMarketingCampaignsResponse list_marketing_campaigns()
The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListMarketingCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_marketing_flows

> crate::models::ListMarketingFlowsResponse list_marketing_flows()
The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListMarketingFlowsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_marketing_segments

> crate::models::ListMarketingSegmentsResponse list_marketing_segments()
The store’s segments, newest first, each with its rules and last member count.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListMarketingSegmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_marketing_subscribers

> crate::models::ListMarketingSubscribersResponse list_marketing_subscribers()
The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListMarketingSubscribersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_marketing_campaign

> crate::models::MarketingCampaignResponse update_marketing_campaign(id)
Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_marketing_flow

> crate::models::UpdateMarketingFlowResponse update_marketing_flow(kind)
Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**kind** | **String** |  | [required] |

### Return type

**crate::models::UpdateMarketingFlowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_marketing_segment

> crate::models::MarketingSegmentResponse update_marketing_segment(id)
Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_marketing_subscriber_tag

> crate::models::MarketingSubscriberResponse update_marketing_subscriber_tag(id)
Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

