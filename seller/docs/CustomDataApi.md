# \CustomDataApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_custom_channel**](CustomDataApi.md#create_custom_channel) | **POST** /v1/custom-channels | Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.
[**create_custom_field**](CustomDataApi.md#create_custom_field) | **POST** /v1/custom-fields | Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.
[**delete_custom_channel**](CustomDataApi.md#delete_custom_channel) | **DELETE** /v1/custom-channels/{id} | Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.
[**delete_custom_field**](CustomDataApi.md#delete_custom_field) | **DELETE** /v1/custom-fields/{id} | Remove a custom field and every listing’s value of it.
[**get_custom_channel**](CustomDataApi.md#get_custom_channel) | **GET** /v1/custom-channels/{id} | Get one custom channel of the store.
[**get_custom_field**](CustomDataApi.md#get_custom_field) | **GET** /v1/custom-fields/{id} | Get one custom listing field of the store.
[**get_listing_custom_data**](CustomDataApi.md#get_listing_custom_data) | **GET** /v1/listings/{id}/custom-data | A listing's custom data: its status on each of its store's custom channels (null = not on it) and its custom field values by key.
[**list_custom_channels**](CustomDataApi.md#list_custom_channels) | **GET** /v1/custom-channels | List the store's custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its `custom:<id>` platform key.
[**list_custom_fields**](CustomDataApi.md#list_custom_fields) | **GET** /v1/custom-fields | List the store's custom listing fields in form order: key (the `cf` filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.
[**update_custom_channel**](CustomDataApi.md#update_custom_channel) | **PATCH** /v1/custom-channels/{id} | Rename a custom channel or change its colour or URL template.
[**update_custom_field**](CustomDataApi.md#update_custom_field) | **PATCH** /v1/custom-fields/{id} | Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.
[**update_listing_custom_channel**](CustomDataApi.md#update_listing_custom_channel) | **PUT** /v1/listings/{id}/custom-channels/{channelId} | Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.
[**update_listing_custom_field**](CustomDataApi.md#update_listing_custom_field) | **PUT** /v1/listings/{id}/custom-fields | Set a listing's custom field values by key; null or an empty string clears one. Keys not sent are kept.



## create_custom_channel

> crate::models::CustomChannelResponse create_custom_channel()
Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_custom_field

> crate::models::CustomFieldResponse create_custom_field()
Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_custom_channel

> crate::models::DeleteCustomChannelResponse delete_custom_channel(id)
Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteCustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_custom_field

> crate::models::DeleteCustomFieldResponse delete_custom_field(id)
Remove a custom field and every listing’s value of it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteCustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_custom_channel

> crate::models::CustomChannelResponse get_custom_channel(id)
Get one custom channel of the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_custom_field

> crate::models::CustomFieldResponse get_custom_field(id)
Get one custom listing field of the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_custom_data

> crate::models::GetListingCustomDataResponse get_listing_custom_data(id)
A listing's custom data: its status on each of its store's custom channels (null = not on it) and its custom field values by key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetListingCustomDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_custom_channels

> crate::models::ListCustomChannelsResponse list_custom_channels()
List the store's custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its `custom:<id>` platform key.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListCustomChannelsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_custom_fields

> crate::models::ListCustomFieldsResponse list_custom_fields()
List the store's custom listing fields in form order: key (the `cf` filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListCustomFieldsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_custom_channel

> crate::models::CustomChannelResponse update_custom_channel(id)
Rename a custom channel or change its colour or URL template.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_custom_field

> crate::models::CustomFieldResponse update_custom_field(id)
Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CustomFieldResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_custom_channel

> crate::models::UpdateListingCustomChannelResponse update_listing_custom_channel(id, channel_id)
Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**channel_id** | **String** |  | [required] |

### Return type

**crate::models::UpdateListingCustomChannelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_custom_field

> crate::models::GetListingCustomDataResponse update_listing_custom_field(id)
Set a listing's custom field values by key; null or an empty string clears one. Keys not sent are kept.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetListingCustomDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

