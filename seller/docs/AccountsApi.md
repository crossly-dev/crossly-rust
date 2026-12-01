# \AccountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_account**](AccountsApi.md#create_account) | **POST** /v1/accounts | Connect a new platform account (kicks off OAuth or extension handshake).
[**create_connection_cardnexus_api_key**](AccountsApi.md#create_connection_cardnexus_api_key) | **POST** /v1/connections/cardnexus/api-key | Connect CardNexus with a personal API key (validated live before it is stored).
[**create_connection_email_check**](AccountsApi.md#create_connection_email_check) | **POST** /v1/connections/email/{id}/check | Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.
[**create_connection_email_imap**](AccountsApi.md#create_connection_email_imap) | **POST** /v1/connections/email/imap | Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null = all).
[**create_connection_email_imap_test**](AccountsApi.md#create_connection_email_imap_test) | **POST** /v1/connections/email/imap/test | Check IMAP credentials without saving them. A failure is a 400 with a plain reason.
[**create_connection_lightspeed_x_token**](AccountsApi.md#create_connection_lightspeed_x_token) | **POST** /v1/connections/lightspeed_x/token | Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.
[**create_connection_setting_action**](AccountsApi.md#create_connection_setting_action) | **POST** /v1/connections/{accountId}/settings/{panelId}/actions/{actionId} | Run a settings panel's action (sync_business_policies: import the eBay account's business policies as Crossly policies).
[**create_connection_store_attach**](AccountsApi.md#create_connection_store_attach) | **POST** /v1/connections/stores/attach | Let this store (X-Storefront-Id) use one of your marketplace accounts.
[**create_connection_store_copy**](AccountsApi.md#create_connection_store_copy) | **POST** /v1/connections/stores/copy | Let several of your stores use a marketplace account at once.
[**create_connection_store_detach**](AccountsApi.md#create_connection_store_detach) | **POST** /v1/connections/stores/detach | Stop this store using a marketplace account. The account stays connected for your other stores.
[**create_platform_account_connect**](AccountsApi.md#create_platform_account_connect) | **POST** /v1/platform-accounts/{platform}/connect | Revive or initiate connection for a cookie platform.
[**create_platform_account_disconnect**](AccountsApi.md#create_platform_account_disconnect) | **POST** /v1/platform-accounts/{platform}/disconnect | Disconnect every account of a platform (archives the rows and deletes their stored sessions).
[**create_platform_account_history_import**](AccountsApi.md#create_platform_account_history_import) | **POST** /v1/platform-accounts/{platform}/history-import | Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.
[**create_platform_account_refresh_status**](AccountsApi.md#create_platform_account_refresh_status) | **POST** /v1/platform-accounts/refresh-status | Run on-demand healthchecks across cookie accounts.
[**delete_account**](AccountsApi.md#delete_account) | **DELETE** /v1/accounts/{id} | Disconnect a platform account.
[**delete_connection_by_id**](AccountsApi.md#delete_connection_by_id) | **DELETE** /v1/connections/by-id/{id} | Disconnect a specific OAuth connection by id.
[**delete_connection_email**](AccountsApi.md#delete_connection_email) | **DELETE** /v1/connections/email/{id} | Disconnect an email connection.
[**delete_connection_email_imap**](AccountsApi.md#delete_connection_email_imap) | **DELETE** /v1/connections/email/imap/{id} | Disconnect an email connection.
[**delete_connection_own_app**](AccountsApi.md#delete_connection_own_app) | **DELETE** /v1/connections/own-apps/{platform} | Remove your own developer app for a marketplace; the connections it authorized are switched off.
[**get_channel_account_history_import**](AccountsApi.md#get_channel_account_history_import) | **GET** /v1/channel-accounts/{accountId}/history-import | Get one platform account's order-history import window (how far back its past sales and active listings import): days null = All time, 0 = None, N = the last N days; chosen=false = never chosen.
[**get_connection_email**](AccountsApi.md#get_connection_email) | **GET** /v1/connections/email/{id} | One email connection: health, last scan, the marketplaces it watches and its 7-day counts.
[**get_connection_extension_online**](AccountsApi.md#get_connection_extension_online) | **GET** /v1/connections/extension-online | Check if the browser extension is online.
[**get_connection_policy_management_option**](AccountsApi.md#get_connection_policy_management_option) | **GET** /v1/connections/policy-management/{connectionId}/options/{source} | List the live options a marketplace policy field offers (e.g. Allegro delivery methods).
[**get_connection_setting**](AccountsApi.md#get_connection_setting) | **GET** /v1/connections/{accountId}/settings/{panelId} | One of a marketplace account's settings panels: every field's saved value, else its default.
[**get_connection_store**](AccountsApi.md#get_connection_store) | **GET** /v1/connections/stores | Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).
[**get_oauth_init**](AccountsApi.md#get_oauth_init) | **GET** /v1/oauth/{platform}/init | Return the OAuth authorize URL for an API-track platform.
[**get_platform_limit**](AccountsApi.md#get_platform_limit) | **GET** /v1/platforms/limits | eBay free-tier + Etsy fees aggregate.
[**list_accounts**](AccountsApi.md#list_accounts) | **GET** /v1/accounts | List your connected platform accounts.
[**list_connection_email**](AccountsApi.md#list_connection_email) | **GET** /v1/connections/email | List email connections (mailboxes Crossly reads marketplace email from).
[**list_connection_email_emails**](AccountsApi.md#list_connection_email_emails) | **GET** /v1/connections/email/{id}/emails | An email connection's inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.
[**list_connection_health**](AccountsApi.md#list_connection_health) | **GET** /v1/connections/health | Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).
[**list_connection_own_apps**](AccountsApi.md#list_connection_own_apps) | **GET** /v1/connections/own-apps | List the marketplaces you can connect with your own developer app, and what you've saved.
[**list_connection_policy_management**](AccountsApi.md#list_connection_policy_management) | **GET** /v1/connections/policy-management | List eBay and Etsy accounts with whether Crossly manages their policies.
[**list_connections**](AccountsApi.md#list_connections) | **GET** /v1/connections | List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.
[**list_platforms**](AccountsApi.md#list_platforms) | **GET** /v1/platforms | List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.
[**update_channel_account_history_import**](AccountsApi.md#update_channel_account_history_import) | **PUT** /v1/channel-accounts/{accountId}/history-import | Set one platform account's order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.
[**update_connection_email**](AccountsApi.md#update_connection_email) | **PATCH** /v1/connections/email/{id} | Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**update_connection_email_imap**](AccountsApi.md#update_connection_email_imap) | **PATCH** /v1/connections/email/imap/{id} | Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**update_connection_own_app**](AccountsApi.md#update_connection_own_app) | **PUT** /v1/connections/own-apps/{platform} | Save your own developer app for a marketplace (client id, secret and any required parameters).
[**update_connection_policy_management**](AccountsApi.md#update_connection_policy_management) | **PUT** /v1/connections/policy-management/{connectionId} | Turn Crossly policy management on or off for one eBay or Etsy account.
[**update_connection_setting**](AccountsApi.md#update_connection_setting) | **PATCH** /v1/connections/{accountId}/settings/{panelId} | Change some fields of a marketplace account's settings panel (null puts a field back to its default).
[**update_platform_preference**](AccountsApi.md#update_platform_preference) | **PATCH** /v1/platforms/{platform}/preferences | Update per-platform connection preferences.



## create_account

> crate::models::CreateAccountResponse create_account(create_account_request)
Connect a new platform account (kicks off OAuth or extension handshake).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_account_request** | **CreateAccountRequest** |  | [required] |

### Return type

**crate::models::CreateAccountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_cardnexus_api_key

> crate::models::CreateConnectionCardnexusApiKeyResponse create_connection_cardnexus_api_key(update_web3_marketplace_key_request)
Connect CardNexus with a personal API key (validated live before it is stored).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_web3_marketplace_key_request** | **UpdateWeb3MarketplaceKeyRequest** |  | [required] |

### Return type

**crate::models::CreateConnectionCardnexusApiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_email_check

> crate::models::CreateConnectionEmailCheckResponse create_connection_email_check(id)
Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateConnectionEmailCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_email_imap

> crate::models::CreateConnectionEmailImapResponse create_connection_email_imap(create_connection_email_imap_request)
Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null = all).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_email_imap_request** | **CreateConnectionEmailImapRequest** |  | [required] |

### Return type

**crate::models::CreateConnectionEmailImapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_email_imap_test

> crate::models::CreateConnectionEmailImapTestResponse create_connection_email_imap_test(create_connection_email_imap_test_request)
Check IMAP credentials without saving them. A failure is a 400 with a plain reason.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_email_imap_test_request** | **CreateConnectionEmailImapTestRequest** |  | [required] |

### Return type

**crate::models::CreateConnectionEmailImapTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_lightspeed_x_token

> crate::models::CreateConnectionLightspeedXTokenResponse create_connection_lightspeed_x_token(create_connection_lightspeed_x_token_request)
Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_lightspeed_x_token_request** | **CreateConnectionLightspeedXTokenRequest** |  | [required] |

### Return type

**crate::models::CreateConnectionLightspeedXTokenResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_setting_action

> crate::models::CreateConnectionSettingActionResponse create_connection_setting_action(account_id, panel_id, action_id)
Run a settings panel's action (sync_business_policies: import the eBay account's business policies as Crossly policies).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** | A marketplace account id (browser-session account or OAuth / key connection). | [required] |
**panel_id** | **String** | The settings panel; which ones an account has depends on its marketplace. | [required] |
**action_id** | **String** |  | [required] |

### Return type

**crate::models::CreateConnectionSettingActionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_store_attach

> crate::models::CreateConnectionStoreAttachResponse create_connection_store_attach(create_connection_store_attach_request)
Let this store (X-Storefront-Id) use one of your marketplace accounts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_store_attach_request** | Option<**CreateConnectionStoreAttachRequest**> |  |  |

### Return type

**crate::models::CreateConnectionStoreAttachResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_store_copy

> crate::models::CreateConnectionStoreCopyResponse create_connection_store_copy(create_connection_store_copy_request)
Let several of your stores use a marketplace account at once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_store_copy_request** | Option<**CreateConnectionStoreCopyRequest**> |  |  |

### Return type

**crate::models::CreateConnectionStoreCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_connection_store_detach

> crate::models::CreateConnectionStoreDetachResponse create_connection_store_detach(create_connection_store_attach_request)
Stop this store using a marketplace account. The account stays connected for your other stores.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_connection_store_attach_request** | Option<**CreateConnectionStoreAttachRequest**> |  |  |

### Return type

**crate::models::CreateConnectionStoreDetachResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_platform_account_connect

> crate::models::CreatePlatformAccountConnectResponse create_platform_account_connect(platform, create_platform_account_connect_request)
Revive or initiate connection for a cookie platform.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**create_platform_account_connect_request** | Option<**CreatePlatformAccountConnectRequest**> |  |  |

### Return type

**crate::models::CreatePlatformAccountConnectResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_platform_account_disconnect

> crate::models::CreatePlatformAccountDisconnectResponse create_platform_account_disconnect(platform)
Disconnect every account of a platform (archives the rows and deletes their stored sessions).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |

### Return type

**crate::models::CreatePlatformAccountDisconnectResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_platform_account_history_import

> crate::models::CreatePlatformAccountHistoryImportResponse create_platform_account_history_import(platform, create_platform_account_history_import_request)
Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**create_platform_account_history_import_request** | **CreatePlatformAccountHistoryImportRequest** |  | [required] |

### Return type

**crate::models::CreatePlatformAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_platform_account_refresh_status

> crate::models::CreatePlatformAccountRefreshStatusResponse create_platform_account_refresh_status()
Run on-demand healthchecks across cookie accounts.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreatePlatformAccountRefreshStatusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_account

> crate::models::OkResponse delete_account(id)
Disconnect a platform account.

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


## delete_connection_by_id

> crate::models::SuccessResponse delete_connection_by_id(id)
Disconnect a specific OAuth connection by id.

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


## delete_connection_email

> crate::models::DeleteConnectionEmailResponse delete_connection_email(id)
Disconnect an email connection.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_connection_email_imap

> crate::models::DeleteConnectionEmailResponse delete_connection_email_imap(id)
Disconnect an email connection.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_connection_own_app

> crate::models::DeleteConnectionOwnAppResponse delete_connection_own_app(platform)
Remove your own developer app for a marketplace; the connections it authorized are switched off.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |

### Return type

**crate::models::DeleteConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_channel_account_history_import

> crate::models::GetChannelAccountHistoryImportResponse get_channel_account_history_import(account_id)
Get one platform account's order-history import window (how far back its past sales and active listings import): days null = All time, 0 = None, N = the last N days; chosen=false = never chosen.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

**crate::models::GetChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_connection_email

> crate::models::GetConnectionEmailResponse get_connection_email(id)
One email connection: health, last scan, the marketplaces it watches and its 7-day counts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_connection_extension_online

> crate::models::GetConnectionExtensionOnlineResponse get_connection_extension_online()
Check if the browser extension is online.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetConnectionExtensionOnlineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_connection_policy_management_option

> crate::models::GetConnectionPolicyManagementOptionResponse get_connection_policy_management_option(connection_id, source)
List the live options a marketplace policy field offers (e.g. Allegro delivery methods).

For one of your managed connections, the choices a preset's `platformFields` picker offers, from the marketplace (`source` is the field's `optionsSource`, e.g. `delivery-methods`). An unknown connection or source is a 404.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**connection_id** | **String** |  | [required] |
**source** | **String** |  | [required] |

### Return type

**crate::models::GetConnectionPolicyManagementOptionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_connection_setting

> crate::models::GetConnectionSettingResponse get_connection_setting(account_id, panel_id)
One of a marketplace account's settings panels: every field's saved value, else its default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** | A marketplace account id (browser-session account or OAuth / key connection). | [required] |
**panel_id** | **String** | The settings panel; which ones an account has depends on its marketplace. | [required] |

### Return type

**crate::models::GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_connection_store

> crate::models::GetConnectionStoreResponse get_connection_store()
Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetConnectionStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_oauth_init

> crate::models::GetOauthInitResponse get_oauth_init(platform, shop, region, site_url)
Return the OAuth authorize URL for an API-track platform.

Most platforms return `{ url }` (Shopify, Etsy, Amazon and the other marketplaces Atlas Connections connects: the URL Atlas returns for this seller). Bonanza adds `{ oneShot: true }`. WooCommerce requires `?siteUrl=...`. Walmart (and CardNexus before its approval link) returns `{ status: \"own_credentials\", connectWith, docsUrl, message }`: connect with your own keys. An own_app marketplace (GET /api/v1/platforms) needs your app saved first (PUT /api/v1/connections/own-apps/:platform), else 400 own_app_required.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**shop** | Option<**String**> |  |  |
**region** | Option<**String**> |  |  |
**site_url** | Option<**String**> |  |  |

### Return type

**crate::models::GetOauthInitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_platform_limit

> crate::models::GetPlatformLimitResponse get_platform_limit()
eBay free-tier + Etsy fees aggregate.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetPlatformLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_accounts

> crate::models::ListAccountsResponse list_accounts()
List your connected platform accounts.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connection_email

> crate::models::ListConnectionEmailResponse list_connection_email()
List email connections (mailboxes Crossly reads marketplace email from).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connection_email_emails

> crate::models::ListConnectionEmailEmailsResponse list_connection_email_emails(id, q, platform, _type, _match, from, to, cursor, limit)
An email connection's inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |
**platform** | Option<**String**> |  |  |
**_type** | Option<**String**> |  |  |
**_match** | Option<**String**> |  |  |
**from** | Option<**String**> |  |  |
**to** | Option<**String**> |  |  |
**cursor** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |[default to 25]

### Return type

**crate::models::ListConnectionEmailEmailsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connection_health

> crate::models::ListConnectionHealthResponse list_connection_health()
Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectionHealthResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connection_own_apps

> crate::models::ListConnectionOwnAppsResponse list_connection_own_apps()
List the marketplaces you can connect with your own developer app, and what you've saved.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectionOwnAppsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connection_policy_management

> crate::models::ListConnectionPolicyManagementResponse list_connection_policy_management()
List eBay and Etsy accounts with whether Crossly manages their policies.

One row per connected eBay or Etsy account: `eligible` (eBay only on EBAY_US), `managed` (Crossly keeps its policies / shipping profiles in step with your default presets) and sync `notes`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectionPolicyManagementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connections

> crate::models::ListConnectionsResponse list_connections()
List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_platforms

> crate::models::ListPlatformsResponse list_platforms()
List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListPlatformsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_channel_account_history_import

> crate::models::UpdateChannelAccountHistoryImportResponse update_channel_account_history_import(account_id, update_channel_account_history_import_request)
Set one platform account's order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**update_channel_account_history_import_request** | **UpdateChannelAccountHistoryImportRequest** |  | [required] |

### Return type

**crate::models::UpdateChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_connection_email

> crate::models::UpdateConnectionEmailResponse update_connection_email(id, update_connection_email_imap_request)
Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_connection_email_imap_request** | **UpdateConnectionEmailImapRequest** |  | [required] |

### Return type

**crate::models::UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_connection_email_imap

> crate::models::UpdateConnectionEmailResponse update_connection_email_imap(id, update_connection_email_imap_request)
Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_connection_email_imap_request** | **UpdateConnectionEmailImapRequest** |  | [required] |

### Return type

**crate::models::UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_connection_own_app

> crate::models::UpdateConnectionOwnAppResponse update_connection_own_app(platform, update_connection_own_app_request)
Save your own developer app for a marketplace (client id, secret and any required parameters).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**update_connection_own_app_request** | **UpdateConnectionOwnAppRequest** |  | [required] |

### Return type

**crate::models::UpdateConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_connection_policy_management

> crate::models::ListConnectionPolicyManagementItem update_connection_policy_management(connection_id, update_connection_policy_management_request)
Turn Crossly policy management on or off for one eBay or Etsy account.

Body `{ managed: boolean }`. On: Crossly may overwrite that account's own policies with your default presets and queues a sync now (409 for an ineligible account, e.g. non-US eBay). Off: Crossly stops touching them. A connection that is not yours (or not eBay/Etsy) is a 404.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**connection_id** | **String** |  | [required] |
**update_connection_policy_management_request** | **UpdateConnectionPolicyManagementRequest** |  | [required] |

### Return type

**crate::models::ListConnectionPolicyManagementItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_connection_setting

> crate::models::GetConnectionSettingResponse update_connection_setting(account_id, panel_id, request_body)
Change some fields of a marketplace account's settings panel (null puts a field back to its default).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** | A marketplace account id (browser-session account or OAuth / key connection). | [required] |
**panel_id** | **String** | The settings panel; which ones an account has depends on its marketplace. | [required] |
**request_body** | **::std::collections::HashMap<String, serde_json::Value>** |  | [required] |

### Return type

**crate::models::GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_platform_preference

> crate::models::UpdatePlatformPreferenceResponse update_platform_preference(platform, update_platform_preference_request, connection_id)
Update per-platform connection preferences.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** |  | [required] |
**update_platform_preference_request** | **UpdatePlatformPreferenceRequest** |  | [required] |
**connection_id** | Option<**String**> |  |  |

### Return type

**crate::models::UpdatePlatformPreferenceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

