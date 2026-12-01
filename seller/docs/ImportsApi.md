# \ImportsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_import**](ImportsApi.md#create_import) | **POST** /v1/imports | Start a bulk-import job for an existing platform connection.
[**create_import_competitor**](ImportsApi.md#create_import_competitor) | **POST** /v1/imports/competitor | Import a CSV exported from Vendoo, List Perfectly, Crosslist, Nifty or PrimeLister. Each row is will_create / will_merge (SKU on file) / already_in (its marketplace link is already one of your listings) / over_limit / problem; marketplace links become already-listed records, never relists. Pass dryRun to preview.
[**get_import**](ImportsApi.md#get_import) | **GET** /v1/imports/{id} | Get one import job.
[**get_import_site**](ImportsApi.md#get_import_site) | **GET** /v1/imports/sites | Which sites (eBay marketplaces) an account's listings are on, with counts — to choose what an import brings in.
[**list_imports**](ImportsApi.md#list_imports) | **GET** /v1/imports | List bulk-import jobs.



## create_import

> crate::models::CreateImportResponse create_import(create_import_request)
Start a bulk-import job for an existing platform connection.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_import_request** | **CreateImportRequest** |  | [required] |

### Return type

**crate::models::CreateImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_import_competitor

> crate::models::CreateImportCompetitorResponse create_import_competitor(create_import_competitor_request)
Import a CSV exported from Vendoo, List Perfectly, Crosslist, Nifty or PrimeLister. Each row is will_create / will_merge (SKU on file) / already_in (its marketplace link is already one of your listings) / over_limit / problem; marketplace links become already-listed records, never relists. Pass dryRun to preview.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_import_competitor_request** | **CreateImportCompetitorRequest** |  | [required] |

### Return type

**crate::models::CreateImportCompetitorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_import

> crate::models::ListImportsItem get_import(id)
Get one import job.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListImportsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_import_site

> crate::models::GetImportSiteResponse get_import_site(platform)
Which sites (eBay marketplaces) an account's listings are on, with counts — to choose what an import brings in.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | Option<**String**> | Default ebay. |  |

### Return type

**crate::models::GetImportSiteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_imports

> crate::models::ListImportsResponse list_imports()
List bulk-import jobs.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListImportsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

