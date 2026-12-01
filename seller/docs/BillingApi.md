# \BillingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_billing_upgrade**](BillingApi.md#create_billing_upgrade) | **POST** /v1/billing/upgrade | Start an upgrade of a store's plan.
[**get_billing_usage**](BillingApi.md#get_billing_usage) | **GET** /v1/billing/usage | A store's plan and its usage against the plan's limits (used of limit, per metered limit).
[**get_billing_usage_policy**](BillingApi.md#get_billing_usage_policy) | **GET** /v1/billing/usage-policy | A store's usage policy: what happens at 100% of a monthly plan limit.
[**list_billing_app_allowances**](BillingApi.md#list_billing_app_allowances) | **GET** /v1/billing/app-allowances | Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).
[**list_billing_invoices**](BillingApi.md#list_billing_invoices) | **GET** /v1/billing/invoices | List a store's plan invoices, newest first, with search and filters.
[**list_billing_plans**](BillingApi.md#list_billing_plans) | **GET** /v1/billing/plans | List the plans with their prices, limits and features.
[**update_billing_usage_policy**](BillingApi.md#update_billing_usage_policy) | **PUT** /v1/billing/usage-policy | Set a store's usage policy: what happens at 100% of a monthly plan limit.



## create_billing_upgrade

> crate::models::CreateBillingUpgradeResponse create_billing_upgrade(create_billing_upgrade_request)
Start an upgrade of a store's plan.

Returns a Stripe Checkout URL. Nothing is charged by this call — a person completes the payment. Downgrades and cancellation are not available to a token at all; they stay with the account owner. Every store has its own plan: the store is `X-Storefront-Id` (omitted: the default store). A store already on a plan answers 409 (change it in Billing); a store sharing a grandfathered plan can pass `separate: true` to take its own.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_billing_upgrade_request** | **CreateBillingUpgradeRequest** |  | [required] |

### Return type

**crate::models::CreateBillingUpgradeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_billing_usage

> crate::models::GetBillingUsageResponse get_billing_usage()
A store's plan and its usage against the plan's limits (used of limit, per metered limit).

The store is `X-Storefront-Id` (omitted: the default store). `pooled` is true when one plan covers several stores and its limits are shared by them; `used` is then the sum across those stores. A null `limit` means no cap. `upgradeTier` is the cheapest plan that raises a limit; `resetsAt` is when a monthly count starts again (null for a standing count). A teammate's token needs a billing grant on that store.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBillingUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_billing_usage_policy

> crate::models::GetBillingUsagePolicyResponse get_billing_usage_policy()
A store's usage policy: what happens at 100% of a monthly plan limit.

`atLimit` is `notify` (tell me only, the default) or `pause_low_priority` (workflows tagged `low-priority` wait until the monthly count resets or the limit goes up). `pausedUntil` is set while they are held, with the limit that caused it in `pausedBy`. The store is `X-Storefront-Id` (omitted: the default store).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_billing_app_allowances

> crate::models::ListBillingAppAllowancesResponse list_billing_app_allowances()
Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).

Staff can let an OAuth app list above a seller's plan, counted apart from the plan's itemsPerMonth and only on the allowance's platforms. `label` is the sentence to show (12 of 10,000 managed by Infinity; ... this month via Infinity (resets Dec 1); or counts toward your plan for limitMode shared).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBillingAppAllowancesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_billing_invoices

> crate::models::ListBillingInvoicesResponse list_billing_invoices(cursor, status, from, to, min, max, q, limit)
List a store's plan invoices, newest first, with search and filters.

The store is `X-Storefront-Id` (omitted: the default store). Filters: `status`, `from`/`to` (YYYY-MM-DD, inclusive, UTC), `min`/`max` (amount in cents), `q` (part of the invoice number). Paged by `cursor`: pass `pagination.nextCursor` (also in `meta.nextCursor`) of the previous page; null means the last page. Amounts are cents in `currency`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cursor** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**from** | Option<**String**> |  |  |
**to** | Option<**String**> |  |  |
**min** | Option<**i32**> |  |  |
**max** | Option<**i32**> |  |  |
**q** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |[default to 25]

### Return type

**crate::models::ListBillingInvoicesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_billing_plans

> crate::models::ListBillingPlansResponse list_billing_plans()
List the plans with their prices, limits and features.

Prices are the Stripe Prices checkout charges (whole USD). A null limit means no cap.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBillingPlansResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_billing_usage_policy

> crate::models::GetBillingUsagePolicyResponse update_billing_usage_policy(update_billing_usage_policy_request)
Set a store's usage policy: what happens at 100% of a monthly plan limit.

`notify` tells the seller only (75%, 90% and 100% notices and the `billing.usage_threshold` event); `pause_low_priority` also holds workflows tagged `low-priority` until the count resets on the 1st or the limit goes up. Switching to `notify` releases a hold at once. The store is `X-Storefront-Id`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_billing_usage_policy_request** | **UpdateBillingUsagePolicyRequest** |  | [required] |

### Return type

**crate::models::GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

