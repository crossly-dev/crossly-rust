# \StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_store_setting_copy**](StoreSettingsApi.md#create_store_setting_copy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**create_store_setting_import**](StoreSettingsApi.md#create_store_setting_import) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**create_store_setting_import_preview**](StoreSettingsApi.md#create_store_setting_import_preview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**get_store_setting_copy_preview**](StoreSettingsApi.md#get_store_setting_copy_preview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**get_store_setting_export**](StoreSettingsApi.md#get_store_setting_export) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.



## create_store_setting_copy

> crate::models::CreateStoreSettingCopyResponse create_store_setting_copy(create_store_setting_copy_request)
Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_store_setting_copy_request** | **CreateStoreSettingCopyRequest** |  | [required] |

### Return type

**crate::models::CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_store_setting_import

> crate::models::CreateStoreSettingImportResponse create_store_setting_import(create_store_setting_import_request)
Import a settings file (from the export) into one of your stores.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_store_setting_import_request** | **CreateStoreSettingImportRequest** |  | [required] |

### Return type

**crate::models::CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_store_setting_import_preview

> crate::models::CreateStoreSettingImportResponse create_store_setting_import_preview(create_store_setting_import_request)
Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_store_setting_import_request** | **CreateStoreSettingImportRequest** |  | [required] |

### Return type

**crate::models::CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_setting_copy_preview

> crate::models::CreateStoreSettingCopyResponse get_store_setting_copy_preview(from_storefront_id, to_storefront_ids, families, mode)
Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**from_storefront_id** | **String** |  | [required] |
**to_storefront_ids** | **String** | Target store ids, comma-separated (at most 50). | [required] |
**families** | Option<**String**> | Comma-separated groups, or 'all' (default). |  |
**mode** | Option<**String**> |  |  |[default to merge]

### Return type

**crate::models::CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_setting_export

> crate::models::GetStoreSettingExportResponse get_store_setting_export(storefront_id, families)
Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**storefront_id** | **String** |  | [required] |
**families** | Option<**String**> | Comma-separated groups, or 'all' (default). |  |

### Return type

**crate::models::GetStoreSettingExportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

