# \AIApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_ai_categorize**](AIApi.md#create_ai_categorize) | **POST** /v1/ai/categorize | Taxonomy guess from a single image URL.
[**create_ai_categorize_from_image**](AIApi.md#create_ai_categorize_from_image) | **POST** /v1/ai/categorize-from-image | Taxonomy guess from a single base64 image.
[**create_ai_copy**](AIApi.md#create_ai_copy) | **POST** /v1/ai/copy | Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.
[**create_ai_enhance_description**](AIApi.md#create_ai_enhance_description) | **POST** /v1/ai/enhance-description | SEO-rewrite a listing description.
[**create_ai_enhance_listing**](AIApi.md#create_ai_enhance_listing) | **POST** /v1/ai/enhance-listing | Rewrite title + description + tags in one call.
[**create_ai_enhance_title**](AIApi.md#create_ai_enhance_title) | **POST** /v1/ai/enhance-title | SEO-rewrite a listing title.
[**create_ai_extract_receipt**](AIApi.md#create_ai_extract_receipt) | **POST** /v1/ai/extract-receipt | Structured data extraction from a receipt photo.
[**create_ai_generate_listing**](AIApi.md#create_ai_generate_listing) | **POST** /v1/ai/generate-listing | Generate full listing fields from up to 4 image URLs.
[**create_ai_help**](AIApi.md#create_ai_help) | **POST** /v1/ai/help | In-app help Q&A grounded in supplied docs.
[**create_ai_key**](AIApi.md#create_ai_key) | **POST** /v1/ai/keys | Connect an AI provider key to the store, with scopes and priority.
[**create_ai_key_test**](AIApi.md#create_ai_key_test) | **POST** /v1/ai/keys/test | Test an AI provider key before saving it.
[**create_ai_key_test_by_id**](AIApi.md#create_ai_key_test_by_id) | **POST** /v1/ai/keys/{id}/test | Re-test a saved AI key.
[**create_ai_magic_listing**](AIApi.md#create_ai_magic_listing) | **POST** /v1/ai/magic-listing | Generate full listing fields from base64 photos.
[**create_ai_test_key**](AIApi.md#create_ai_test_key) | **POST** /v1/ai/test-key | Live-ping a candidate BYO-key.
[**create_listing_ai_image**](AIApi.md#create_listing_ai_image) | **POST** /v1/listings/ai-image | Generate a listing photo with the caller's own image-provider key; the result is marked AI-generated.
[**create_listing_ai_image_prompt**](AIApi.md#create_listing_ai_image_prompt) | **POST** /v1/listings/ai-image/prompt | Build the AI product-photo prompt for a listing (no image is generated).
[**delete_ai_key**](AIApi.md#delete_ai_key) | **DELETE** /v1/ai/key | Remove the store's BYO-key for a provider.
[**delete_ai_key_by_id**](AIApi.md#delete_ai_key_by_id) | **DELETE** /v1/ai/keys/{id} | Disconnect an AI provider key.
[**get_ai_key**](AIApi.md#get_ai_key) | **GET** /v1/ai/keys | The store's AI provider keys with their scopes and priority (never the key).
[**get_ai_key_resolution**](AIApi.md#get_ai_key_resolution) | **GET** /v1/ai/keys/resolution | Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.
[**get_ai_provider**](AIApi.md#get_ai_provider) | **GET** /v1/ai/providers | Static catalog of supported AI providers.
[**get_ai_routing**](AIApi.md#get_ai_routing) | **GET** /v1/ai/routing | Which AI provider serves each feature of the store, in order, and whether it is on.
[**get_ai_status**](AIApi.md#get_ai_status) | **GET** /v1/ai/status | BYO-key state for the calling user.
[**update_ai_image_config**](AIApi.md#update_ai_image_config) | **PUT** /v1/ai/image-config | Choose the AI image provider/model, independently of the text provider.
[**update_ai_key**](AIApi.md#update_ai_key) | **PUT** /v1/ai/key | Save a BYO-key for an AI provider on the store and make it the store's default.
[**update_ai_key_by_id**](AIApi.md#update_ai_key_by_id) | **PATCH** /v1/ai/keys/{id} | Edit an AI key: replace it, rename it, or change its scopes, priority and models.
[**update_ai_routing**](AIApi.md#update_ai_routing) | **PUT** /v1/ai/routing/{scope} | Set one AI feature's provider chain, model or on/off.



## create_ai_categorize

> crate::models::CreateAiCategorizeResponse create_ai_categorize(create_ai_categorize_request)
Taxonomy guess from a single image URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_categorize_request** | **CreateAiCategorizeRequest** |  | [required] |

### Return type

**crate::models::CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_categorize_from_image

> crate::models::CreateAiCategorizeResponse create_ai_categorize_from_image(create_ai_extract_receipt_request)
Taxonomy guess from a single base64 image.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_extract_receipt_request** | **CreateAiExtractReceiptRequest** |  | [required] |

### Return type

**crate::models::CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_copy

> crate::models::CreateAiCopyResponse create_ai_copy(create_ai_copy_request)
Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_copy_request** | Option<**CreateAiCopyRequest**> |  |  |

### Return type

**crate::models::CreateAiCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_enhance_description

> crate::models::CreateAiEnhanceDescriptionResponse create_ai_enhance_description(create_ai_enhance_description_request)
SEO-rewrite a listing description.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_enhance_description_request** | **CreateAiEnhanceDescriptionRequest** |  | [required] |

### Return type

**crate::models::CreateAiEnhanceDescriptionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_enhance_listing

> crate::models::CreateAiEnhanceListingResponse create_ai_enhance_listing(create_ai_enhance_listing_request)
Rewrite title + description + tags in one call.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_enhance_listing_request** | **CreateAiEnhanceListingRequest** |  | [required] |

### Return type

**crate::models::CreateAiEnhanceListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_enhance_title

> crate::models::CreateAiEnhanceTitleResponse create_ai_enhance_title(create_ai_enhance_title_request)
SEO-rewrite a listing title.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_enhance_title_request** | **CreateAiEnhanceTitleRequest** |  | [required] |

### Return type

**crate::models::CreateAiEnhanceTitleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_extract_receipt

> crate::models::CreateAiExtractReceiptResponse create_ai_extract_receipt(create_ai_extract_receipt_request)
Structured data extraction from a receipt photo.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_extract_receipt_request** | **CreateAiExtractReceiptRequest** |  | [required] |

### Return type

**crate::models::CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_generate_listing

> crate::models::CreateAiMagicListingResponse create_ai_generate_listing(create_ai_generate_listing_request)
Generate full listing fields from up to 4 image URLs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_generate_listing_request** | **CreateAiGenerateListingRequest** |  | [required] |

### Return type

**crate::models::CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_help

> crate::models::CreateAiHelpResponse create_ai_help(create_ai_help_request)
In-app help Q&A grounded in supplied docs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_help_request** | **CreateAiHelpRequest** |  | [required] |

### Return type

**crate::models::CreateAiHelpResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_key

> crate::models::CreateAiKeyResponse create_ai_key(create_ai_key_request)
Connect an AI provider key to the store, with scopes and priority.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_key_request** | Option<**CreateAiKeyRequest**> |  |  |

### Return type

**crate::models::CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_key_test

> crate::models::CreateAiKeyTestResponse create_ai_key_test(create_ai_key_test_request)
Test an AI provider key before saving it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_key_test_request** | Option<**CreateAiKeyTestRequest**> |  |  |

### Return type

**crate::models::CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_key_test_by_id

> crate::models::CreateAiKeyTestResponse create_ai_key_test_by_id(id)
Re-test a saved AI key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_magic_listing

> crate::models::CreateAiMagicListingResponse create_ai_magic_listing(create_ai_magic_listing_request)
Generate full listing fields from base64 photos.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_ai_magic_listing_request** | **CreateAiMagicListingRequest** |  | [required] |

### Return type

**crate::models::CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_ai_test_key

> crate::models::CreateAiTestKeyResponse create_ai_test_key(update_ai_key_request)
Live-ping a candidate BYO-key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_ai_key_request** | **UpdateAiKeyRequest** |  | [required] |

### Return type

**crate::models::CreateAiTestKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_ai_image

> crate::models::CreateListingAiImageResponse create_listing_ai_image(create_listing_ai_image_request)
Generate a listing photo with the caller's own image-provider key; the result is marked AI-generated.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_ai_image_request** | Option<**CreateListingAiImageRequest**> |  |  |

### Return type

**crate::models::CreateListingAiImageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_ai_image_prompt

> crate::models::CreateListingAiImagePromptResponse create_listing_ai_image_prompt(create_listing_ai_image_prompt_request)
Build the AI product-photo prompt for a listing (no image is generated).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_ai_image_prompt_request** | Option<**CreateListingAiImagePromptRequest**> |  |  |

### Return type

**crate::models::CreateListingAiImagePromptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_ai_key

> crate::models::SuccessResponse delete_ai_key(provider)
Remove the store's BYO-key for a provider.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**provider** | Option<**String**> |  |  |

### Return type

**crate::models::SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_ai_key_by_id

> crate::models::SuccessResponse delete_ai_key_by_id(id)
Disconnect an AI provider key.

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


## get_ai_key

> crate::models::GetAiKeyResponse get_ai_key()
The store's AI provider keys with their scopes and priority (never the key).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_ai_key_resolution

> crate::models::GetAiKeyResolutionResponse get_ai_key_resolution()
Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAiKeyResolutionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_ai_provider

> crate::models::GetAiProviderResponse get_ai_provider()
Static catalog of supported AI providers.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAiProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_ai_routing

> crate::models::GetAiRoutingResponse get_ai_routing()
Which AI provider serves each feature of the store, in order, and whether it is on.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAiRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_ai_status

> crate::models::GetAiStatusResponse get_ai_status()
BYO-key state for the calling user.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAiStatusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_ai_image_config

> crate::models::UpdateAiImageConfigResponse update_ai_image_config(update_ai_image_config_request)
Choose the AI image provider/model, independently of the text provider.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_ai_image_config_request** | Option<**UpdateAiImageConfigRequest**> |  |  |

### Return type

**crate::models::UpdateAiImageConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_ai_key

> crate::models::SuccessResponse update_ai_key(update_ai_key_request)
Save a BYO-key for an AI provider on the store and make it the store's default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_ai_key_request** | **UpdateAiKeyRequest** |  | [required] |

### Return type

**crate::models::SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_ai_key_by_id

> crate::models::CreateAiKeyResponse update_ai_key_by_id(id, update_ai_key_by_id_request)
Edit an AI key: replace it, rename it, or change its scopes, priority and models.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_ai_key_by_id_request** | Option<**UpdateAiKeyByIdRequest**> |  |  |

### Return type

**crate::models::CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_ai_routing

> crate::models::UpdateAiRoutingResponse update_ai_routing(scope, update_ai_routing_request)
Set one AI feature's provider chain, model or on/off.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**scope** | **String** |  | [required] |
**update_ai_routing_request** | Option<**UpdateAiRoutingRequest**> |  |  |

### Return type

**crate::models::UpdateAiRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

