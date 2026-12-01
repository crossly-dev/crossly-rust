# \ChannelInventoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_channel_account_setting**](ChannelInventoryApi.md#delete_channel_account_setting) | **DELETE** /v1/channel-accounts/{accountId}/settings | Reset a platform account's settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).
[**delete_channel_inventory**](ChannelInventoryApi.md#delete_channel_inventory) | **DELETE** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).
[**get_channel_account_default**](ChannelInventoryApi.md#get_channel_account_default) | **GET** /v1/channel-accounts/defaults | Get the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**get_channel_account_setting**](ChannelInventoryApi.md#get_channel_account_setting) | **GET** /v1/channel-accounts/{accountId}/settings | Get one platform account's inventory and restock settings in the store.
[**get_channel_inventory**](ChannelInventoryApi.md#get_channel_inventory) | **GET** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).
[**list_channel_accounts**](ChannelInventoryApi.md#list_channel_accounts) | **GET** /v1/channel-accounts | List every platform account of the store with its inventory and restock settings.
[**list_channel_inventory**](ChannelInventoryApi.md#list_channel_inventory) | **GET** /v1/channel-inventory | Deprecated alias of GET /api/v1/channel-accounts (removed next release).
[**update_channel_account_default**](ChannelInventoryApi.md#update_channel_account_default) | **PUT** /v1/channel-accounts/defaults | Set the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**update_channel_account_setting**](ChannelInventoryApi.md#update_channel_account_setting) | **PUT** /v1/channel-accounts/{accountId}/settings | Set a platform account's quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null = the store default) in the store (merge write).
[**update_channel_inventory**](ChannelInventoryApi.md#update_channel_inventory) | **PUT** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).



## delete_channel_account_setting

> crate::models::ListChannelAccountsItem delete_channel_account_setting(account_id)
Reset a platform account's settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_channel_inventory

> crate::models::ListChannelAccountsItem delete_channel_inventory(platform, slot)
Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**slot** | **i32** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_channel_account_default

> crate::models::GetChannelAccountDefaultResponse get_channel_account_default()
Get the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetChannelAccountDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_channel_account_setting

> crate::models::ListChannelAccountsItem get_channel_account_setting(account_id)
Get one platform account's inventory and restock settings in the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_channel_inventory

> crate::models::ListChannelAccountsItem get_channel_inventory(platform, slot)
Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**slot** | **i32** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_channel_accounts

> crate::models::ListChannelAccountsResponse list_channel_accounts()
List every platform account of the store with its inventory and restock settings.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_channel_inventory

> crate::models::ListChannelAccountsResponse list_channel_inventory()
Deprecated alias of GET /api/v1/channel-accounts (removed next release).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_channel_account_default

> crate::models::GetChannelAccountDefaultResponse update_channel_account_default(update_channel_account_default_request)
Set the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_channel_account_default_request** | **UpdateChannelAccountDefaultRequest** |  | [required] |

### Return type

**crate::models::GetChannelAccountDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_channel_account_setting

> crate::models::ListChannelAccountsItem update_channel_account_setting(account_id, update_channel_inventory_request)
Set a platform account's quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null = the store default) in the store (merge write).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**update_channel_inventory_request** | **UpdateChannelInventoryRequest** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_channel_inventory

> crate::models::ListChannelAccountsItem update_channel_inventory(platform, slot, update_channel_inventory_request)
Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**slot** | **i32** |  | [required] |
**update_channel_inventory_request** | **UpdateChannelInventoryRequest** |  | [required] |

### Return type

**crate::models::ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

