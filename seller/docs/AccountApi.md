# \AccountApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_account_cancel_deletion**](AccountApi.md#create_account_cancel_deletion) | **POST** /v1/account/cancel-deletion | Cancel a pending account deletion.
[**create_account_identity_verification_start**](AccountApi.md#create_account_identity_verification_start) | **POST** /v1/account/identity-verification/start | Start the identity check (photo ID + selfie). Returns a Stripe-hosted URL the person completes.
[**create_account_logout_all**](AccountApi.md#create_account_logout_all) | **POST** /v1/account/logout-all | Revoke every browser auth session for this user.
[**create_account_reconfirm_deletion**](AccountApi.md#create_account_reconfirm_deletion) | **POST** /v1/account/reconfirm-deletion | Confirm again a deletion paused because the account was in use.
[**create_account_request_deletion**](AccountApi.md#create_account_request_deletion) | **POST** /v1/account/request-deletion | Schedule account deletion after a grace period. Requires confirmEmail.
[**create_auth_session_sign_out**](AccountApi.md#create_auth_session_sign_out) | **POST** /v1/auth/sessions/sign-out | Sign out several sessions at once.
[**delete_auth_session**](AccountApi.md#delete_auth_session) | **DELETE** /v1/auth/sessions | Revoke all active browser sessions.
[**delete_auth_session_by_session_id**](AccountApi.md#delete_auth_session_by_session_id) | **DELETE** /v1/auth/sessions/{sessionId} | Revoke a single browser session by id.
[**delete_connected_app**](AccountApi.md#delete_connected_app) | **DELETE** /v1/connected-apps/{grantId} | Disconnect a third-party app. Its tokens stop working immediately.
[**get_account_closure_checklist**](AccountApi.md#get_account_closure_checklist) | **GET** /v1/account/closure-checklist | What closing the account will and will not do, before you request it.
[**get_account_deletion_status**](AccountApi.md#get_account_deletion_status) | **GET** /v1/account/deletion-status | Get the currently-pending deletion request, if any.
[**get_account_identity_verification**](AccountApi.md#get_account_identity_verification) | **GET** /v1/account/identity-verification | Your identity verification: one status for the whole account, read by every feature that needs ID.
[**get_account_notification_preference**](AccountApi.md#get_account_notification_preference) | **GET** /v1/account/notification-preferences | Which notifications reach you, per event and channel (email, push, in-app).
[**get_account_sign_in_identity**](AccountApi.md#get_account_sign_in_identity) | **GET** /v1/account/sign-in-identity | How you sign in (Atlas): linked providers, password, passkeys, two-step.
[**get_me**](AccountApi.md#get_me) | **GET** /v1/me | Identity check — authenticated user + PAT scopes + account state.
[**get_membership**](AccountApi.md#get_membership) | **GET** /v1/membership | The caller's Crossly One membership status and benefits.
[**list_auth_sessions**](AccountApi.md#list_auth_sessions) | **GET** /v1/auth/sessions | List, search and filter your sign-in sessions.
[**list_connected_apps**](AccountApi.md#list_connected_apps) | **GET** /v1/connected-apps | List third-party OAuth apps with access to this account, each with its publisher (the store that owns it). Optional: q, scope, lastUsed (7d|30d|90d|never|stale), page, pageSize.
[**update_account_notification_preference**](AccountApi.md#update_account_notification_preference) | **PUT** /v1/account/notification-preferences | Turn notifications on or off per event and channel (email, push, in-app).
[**update_account_notification_preference2**](AccountApi.md#update_account_notification_preference2) | **PATCH** /v1/account/notification-preferences | Set quiet hours and the daily or weekly digest, for you or for one store you work in.



## create_account_cancel_deletion

> crate::models::CreateAccountCancelDeletionResponse create_account_cancel_deletion()
Cancel a pending account deletion.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateAccountCancelDeletionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_account_identity_verification_start

> crate::models::CreateWorldMatureVerifyResponse create_account_identity_verification_start(create_account_identity_verification_start_request)
Start the identity check (photo ID + selfie). Returns a Stripe-hosted URL the person completes.

alreadyVerified:true when there is nothing to do. Nothing is verified until a person completes the link.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_account_identity_verification_start_request** | **CreateAccountIdentityVerificationStartRequest** |  | [required] |

### Return type

**crate::models::CreateWorldMatureVerifyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_account_logout_all

> crate::models::CreateAccountLogoutAllResponse create_account_logout_all()
Revoke every browser auth session for this user.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateAccountLogoutAllResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_account_reconfirm_deletion

> crate::models::CreateAccountReconfirmDeletionResponse create_account_reconfirm_deletion(create_account_reconfirm_deletion_request)
Confirm again a deletion paused because the account was in use.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_account_reconfirm_deletion_request** | Option<**CreateAccountReconfirmDeletionRequest**> |  |  |

### Return type

**crate::models::CreateAccountReconfirmDeletionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_account_request_deletion

> crate::models::CreateAccountRequestDeletionResponse create_account_request_deletion(create_account_request_deletion_request)
Schedule account deletion after a grace period. Requires confirmEmail.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_account_request_deletion_request** | Option<**CreateAccountRequestDeletionRequest**> |  |  |

### Return type

**crate::models::CreateAccountRequestDeletionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_auth_session_sign_out

> crate::models::CreateAuthSessionSignOutResponse create_auth_session_sign_out(create_auth_session_sign_out_request)
Sign out several sessions at once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_auth_session_sign_out_request** | **CreateAuthSessionSignOutRequest** |  | [required] |

### Return type

**crate::models::CreateAuthSessionSignOutResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_auth_session

> crate::models::DeleteAuthSessionResponse delete_auth_session()
Revoke all active browser sessions.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::DeleteAuthSessionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_auth_session_by_session_id

> crate::models::SuccessResponse delete_auth_session_by_session_id(session_id)
Revoke a single browser session by id.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**session_id** | **String** |  | [required] |

### Return type

**crate::models::SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_connected_app

> crate::models::OkResponse delete_connected_app(grant_id)
Disconnect a third-party app. Its tokens stop working immediately.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**grant_id** | **String** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_account_closure_checklist

> crate::models::GetAccountClosureChecklistResponse get_account_closure_checklist()
What closing the account will and will not do, before you request it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAccountClosureChecklistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_account_deletion_status

> crate::models::GetAccountDeletionStatusResponse get_account_deletion_status()
Get the currently-pending deletion request, if any.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAccountDeletionStatusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_account_identity_verification

> crate::models::GetAccountIdentityVerificationResponse get_account_identity_verification()
Your identity verification: one status for the whole account, read by every feature that needs ID.

status is unverified, requires_input, processing, verified or canceled. requires_input with a lastError { code, reason } is a failed try the person can redo on the same link (start returns it); processing is being reviewed; neither is a decline, only canceled is. attempts counts the failed tries. ageVerified passes the age-restricted checkout gate. message is the next step in words (null once verified).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAccountIdentityVerificationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_account_notification_preference

> crate::models::GetAccountNotificationPreferenceResponse get_account_notification_preference()
Which notifications reach you, per event and channel (email, push, in-app).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAccountNotificationPreferenceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_account_sign_in_identity

> crate::models::GetAccountSignInIdentityResponse get_account_sign_in_identity()
How you sign in (Atlas): linked providers, password, passkeys, two-step.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAccountSignInIdentityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_me

> crate::models::GetMeResponse get_me()
Identity check — authenticated user + PAT scopes + account state.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetMeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_membership

> crate::models::GetMembershipResponse get_membership()
The caller's Crossly One membership status and benefits.

Returns the active tier (or null), the period end, and the concrete benefit values for that tier. Benefits are the single source of truth shared with the web and mobile clients.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetMembershipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_auth_sessions

> crate::models::ListAuthSessionsResponse list_auth_sessions(q, status, device_type, from, to, page, limit)
List, search and filter your sign-in sessions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**device_type** | Option<**String**> |  |  |
**from** | Option<**String**> |  |  |
**to** | Option<**String**> |  |  |
**page** | Option<**i32**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

**crate::models::ListAuthSessionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_connected_apps

> crate::models::ListConnectedAppsResponse list_connected_apps()
List third-party OAuth apps with access to this account, each with its publisher (the store that owns it). Optional: q, scope, lastUsed (7d|30d|90d|never|stale), page, pageSize.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListConnectedAppsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_account_notification_preference

> crate::models::GetAccountNotificationPreferenceResponse update_account_notification_preference(update_account_notification_preference_request)
Turn notifications on or off per event and channel (email, push, in-app).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_account_notification_preference_request** | **UpdateAccountNotificationPreferenceRequest** |  | [required] |

### Return type

**crate::models::GetAccountNotificationPreferenceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_account_notification_preference2

> crate::models::GetAccountNotificationPreferenceResponse update_account_notification_preference2(update_account_notification_preference2_request)
Set quiet hours and the daily or weekly digest, for you or for one store you work in.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_account_notification_preference2_request** | **UpdateAccountNotificationPreference2Request** |  | [required] |

### Return type

**crate::models::GetAccountNotificationPreferenceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

