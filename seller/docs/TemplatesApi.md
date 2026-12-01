# \TemplatesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_me_template**](TemplatesApi.md#create_me_template) | **POST** /v1/me/templates | Create a template.
[**create_me_template_apply_bulk**](TemplatesApi.md#create_me_template_apply_bulk) | **POST** /v1/me/templates/{id}/apply-bulk | Apply a template to many listings.
[**create_me_template_import**](TemplatesApi.md#create_me_template_import) | **POST** /v1/me/templates/import | Bulk-create templates from an exported payload.
[**create_me_template_render**](TemplatesApi.md#create_me_template_render) | **POST** /v1/me/templates/{id}/render | Render a template's title + description against a context.
[**create_me_template_share**](TemplatesApi.md#create_me_template_share) | **POST** /v1/me/templates/{id}/share | Mint or return an existing share token for a template.
[**delete_me_template**](TemplatesApi.md#delete_me_template) | **DELETE** /v1/me/templates/{id} | Delete a template.
[**delete_me_template_share**](TemplatesApi.md#delete_me_template_share) | **DELETE** /v1/me/templates/{id}/share | Revoke a template share link.
[**get_me_template**](TemplatesApi.md#get_me_template) | **GET** /v1/me/templates/{id} | Fetch one template in full.
[**get_me_template_suggest**](TemplatesApi.md#get_me_template_suggest) | **GET** /v1/me/templates/suggest | The seller's default template for a category (no category: the default for all new listings).
[**get_public_template**](TemplatesApi.md#get_public_template) | **GET** /v1/public/templates/{token} | A shared template by its share token (public, no auth).
[**list_me_templates**](TemplatesApi.md#list_me_templates) | **GET** /v1/me/templates | List the seller's templates.
[**update_me_template**](TemplatesApi.md#update_me_template) | **PATCH** /v1/me/templates/{id} | Patch a template.



## create_me_template

> crate::models::ListMeTemplatesItem create_me_template(create_me_template_request)
Create a template.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_me_template_request** | **CreateMeTemplateRequest** |  | [required] |

### Return type

**crate::models::ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_me_template_apply_bulk

> crate::models::CreateMeTemplateApplyBulkResponse create_me_template_apply_bulk(id, create_me_template_apply_bulk_request)
Apply a template to many listings.

Writes the template into each listing in `ids` (up to 500, the caller's own). `mode` fill_empty (the default) fills only the fields a listing has no value for; overwrite replaces every field the template fills. Title and description render against each listing ({brand}, {size}, …) and are pushed to the marketplaces the listing is live on through a bulk job (`bulkJobId`); the other fields land on the listing and go out with its next publish or sync. Returns { matched, updated, unchanged, bulkJobId }.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_me_template_apply_bulk_request** | Option<**CreateMeTemplateApplyBulkRequest**> |  |  |

### Return type

**crate::models::CreateMeTemplateApplyBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_me_template_import

> crate::models::CreateMeTemplateImportResponse create_me_template_import()
Bulk-create templates from an exported payload.

Accepts one template object or an array of them. Entries that fail validation are SKIPPED rather than failing the batch — an import is usually someone else's export, and rejecting fifty good templates over one bad row helps nobody. The response reports how many landed, so a short count is visible rather than silent.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateMeTemplateImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_me_template_render

> crate::models::CreateMeTemplateRenderResponse create_me_template_render(id, create_me_template_render_request)
Render a template's title + description against a context.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_me_template_render_request** | Option<**CreateMeTemplateRenderRequest**> |  |  |

### Return type

**crate::models::CreateMeTemplateRenderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_me_template_share

> crate::models::TokenObject create_me_template_share(id)
Mint or return an existing share token for a template.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::TokenObject**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_me_template

> crate::models::OkResponse delete_me_template(id)
Delete a template.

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


## delete_me_template_share

> crate::models::SuccessResponse delete_me_template_share(id)
Revoke a template share link.

Clears the share token, so the public link stops resolving. The template itself is untouched. Sharing again mints a NEW token — the old link is dead for good, which is the point of revoking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_me_template

> crate::models::ListMeTemplatesItem get_me_template(id)
Fetch one template in full.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_me_template_suggest

> crate::models::GetMeTemplateSuggestResponse get_me_template_suggest()
The seller's default template for a category (no category: the default for all new listings).

Returns { template: null } rather than 404 when the seller has no default for that category — \"no default\" is a normal answer, not an error, and callers hydrate a form from it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetMeTemplateSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_public_template

> crate::models::GetPublicTemplateResponse get_public_template(token)
A shared template by its share token (public, no auth).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**crate::models::GetPublicTemplateResponse**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_me_templates

> crate::models::ListMeTemplatesResponse list_me_templates(scope, category)
List the seller's templates.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**scope** | Option<**String**> |  |  |
**category** | Option<**String**> |  |  |

### Return type

**crate::models::ListMeTemplatesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_me_template

> crate::models::ListMeTemplatesItem update_me_template(id, create_me_template_request)
Patch a template.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_me_template_request** | **CreateMeTemplateRequest** |  | [required] |

### Return type

**crate::models::ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

