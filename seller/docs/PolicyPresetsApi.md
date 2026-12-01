# \PolicyPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_geo_location_check**](PolicyPresetsApi.md#create_geo_location_check) | **POST** /v1/geo/location-check | Check whether a shipping policy ships to an address.
[**create_policy_preset**](PolicyPresetsApi.md#create_policy_preset) | **POST** /v1/policy-presets | Create a return / shipping / payment / pricing policy preset.
[**create_policy_preset_duplicate**](PolicyPresetsApi.md#create_policy_preset_duplicate) | **POST** /v1/policy-presets/{id}/duplicate | Copy a policy preset (\"<name> (copy)\", never the default; a pricing copy applies nowhere yet).
[**delete_policy_preset**](PolicyPresetsApi.md#delete_policy_preset) | **DELETE** /v1/policy-presets/{id} | Delete a policy preset. Listings that used it switch to the default preset of its kind.
[**get_policy**](PolicyPresetsApi.md#get_policy) | **GET** /v1/policies | The store's shipping / return / payment policy presets by kind, with each kind's default (X-Storefront-Id, else the default store).
[**get_policy_general**](PolicyPresetsApi.md#get_policy_general) | **GET** /v1/policies/general | Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).
[**get_policy_preset**](PolicyPresetsApi.md#get_policy_preset) | **GET** /v1/policy-presets/{id} | One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace's own setting / default for that marketplace) with what each marketplace receives, and its history.
[**list_policy_preset_accounts**](PolicyPresetsApi.md#list_policy_preset_accounts) | **GET** /v1/policy-presets/accounts | The connected platform accounts a policy can apply to (\"Where this applies\").
[**list_policy_presets**](PolicyPresetsApi.md#list_policy_presets) | **GET** /v1/policy-presets | List the seller's return / shipping / payment / pricing policy presets (no kind = the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).
[**update_policy_general**](PolicyPresetsApi.md#update_policy_general) | **PUT** /v1/policies/general | Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.
[**update_policy_preset**](PolicyPresetsApi.md#update_policy_preset) | **PATCH** /v1/policy-presets/{id} | Update a policy preset.
[**update_policy_preset_application**](PolicyPresetsApi.md#update_policy_preset_application) | **PUT** /v1/policy-presets/{id}/applications | Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace's own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).



## create_geo_location_check

> crate::models::CreateGeoLocationCheckResponse create_geo_location_check(create_geo_location_check_request)
Check whether a shipping policy ships to an address.

Pass an unsaved `policy` draft or a `presetId` (neither = your default shipping policy), an `address`, and optionally `consolidateVia` (a ship-together hub). Returns `ships`, and when it does not: `reason`, `stage` (buyer | hub), `message` and the deciding `rule`. `partial` means a fuller address (state, ZIP) could change the answer. A draft that is not a valid shipping policy is a 422; a presetId that is not yours is a 404.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_geo_location_check_request** | **CreateGeoLocationCheckRequest** |  | [required] |

### Return type

**crate::models::CreateGeoLocationCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_policy_preset

> crate::models::CreatePolicyPresetResponse create_policy_preset(create_policy_preset_request)
Create a return / shipping / payment / pricing policy preset.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_policy_preset_request** | **CreatePolicyPresetRequest** |  | [required] |

### Return type

**crate::models::CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_policy_preset_duplicate

> crate::models::ListPolicyPresetsItem create_policy_preset_duplicate(id)
Copy a policy preset (\"<name> (copy)\", never the default; a pricing copy applies nowhere yet).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListPolicyPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_policy_preset

> crate::models::DeletePolicyPresetResponse delete_policy_preset(id)
Delete a policy preset. Listings that used it switch to the default preset of its kind.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeletePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_policy

> crate::models::GetPolicyResponse get_policy()
The store's shipping / return / payment policy presets by kind, with each kind's default (X-Storefront-Id, else the default store).

Pass a preset `id` as `policies.shippingPresetId` / `returnPresetId` / `paymentPresetId` on POST or PATCH /v1/listings (null = the marketplace's own default). A kind you omit uses `defaultPresetId`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_policy_general

> crate::models::GetPolicyGeneralResponse get_policy_general()
Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetPolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_policy_preset

> crate::models::GetPolicyPresetResponse get_policy_preset(id)
One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace's own setting / default for that marketplace) with what each marketplace receives, and its history.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetPolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_policy_preset_accounts

> crate::models::ListPolicyPresetAccountsResponse list_policy_preset_accounts()
The connected platform accounts a policy can apply to (\"Where this applies\").

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListPolicyPresetAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_policy_presets

> crate::models::ListPolicyPresetsResponse list_policy_presets(kind)
List the seller's return / shipping / payment / pricing policy presets (no kind = the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**kind** | Option<**String**> |  |  |

### Return type

**crate::models::ListPolicyPresetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_policy_general

> crate::models::UpdatePolicyGeneralResponse update_policy_general(update_policy_general_request)
Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_policy_general_request** | **UpdatePolicyGeneralRequest** |  | [required] |

### Return type

**crate::models::UpdatePolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_policy_preset

> crate::models::CreatePolicyPresetResponse update_policy_preset(id, update_policy_preset_request)
Update a policy preset.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_policy_preset_request** | **UpdatePolicyPresetRequest** |  | [required] |

### Return type

**crate::models::CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_policy_preset_application

> crate::models::UpdatePolicyPresetApplicationResponse update_policy_preset_application(id, update_policy_preset_application_request)
Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace's own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_policy_preset_application_request** | **UpdatePolicyPresetApplicationRequest** |  | [required] |

### Return type

**crate::models::UpdatePolicyPresetApplicationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

