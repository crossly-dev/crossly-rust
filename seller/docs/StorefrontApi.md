# \StorefrontApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_storefront_consignment_consignor**](StorefrontApi.md#create_storefront_consignment_consignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.
[**create_storefront_consignment_consignor_agreement**](StorefrontApi.md#create_storefront_consignment_consignor_agreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.
[**create_storefront_consignment_consignor_item**](StorefrontApi.md#create_storefront_consignment_consignor_item) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**create_storefront_consignment_consignor_payout**](StorefrontApi.md#create_storefront_consignment_consignor_payout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.
[**create_storefront_consignment_intake_accept**](StorefrontApi.md#create_storefront_consignment_intake_accept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.
[**create_storefront_consignment_intake_decline**](StorefrontApi.md#create_storefront_consignment_intake_decline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional `reason`.
[**create_storefront_consignment_item_resolve**](StorefrontApi.md#create_storefront_consignment_item_resolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**create_storefront_highlight**](StorefrontApi.md#create_storefront_highlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**create_storefront_highlight_item**](StorefrontApi.md#create_storefront_highlight_item) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**create_storefront_profile_suggest_shelve**](StorefrontApi.md#create_storefront_profile_suggest_shelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**create_storefront_review_import**](StorefrontApi.md#create_storefront_review_import) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**create_storefront_review_reply**](StorefrontApi.md#create_storefront_review_reply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**create_storefront_review_suggest_reply**](StorefrontApi.md#create_storefront_review_suggest_reply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**create_storefront_section**](StorefrontApi.md#create_storefront_section) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**create_storefront_site_post**](StorefrontApi.md#create_storefront_site_post) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**create_storefront_site_post_publish**](StorefrontApi.md#create_storefront_site_post_publish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**create_storefront_site_post_unpublish**](StorefrontApi.md#create_storefront_site_post_unpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**create_storefront_site_preview**](StorefrontApi.md#create_storefront_site_preview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**create_storefront_site_publish**](StorefrontApi.md#create_storefront_site_publish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**create_storefront_site_resolve**](StorefrontApi.md#create_storefront_site_resolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**create_storefront_site_starter**](StorefrontApi.md#create_storefront_site_starter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**create_storefront_site_suggest**](StorefrontApi.md#create_storefront_site_suggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**create_storefront_site_version_restore**](StorefrontApi.md#create_storefront_site_version_restore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**create_storefront_trade_site_publish**](StorefrontApi.md#create_storefront_trade_site_publish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**create_storefront_trade_site_resolve**](StorefrontApi.md#create_storefront_trade_site_resolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**create_storefront_trade_site_starter**](StorefrontApi.md#create_storefront_trade_site_starter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**create_storefront_trade_site_suggest**](StorefrontApi.md#create_storefront_trade_site_suggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**delete_storefront_highlight**](StorefrontApi.md#delete_storefront_highlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**delete_storefront_highlight_item**](StorefrontApi.md#delete_storefront_highlight_item) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**delete_storefront_section**](StorefrontApi.md#delete_storefront_section) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**delete_storefront_site_post**](StorefrontApi.md#delete_storefront_site_post) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**get_storefront**](StorefrontApi.md#get_storefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**get_storefront_consignment_consignor**](StorefrontApi.md#get_storefront_consignment_consignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.
[**get_storefront_consignment_consignor_statement**](StorefrontApi.md#get_storefront_consignment_consignor_statement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**get_storefront_consignment_needs_you**](StorefrontApi.md#get_storefront_consignment_needs_you) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**get_storefront_consignment_setting**](StorefrontApi.md#get_storefront_consignment_setting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**get_storefront_merch**](StorefrontApi.md#get_storefront_merch) | **GET** /v1/storefront/merch | Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**get_storefront_profile**](StorefrontApi.md#get_storefront_profile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**get_storefront_review_summary**](StorefrontApi.md#get_storefront_review_summary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**get_storefront_shipping**](StorefrontApi.md#get_storefront_shipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**get_storefront_site**](StorefrontApi.md#get_storefront_site) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**get_storefront_site_post**](StorefrontApi.md#get_storefront_site_post) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**get_storefront_trade_site**](StorefrontApi.md#get_storefront_trade_site) | **GET** /v1/storefront/trade-site | Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**list_storefront_consignment_consignors**](StorefrontApi.md#list_storefront_consignment_consignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).
[**list_storefront_consignment_intakes**](StorefrontApi.md#list_storefront_consignment_intakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.
[**list_storefront_highlights**](StorefrontApi.md#list_storefront_highlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**list_storefront_reviews**](StorefrontApi.md#list_storefront_reviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).
[**list_storefront_sections**](StorefrontApi.md#list_storefront_sections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**list_storefront_site_posts**](StorefrontApi.md#list_storefront_site_posts) | **GET** /v1/storefront/site/posts | Your website's Journal posts (drafts and published), newest change first.
[**list_storefront_site_versions**](StorefrontApi.md#list_storefront_site_versions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**list_storefront_story_archive**](StorefrontApi.md#list_storefront_story_archive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.
[**update_storefront**](StorefrontApi.md#update_storefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.
[**update_storefront_consignment_consignor**](StorefrontApi.md#update_storefront_consignment_consignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).
[**update_storefront_consignment_setting**](StorefrontApi.md#update_storefront_consignment_setting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.
[**update_storefront_highlight**](StorefrontApi.md#update_storefront_highlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null = use the first story).
[**update_storefront_highlight_item_order**](StorefrontApi.md#update_storefront_highlight_item_order) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**update_storefront_highlight_order**](StorefrontApi.md#update_storefront_highlight_order) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**update_storefront_profile**](StorefrontApi.md#update_storefront_profile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**update_storefront_review**](StorefrontApi.md#update_storefront_review) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.
[**update_storefront_section**](StorefrontApi.md#update_storefront_section) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**update_storefront_section_reorder**](StorefrontApi.md#update_storefront_section_reorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**update_storefront_shipping**](StorefrontApi.md#update_storefront_shipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**update_storefront_site_draft**](StorefrontApi.md#update_storefront_site_draft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**update_storefront_site_enabled**](StorefrontApi.md#update_storefront_site_enabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**update_storefront_site_post**](StorefrontApi.md#update_storefront_site_post) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**update_storefront_trade_site_draft**](StorefrontApi.md#update_storefront_trade_site_draft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**update_storefront_trade_site_enabled**](StorefrontApi.md#update_storefront_trade_site_enabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**update_storefront_trade_site_gating**](StorefrontApi.md#update_storefront_trade_site_gating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).



## create_storefront_consignment_consignor

> crate::models::CreateStorefrontConsignmentConsignorResponse create_storefront_consignment_consignor(create_storefront_consignment_consignor_request)
Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_consignment_consignor_request** | Option<**CreateStorefrontConsignmentConsignorRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_consignor_agreement

> crate::models::CreateStorefrontConsignmentConsignorAgreementResponse create_storefront_consignment_consignor_agreement(id, create_storefront_consignment_consignor_agreement_request)
A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_consignment_consignor_agreement_request** | Option<**CreateStorefrontConsignmentConsignorAgreementRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentConsignorAgreementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_consignor_item

> crate::models::DeleteLiveClipResponse create_storefront_consignment_consignor_item(id, list_vault_market_supply_declared_values_item)
Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**list_vault_market_supply_declared_values_item** | Option<**ListVaultMarketSupplyDeclaredValuesItem**> |  |  |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_consignor_payout

> crate::models::CreateStorefrontConsignmentConsignorPayoutResponse create_storefront_consignment_consignor_payout(id, create_storefront_consignment_consignor_payout_request)
Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_consignment_consignor_payout_request** | Option<**CreateStorefrontConsignmentConsignorPayoutRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentConsignorPayoutResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_intake_accept

> crate::models::CreateStorefrontConsignmentIntakeAcceptResponse create_storefront_consignment_intake_accept(id, create_storefront_consignment_intake_accept_request)
Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_consignment_intake_accept_request** | Option<**CreateStorefrontConsignmentIntakeAcceptRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentIntakeAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_intake_decline

> crate::models::CreateStorefrontConsignmentIntakeDeclineResponse create_storefront_consignment_intake_decline(id, create_storefront_consignment_intake_decline_request)
Decline a lot, with an optional `reason`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_consignment_intake_decline_request** | Option<**CreateStorefrontConsignmentIntakeDeclineRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentIntakeDeclineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_consignment_item_resolve

> crate::models::CreateStorefrontConsignmentItemResolveResponse create_storefront_consignment_item_resolve(id, create_storefront_consignment_item_resolve_request)
Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_consignment_item_resolve_request** | Option<**CreateStorefrontConsignmentItemResolveRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentItemResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_highlight

> crate::models::CreateStorefrontHighlightResponse create_storefront_highlight(create_storefront_highlight_request)
Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_highlight_request** | Option<**CreateStorefrontHighlightRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_highlight_item

> crate::models::StorefrontHighlightResponse create_storefront_highlight_item(id, create_storefront_highlight_item_request)
Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_highlight_item_request** | Option<**CreateStorefrontHighlightItemRequest**> |  |  |

### Return type

**crate::models::StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_profile_suggest_shelve

> crate::models::CreateStorefrontProfileSuggestShelveResponse create_storefront_profile_suggest_shelve()
Profile shelves proposed from your top tags and categories (not saved).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStorefrontProfileSuggestShelveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_review_import

> crate::models::CreateStorefrontReviewImportResponse create_storefront_review_import(create_storefront_review_import_request)
Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_review_import_request** | Option<**CreateStorefrontReviewImportRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontReviewImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_review_reply

> crate::models::UpdateStorefrontReviewResponse create_storefront_review_reply(id, body_request)
Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**body_request** | Option<**BodyRequest**> |  |  |

### Return type

**crate::models::UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_review_suggest_reply

> crate::models::CreateStorefrontReviewSuggestReplyResponse create_storefront_review_suggest_reply(id, create_storefront_review_suggest_reply_request)
Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_review_suggest_reply_request** | Option<**CreateStorefrontReviewSuggestReplyRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontReviewSuggestReplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_section

> crate::models::StorefrontSectionResponse create_storefront_section(create_storefront_section_request)
Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_section_request** | Option<**CreateStorefrontSectionRequest**> |  |  |

### Return type

**crate::models::StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_post

> crate::models::StorefrontSitePostResponse create_storefront_site_post(create_storefront_site_post_request)
Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_site_post_request** | Option<**CreateStorefrontSitePostRequest**> |  |  |

### Return type

**crate::models::StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_post_publish

> crate::models::StorefrontSitePostResponse create_storefront_site_post_publish(id)
Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_post_unpublish

> crate::models::StorefrontSitePostResponse create_storefront_site_post_unpublish(id)
Take a Journal post down (its draft is kept).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_preview

> crate::models::CreateStorefrontSitePreviewResponse create_storefront_site_preview()
Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStorefrontSitePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_publish

> crate::models::StorefrontResponse2 create_storefront_site_publish()
Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_resolve

> crate::models::CreateStorefrontSiteResolveResponse create_storefront_site_resolve()
The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_starter

> crate::models::StorefrontResponse2 create_storefront_site_starter()
Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_suggest

> crate::models::CreateStorefrontSiteSuggestResponse create_storefront_site_suggest()
Auto-build: website sections proposed from your top tags and categories (not saved).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_site_version_restore

> crate::models::StorefrontResponse3 create_storefront_site_version_restore(id)
Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_trade_site_publish

> crate::models::StorefrontResponse2 create_storefront_trade_site_publish(create_storefront_trade_site_publish_request)
Publish the trade site draft (a version is kept).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_trade_site_publish_request** | Option<**CreateStorefrontTradeSitePublishRequest**> |  |  |

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_trade_site_resolve

> crate::models::CreateStorefrontSiteResolveResponse create_storefront_trade_site_resolve(create_storefront_trade_site_resolve_request)
The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_trade_site_resolve_request** | Option<**CreateStorefrontTradeSiteResolveRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_trade_site_starter

> crate::models::StorefrontResponse2 create_storefront_trade_site_starter(create_storefront_trade_site_starter_request)
Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_storefront_trade_site_starter_request** | Option<**CreateStorefrontTradeSiteStarterRequest**> |  |  |

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_storefront_trade_site_suggest

> crate::models::CreateStorefrontSiteSuggestResponse create_storefront_trade_site_suggest()
Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_storefront_highlight

> crate::models::DeleteStoryResponse delete_storefront_highlight(id)
Delete a highlight and its saved stories. The original stories are unaffected.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_storefront_highlight_item

> crate::models::StorefrontHighlightResponse delete_storefront_highlight_item(id, item_id)
Remove one saved story from a highlight.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**item_id** | **String** |  | [required] |

### Return type

**crate::models::StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_storefront_section

> crate::models::DeleteLiveClipResponse delete_storefront_section(id)
Remove a section. Listings on a removed shelf stay live.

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


## delete_storefront_site_post

> crate::models::DeleteLiveClipResponse delete_storefront_site_post(id)
Delete a Journal post.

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


## get_storefront

> crate::models::GetStorefrontResponse get_storefront()
Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_consignment_consignor

> crate::models::GetStorefrontConsignmentConsignorResponse get_storefront_consignment_consignor(id)
One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_consignment_consignor_statement

> crate::models::GetStorefrontConsignmentConsignorStatementResponse get_storefront_consignment_consignor_statement(id, month)
A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**month** | **String** |  | [required] |

### Return type

**crate::models::GetStorefrontConsignmentConsignorStatementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_consignment_needs_you

> crate::models::GetStorefrontConsignmentNeedsYouResponse get_storefront_consignment_needs_you(limit)
What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**limit** | Option<**f32**> |  |  |

### Return type

**crate::models::GetStorefrontConsignmentNeedsYouResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_consignment_setting

> crate::models::GetStorefrontConsignmentSettingResponse get_storefront_consignment_setting()
Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_merch

> crate::models::GetStorefrontMerchResponse get_storefront_merch()
Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontMerchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_profile

> crate::models::GetStorefrontProfileResponse get_storefront_profile()
Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_review_summary

> crate::models::GetStorefrontReviewSummaryResponse get_storefront_review_summary()
The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontReviewSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_shipping

> crate::models::GetStorefrontShippingResponse get_storefront_shipping()
Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_site

> crate::models::StorefrontResponse3 get_storefront_site()
Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_site_post

> crate::models::StorefrontSitePostResponse get_storefront_site_post(id)
One Journal post: its draft, what is live, status and dates.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_storefront_trade_site

> crate::models::StorefrontResponse3 get_storefront_trade_site()
Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_consignment_consignors

> crate::models::ListStorefrontConsignmentConsignorsResponse list_storefront_consignment_consignors(q, status, owed, page, page_size)
Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**owed** | Option<**String**> | owed = something is owed to them right now. |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListStorefrontConsignmentConsignorsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_consignment_intakes

> crate::models::ListStorefrontConsignmentIntakesResponse list_storefront_consignment_intakes(status, page, page_size)
Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListStorefrontConsignmentIntakesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_highlights

> crate::models::ListStorefrontHighlightsResponse list_storefront_highlights()
Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_reviews

> crate::models::ListStorefrontReviewsResponse list_storefront_reviews(q, source, rating, reply, visibility, sort, page, page_size)
Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**source** | Option<**String**> | REVIEW_SOURCES, or all. |  |
**rating** | Option<**String**> |  |  |
**reply** | Option<**String**> | needs = no reply yet; replied = has one. |  |
**visibility** | Option<**String**> | shown = on the showcase; hidden = taken off it; featured = pinned. |  |
**sort** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListStorefrontReviewsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_sections

> crate::models::StorefrontResponse4 list_storefront_sections()
Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_site_posts

> crate::models::ListStorefrontSitePostsResponse list_storefront_site_posts()
Your website's Journal posts (drafts and published), newest change first.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListStorefrontSitePostsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_site_versions

> crate::models::ListStorefrontSiteVersionsResponse list_storefront_site_versions()
Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListStorefrontSiteVersionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_storefront_story_archive

> crate::models::ListStorefrontStoryArchiveResponse list_storefront_story_archive(before, limit)
Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**before** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |

### Return type

**crate::models::ListStorefrontStoryArchiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront

> crate::models::GetStorefrontResponse update_storefront(update_storefront_request)
Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_storefront_request** | Option<**UpdateStorefrontRequest**> |  |  |

### Return type

**crate::models::GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_consignment_consignor

> crate::models::CreateStorefrontConsignmentConsignorResponse update_storefront_consignment_consignor(id, update_storefront_consignment_consignor_request)
Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_storefront_consignment_consignor_request** | Option<**UpdateStorefrontConsignmentConsignorRequest**> |  |  |

### Return type

**crate::models::CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_consignment_setting

> crate::models::GetStorefrontConsignmentSettingResponse update_storefront_consignment_setting(update_storefront_consignment_setting_request)
Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_storefront_consignment_setting_request** | Option<**UpdateStorefrontConsignmentSettingRequest**> |  |  |

### Return type

**crate::models::GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_highlight

> crate::models::StorefrontHighlightResponse update_storefront_highlight(id, update_storefront_highlight_request)
Rename a highlight or change its cover (coverUrl null = use the first story).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_storefront_highlight_request** | Option<**UpdateStorefrontHighlightRequest**> |  |  |

### Return type

**crate::models::StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_highlight_item_order

> crate::models::StorefrontHighlightResponse update_storefront_highlight_item_order(id, create_sale_bulk_delete_request)
Set the order of a highlight’s saved stories: every item id, first to last.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_sale_bulk_delete_request** | Option<**CreateSaleBulkDeleteRequest**> |  |  |

### Return type

**crate::models::StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_highlight_order

> crate::models::ListStorefrontHighlightsResponse update_storefront_highlight_order(create_sale_bulk_delete_request)
Set the highlight order in one call: every highlight id, first to last.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_sale_bulk_delete_request** | Option<**CreateSaleBulkDeleteRequest**> |  |  |

### Return type

**crate::models::ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_profile

> crate::models::UpdateStorefrontProfileResponse update_storefront_profile()
Replace your shop profile (a complete ShopProfile). Saved straight away.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_review

> crate::models::UpdateStorefrontReviewResponse update_storefront_review(id, update_storefront_review_request)
Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_storefront_review_request** | Option<**UpdateStorefrontReviewRequest**> |  |  |

### Return type

**crate::models::UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_section

> crate::models::StorefrontSectionResponse update_storefront_section(id, update_storefront_section_request)
Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_storefront_section_request** | Option<**UpdateStorefrontSectionRequest**> |  |  |

### Return type

**crate::models::StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_section_reorder

> crate::models::StorefrontResponse4 update_storefront_section_reorder(create_sale_bulk_delete_request)
Set the section order in one atomic call: every section id, top to bottom.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_sale_bulk_delete_request** | **CreateSaleBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_shipping

> crate::models::GetStorefrontShippingResponse update_storefront_shipping(update_storefront_shipping_request)
Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_storefront_shipping_request** | **UpdateStorefrontShippingRequest** |  | [required] |

### Return type

**crate::models::GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_site_draft

> crate::models::StorefrontResponse2 update_storefront_site_draft()
Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_site_enabled

> crate::models::StorefrontResponse3 update_storefront_site_enabled()
Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_site_post

> crate::models::StorefrontSitePostResponse update_storefront_site_post(id, create_storefront_site_post_request)
Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_storefront_site_post_request** | Option<**CreateStorefrontSitePostRequest**> |  |  |

### Return type

**crate::models::StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_trade_site_draft

> crate::models::StorefrontResponse2 update_storefront_trade_site_draft(update_storefront_trade_site_draft_request)
Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_storefront_trade_site_draft_request** | Option<**UpdateStorefrontTradeSiteDraftRequest**> |  |  |

### Return type

**crate::models::StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_trade_site_enabled

> crate::models::StorefrontResponse3 update_storefront_trade_site_enabled(enabled_request)
Switch the trade site on (needs a publish first) or off.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**enabled_request** | Option<**EnabledRequest**> |  |  |

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_storefront_trade_site_gating

> crate::models::StorefrontResponse3 update_storefront_trade_site_gating(update_storefront_trade_site_gating_request)
Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_storefront_trade_site_gating_request** | Option<**UpdateStorefrontTradeSiteGatingRequest**> |  |  |

### Return type

**crate::models::StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

