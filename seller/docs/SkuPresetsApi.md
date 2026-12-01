# \SkuPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_sku_preset**](SkuPresetsApi.md#create_sku_preset) | **POST** /v1/sku-presets | Create a named SKU preset in the store (optionally the default).
[**create_sku_preset_preview**](SkuPresetsApi.md#create_sku_preset_preview) | **POST** /v1/sku-presets/preview | Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.
[**delete_sku_preset**](SkuPresetsApi.md#delete_sku_preset) | **DELETE** /v1/sku-presets/{id} | Delete a SKU preset of the store.
[**get_sku_preset**](SkuPresetsApi.md#get_sku_preset) | **GET** /v1/sku-presets/{id} | Get one SKU preset of the store.
[**list_sku_presets**](SkuPresetsApi.md#list_sku_presets) | **GET** /v1/sku-presets | List the store's SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).
[**update_sku_preset**](SkuPresetsApi.md#update_sku_preset) | **PATCH** /v1/sku-presets/{id} | Rename a SKU preset, change its template, or make it the store's default.
[**update_sku_preset_default**](SkuPresetsApi.md#update_sku_preset_default) | **PUT** /v1/sku-presets/default | Choose the store's default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).



## create_sku_preset

> crate::models::ListSkuPresetsItem create_sku_preset(create_sku_preset_request)
Create a named SKU preset in the store (optionally the default).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_sku_preset_request** | **CreateSkuPresetRequest** |  | [required] |

### Return type

**crate::models::ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_sku_preset_preview

> crate::models::CreateSkuPresetPreviewResponse create_sku_preset_preview(create_sku_preset_preview_request)
Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_sku_preset_preview_request** | **CreateSkuPresetPreviewRequest** |  | [required] |

### Return type

**crate::models::CreateSkuPresetPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_sku_preset

> crate::models::DeleteSkuPresetResponse delete_sku_preset(id)
Delete a SKU preset of the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteSkuPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_sku_preset

> crate::models::ListSkuPresetsItem get_sku_preset(id)
Get one SKU preset of the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_sku_presets

> crate::models::ListSkuPresetsResponse list_sku_presets()
List the store's SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListSkuPresetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_sku_preset

> crate::models::ListSkuPresetsItem update_sku_preset(id, update_sku_preset_request)
Rename a SKU preset, change its template, or make it the store's default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_sku_preset_request** | **UpdateSkuPresetRequest** |  | [required] |

### Return type

**crate::models::ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_sku_preset_default

> crate::models::UpdateSkuPresetDefaultResponse update_sku_preset_default(update_sku_preset_default_request)
Choose the store's default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_sku_preset_default_request** | **UpdateSkuPresetDefaultRequest** |  | [required] |

### Return type

**crate::models::UpdateSkuPresetDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

