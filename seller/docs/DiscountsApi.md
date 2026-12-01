# \DiscountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_automatic_discount**](DiscountsApi.md#create_automatic_discount) | **POST** /v1/automatic-discounts | Create an automatic discount.
[**create_automatic_discount_preview**](DiscountsApi.md#create_automatic_discount_preview) | **POST** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
[**create_discount_code**](DiscountsApi.md#create_discount_code) | **POST** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
[**create_discount_code_generate**](DiscountsApi.md#create_discount_code_generate) | **POST** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
[**create_discount_code_pause_all**](DiscountsApi.md#create_discount_code_pause_all) | **POST** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
[**create_discount_code_status**](DiscountsApi.md#create_discount_code_status) | **POST** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code.
[**create_discount_gift_card**](DiscountsApi.md#create_discount_gift_card) | **POST** /v1/discounts/gift-cards | Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.
[**create_discount_gift_card_resend**](DiscountsApi.md#create_discount_gift_card_resend) | **POST** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
[**create_discount_gift_card_void**](DiscountsApi.md#create_discount_gift_card_void) | **POST** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
[**create_discount_holder**](DiscountsApi.md#create_discount_holder) | **POST** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
[**create_discount_offer_rule_send_now**](DiscountsApi.md#create_discount_offer_rule_send_now) | **POST** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).
[**create_discount_sale**](DiscountsApi.md#create_discount_sale) | **POST** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
[**create_discount_sale_end**](DiscountsApi.md#create_discount_sale_end) | **POST** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
[**create_promo_rule**](DiscountsApi.md#create_promo_rule) | **POST** /v1/promo-rules | Create a store promo rule.
[**create_promo_rule_preview**](DiscountsApi.md#create_promo_rule_preview) | **POST** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
[**create_promo_rule_status**](DiscountsApi.md#create_promo_rule_status) | **POST** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule.
[**delete_automatic_discount**](DiscountsApi.md#delete_automatic_discount) | **DELETE** /v1/automatic-discounts/{id} | Delete an automatic discount.
[**delete_discount_holder**](DiscountsApi.md#delete_discount_holder) | **DELETE** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns `{ ok }`.
[**delete_promo_rule**](DiscountsApi.md#delete_promo_rule) | **DELETE** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once.
[**get_discount_code**](DiscountsApi.md#get_discount_code) | **GET** /v1/discount-codes/{id} | One discount code with its rules and usage.
[**get_discount_code_share**](DiscountsApi.md#get_discount_code_share) | **GET** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.
[**get_discount_gift_card_setting**](DiscountsApi.md#get_discount_gift_card_setting) | **GET** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).
[**get_discount_holder**](DiscountsApi.md#get_discount_holder) | **GET** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given).
[**get_discount_offer_rule**](DiscountsApi.md#get_discount_offer_rule) | **GET** /v1/discounts/offer-rules | Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
[**get_promo_rule**](DiscountsApi.md#get_promo_rule) | **GET** /v1/promo-rules/{id} | One store promo rule.
[**list_automatic_discounts**](DiscountsApi.md#list_automatic_discounts) | **GET** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
[**list_discount_code_redemptions**](DiscountsApi.md#list_discount_code_redemptions) | **GET** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
[**list_discount_codes**](DiscountsApi.md#list_discount_codes) | **GET** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
[**list_discount_gift_cards**](DiscountsApi.md#list_discount_gift_cards) | **GET** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.
[**list_discount_holders**](DiscountsApi.md#list_discount_holders) | **GET** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
[**list_discount_offer_rule_activity**](DiscountsApi.md#list_discount_offer_rule_activity) | **GET** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (`page`, `pageSize`).
[**list_discount_sales**](DiscountsApi.md#list_discount_sales) | **GET** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.
[**list_promo_rules**](DiscountsApi.md#list_promo_rules) | **GET** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
[**update_automatic_discount**](DiscountsApi.md#update_automatic_discount) | **PUT** /v1/automatic-discounts/{id} | Replace an automatic discount.
[**update_discount_code**](DiscountsApi.md#update_discount_code) | **PATCH** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used.
[**update_discount_gift_card_setting**](DiscountsApi.md#update_discount_gift_card_setting) | **PUT** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.
[**update_discount_holder**](DiscountsApi.md#update_discount_holder) | **PUT** /v1/discounts/holders/{id} | Replace a Collection holders deal.
[**update_discount_offer_rule**](DiscountsApi.md#update_discount_offer_rule) | **PUT** /v1/discounts/offer-rules | Save the offer rules.
[**update_promo_rule**](DiscountsApi.md#update_promo_rule) | **PUT** /v1/promo-rules/{id} | Replace a store promo rule.



## create_automatic_discount

> crate::models::CreateAutomaticDiscountResponse create_automatic_discount(create_automatic_discount_request)
Create an automatic discount.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_automatic_discount_request** | **CreateAutomaticDiscountRequest** |  | [required] |

### Return type

**crate::models::CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_automatic_discount_preview

> crate::models::CreateAutomaticDiscountPreviewResponse create_automatic_discount_preview(create_automatic_discount_preview_request)
Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_automatic_discount_preview_request** | **CreateAutomaticDiscountPreviewRequest** |  | [required] |

### Return type

**crate::models::CreateAutomaticDiscountPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_code

> crate::models::DiscountCodeResponse create_discount_code(create_discount_code_request)
Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_discount_code_request** | **CreateDiscountCodeRequest** |  | [required] |

### Return type

**crate::models::DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_code_generate

> crate::models::CreateDiscountCodeGenerateResponse create_discount_code_generate(id, create_discount_code_generate_request)
Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_discount_code_generate_request** | **CreateDiscountCodeGenerateRequest** |  | [required] |

### Return type

**crate::models::CreateDiscountCodeGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_code_pause_all

> crate::models::CreateDiscountCodePauseAllResponse create_discount_code_pause_all(create_discount_code_pause_all_request)
Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_discount_code_pause_all_request** | **CreateDiscountCodePauseAllRequest** |  | [required] |

### Return type

**crate::models::CreateDiscountCodePauseAllResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_code_status

> crate::models::DiscountCodeResponse create_discount_code_status(id, create_promo_rule_status_request)
Pause, resume (active) or archive a discount code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_promo_rule_status_request** | **CreatePromoRuleStatusRequest** |  | [required] |

### Return type

**crate::models::DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_gift_card

> crate::models::DiscountGiftCardResponse create_discount_gift_card()
Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_gift_card_resend

> crate::models::DiscountGiftCardResponse create_discount_gift_card_resend(id)
Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_gift_card_void

> crate::models::DiscountGiftCardResponse create_discount_gift_card_void(id)
Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_holder

> crate::models::CreateDiscountHolderResponse create_discount_holder()
Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_offer_rule_send_now

> crate::models::CreateDiscountOfferRuleSendNowResponse create_discount_offer_rule_send_now()
Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).

Body `{ percentOff (1-50), expiresInHours? (1-168, default 48), message?, listingIds? }`. A listing whose offer would be under the seller's offer floor is skipped (`skipped`).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateDiscountOfferRuleSendNowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_sale

> crate::models::CreateDiscountSaleResponse create_discount_sale()
Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.

Body `{ name, discountType: \"percent\" | \"fixed_price\", percentOff? (1-75), fixedPriceCents?, startsAt?, endsAt, platforms?, filter?: { tagsAny?, labelsAny?, category?, minAgeDays?, maxAgeDays? }, floorCents? }`. Runs the store's sale workflow once (`runId`); the sale appears in GET /v1/discounts/sales a moment later and its prices go back when it ends. Only marketplaces whose prices can be put back take part.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateDiscountSaleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_discount_sale_end

> crate::models::CreateDiscountSaleEndResponse create_discount_sale_end(id)
End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateDiscountSaleEndResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_promo_rule

> crate::models::PromoRuleResponse create_promo_rule(create_promo_rule_request)
Create a store promo rule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_promo_rule_request** | **CreatePromoRuleRequest** |  | [required] |

### Return type

**crate::models::PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_promo_rule_preview

> crate::models::CreatePromoRulePreviewResponse create_promo_rule_preview(create_promo_rule_preview_request)
Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_promo_rule_preview_request** | **CreatePromoRulePreviewRequest** |  | [required] |

### Return type

**crate::models::CreatePromoRulePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_promo_rule_status

> crate::models::PromoRuleResponse create_promo_rule_status(id, create_promo_rule_status_request)
Pause, resume or archive a store promo rule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_promo_rule_status_request** | **CreatePromoRuleStatusRequest** |  | [required] |

### Return type

**crate::models::PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_automatic_discount

> crate::models::DeleteLiveClipResponse delete_automatic_discount(id)
Delete an automatic discount.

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


## delete_discount_holder

> crate::models::OkResponse delete_discount_holder(id)
Delete a Collection holders deal. Returns `{ ok }`.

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


## delete_promo_rule

> crate::models::DeleteLiveClipResponse delete_promo_rule(id)
Delete a store promo rule; carts stop getting it at once.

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


## get_discount_code

> crate::models::GetDiscountCodeResponse get_discount_code(id)
One discount code with its rules and usage.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetDiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_discount_code_share

> crate::models::GetDiscountCodeShareResponse get_discount_code_share(id)
The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetDiscountCodeShareResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_discount_gift_card_setting

> crate::models::GetDiscountGiftCardSettingResponse get_discount_gift_card_setting()
The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_discount_holder

> crate::models::GetDiscountHolderResponse get_discount_holder(id)
One Collection holders deal with its usage (uses, cents given).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_discount_offer_rule

> crate::models::GetDiscountOfferRuleResponse get_discount_offer_rule()
Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_promo_rule

> crate::models::PromoRuleResponse get_promo_rule(id)
One store promo rule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_automatic_discounts

> crate::models::ListAutomaticDiscountsResponse list_automatic_discounts(q, status, page, page_size)
Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListAutomaticDiscountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_code_redemptions

> crate::models::ListDiscountCodeRedemptionsResponse list_discount_code_redemptions(id, limit, offset)
A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**limit** | Option<**f32**> |  |  |
**offset** | Option<**f32**> |  |  |

### Return type

**crate::models::ListDiscountCodeRedemptionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_codes

> crate::models::ListDiscountCodesResponse list_discount_codes(q, status, page, page_size)
Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListDiscountCodesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_gift_cards

> crate::models::ListDiscountGiftCardsResponse list_discount_gift_cards()
The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListDiscountGiftCardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_holders

> crate::models::ListDiscountHoldersResponse list_discount_holders(q, status, page, page_size)
The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListDiscountHoldersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_offer_rule_activity

> crate::models::ListWorkflowRunsResponse list_discount_offer_rule_activity()
Run history of the offer-rule workflows (`page`, `pageSize`).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListWorkflowRunsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_discount_sales

> crate::models::ListDiscountSalesResponse list_discount_sales(status)
Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |

### Return type

**crate::models::ListDiscountSalesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_promo_rules

> crate::models::ListPromoRulesResponse list_promo_rules(archived)
Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**archived** | Option<**bool**> |  |  |

### Return type

**crate::models::ListPromoRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_automatic_discount

> crate::models::CreateAutomaticDiscountResponse update_automatic_discount(id, create_automatic_discount_request)
Replace an automatic discount.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_automatic_discount_request** | **CreateAutomaticDiscountRequest** |  | [required] |

### Return type

**crate::models::CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_discount_code

> crate::models::DiscountCodeResponse update_discount_code(id, update_discount_code_request)
Update a discount code. The code itself can be renamed only until it is first used.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_discount_code_request** | **UpdateDiscountCodeRequest** |  | [required] |

### Return type

**crate::models::DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_discount_gift_card_setting

> crate::models::GetDiscountGiftCardSettingResponse update_discount_gift_card_setting()
Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_discount_holder

> crate::models::CreateDiscountHolderResponse update_discount_holder(id)
Replace a Collection holders deal.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_discount_offer_rule

> crate::models::GetDiscountOfferRuleResponse update_discount_offer_rule()
Save the offer rules.

Body `{ bands: [{ minCents, maxCents|null, percentOff }], exclusions?: { nwt?, categories?, listedUnderHours?, labels?, skus? }, platforms: [{ platform, enabled, minPercent? }], followUps?: [{ afterDays, extraPercent }] (up to 2, within 7 days), minInterested? }`. Each marketplace's own minimum applies (Poshmark and Mercari 10%, eBay 5% to 50%, Crossly 1% to 50%); no offer goes under the seller's offer floor (net payout floor and break-even). Saved as one workflow per marketplace, active when enabled; their runs are in Automation run history.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_promo_rule

> crate::models::PromoRuleResponse update_promo_rule(id, create_promo_rule_request)
Replace a store promo rule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_promo_rule_request** | **CreatePromoRuleRequest** |  | [required] |

### Return type

**crate::models::PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

