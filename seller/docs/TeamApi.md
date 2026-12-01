# \TeamApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_team_accept**](TeamApi.md#create_team_accept) | **POST** /v1/team/accept | Accept a team invitation by the raw token from its link.
[**create_team_invite**](TeamApi.md#create_team_invite) | **POST** /v1/team/invites | Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.
[**create_team_invite2**](TeamApi.md#create_team_invite2) | **POST** /v1/team/invite | Issue a team invitation; returns the one-time accept URL (nothing is emailed).
[**create_team_leave**](TeamApi.md#create_team_leave) | **POST** /v1/team/leave | Leave every team this user is currently a member of.
[**create_team_member_store**](TeamApi.md#create_team_member_store) | **POST** /v1/team/members/{id}/stores | Add a team member to a store with its permissions.
[**create_team_revoke**](TeamApi.md#create_team_revoke) | **POST** /v1/team/revoke | Revoke a pending invite OR an active team member.
[**create_team_role**](TeamApi.md#create_team_role) | **POST** /v1/team/roles | Save a custom team role: a name and the store permissions it holds.
[**delete_team_member_store**](TeamApi.md#delete_team_member_store) | **DELETE** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**delete_team_role**](TeamApi.md#delete_team_role) | **DELETE** /v1/team/roles/{id} | Delete a saved team role; grants following it keep what they hold, as custom grants.
[**get_assignee**](TeamApi.md#get_assignee) | **GET** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**get_team**](TeamApi.md#get_team) | **GET** /v1/team | List pending team invitations + active members.
[**get_team_alert_routing**](TeamApi.md#get_team_alert_routing) | **GET** /v1/team/alert-routing | Who gets each alert group of a store: the owner, routed teammates, and the teammates' channels.
[**get_team_member**](TeamApi.md#get_team_member) | **GET** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**get_team_member_governance**](TeamApi.md#get_team_member_governance) | **GET** /v1/team/members/{id}/governance | A teammate's access window (end date) and working hours.
[**get_team_member_store**](TeamApi.md#get_team_member_store) | **GET** /v1/team/members/{id}/stores/{store} | A member's permissions and limits in one store (`all` = all current and future stores).
[**get_team_role**](TeamApi.md#get_team_role) | **GET** /v1/team/roles/{id} | One saved team role with the store grants following it.
[**get_team_security**](TeamApi.md#get_team_security) | **GET** /v1/team/security | The team's two-step sign-in rule, with which teammates have a second factor.
[**list_team_invites**](TeamApi.md#list_team_invites) | **GET** /v1/team/invites | List team invitations with the stores each adds the person to.
[**list_team_members**](TeamApi.md#list_team_members) | **GET** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**list_team_roles**](TeamApi.md#list_team_roles) | **GET** /v1/team/roles | List the saved custom team roles, each with how many store grants follow it.
[**list_team_stores**](TeamApi.md#list_team_stores) | **GET** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**update_team**](TeamApi.md#update_team) | **PATCH** /v1/team/{memberId} | Update a team member's scopes (owner only).
[**update_team_alert_routing**](TeamApi.md#update_team_alert_routing) | **PATCH** /v1/team/alert-routing | Set who gets one alert group's alerts in a store (teammates, the owner, channels).
[**update_team_member_governance**](TeamApi.md#update_team_member_governance) | **PATCH** /v1/team/members/{id}/governance | Set or clear a teammate's access window (end date) and working hours.
[**update_team_member_store**](TeamApi.md#update_team_member_store) | **PUT** /v1/team/members/{id}/stores/{store} | Set a member's permissions and limits in one store.
[**update_team_role**](TeamApi.md#update_team_role) | **PATCH** /v1/team/roles/{id} | Change a saved team role; a permission change reaches every store grant following it.
[**update_team_security**](TeamApi.md#update_team_security) | **PATCH** /v1/team/security | Require (or stop requiring) two-step sign-in of every teammate.



## create_team_accept

> crate::models::CreateTeamAcceptResponse create_team_accept(token_object)
Accept a team invitation by the raw token from its link.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_object** | **TokenObject** |  | [required] |

### Return type

**crate::models::CreateTeamAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_invite

> crate::models::CreateTeamInviteResponse create_team_invite(create_team_invite_request)
Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_team_invite_request** | **CreateTeamInviteRequest** |  | [required] |

### Return type

**crate::models::CreateTeamInviteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_invite2

> crate::models::CreateTeamInvite2Response create_team_invite2(create_team_invite2_request)
Issue a team invitation; returns the one-time accept URL (nothing is emailed).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_team_invite2_request** | **CreateTeamInvite2Request** |  | [required] |

### Return type

**crate::models::CreateTeamInvite2Response**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_leave

> crate::models::CreateTeamLeaveResponse create_team_leave()
Leave every team this user is currently a member of.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateTeamLeaveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_member_store

> crate::models::TeamMemberStoreResponse create_team_member_store(id, create_team_member_store_request)
Add a team member to a store with its permissions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_team_member_store_request** | **CreateTeamMemberStoreRequest** |  | [required] |

### Return type

**crate::models::TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_revoke

> crate::models::CreateTeamRevokeResponse create_team_revoke(create_team_revoke_request)
Revoke a pending invite OR an active team member.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_team_revoke_request** | **CreateTeamRevokeRequest** |  | [required] |

### Return type

**crate::models::CreateTeamRevokeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_team_role

> crate::models::CreateTeamRoleResponse create_team_role(create_team_role_request)
Save a custom team role: a name and the store permissions it holds.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_team_role_request** | **CreateTeamRoleRequest** |  | [required] |

### Return type

**crate::models::CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_team_member_store

> crate::models::DeleteLiveClipResponse delete_team_member_store(id, store)
Remove a team member from one store (their other stores stay).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**store** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_team_role

> crate::models::DeleteTeamRoleResponse delete_team_role(id)
Delete a saved team role; grants following it keep what they hold, as custom grants.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_assignee

> crate::models::GetAssigneeResponse get_assignee()
The teammates work can be assigned to (active seats; isMe marks yours).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team

> crate::models::GetTeamResponse get_team()
List pending team invitations + active members.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetTeamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_alert_routing

> crate::models::GetTeamAlertRoutingResponse get_team_alert_routing(storefront_id)
Who gets each alert group of a store: the owner, routed teammates, and the teammates' channels.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**storefront_id** | Option<**String**> |  |  |

### Return type

**crate::models::GetTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_member

> crate::models::GetTeamMemberResponse get_team_member(id)
One team member: added, last active and the stores they staff.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetTeamMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_member_governance

> crate::models::GetTeamMemberGovernanceResponse get_team_member_governance(id)
A teammate's access window (end date) and working hours.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_member_store

> crate::models::TeamMemberStoreResponse get_team_member_store(id, store)
A member's permissions and limits in one store (`all` = all current and future stores).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**store** | **String** |  | [required] |

### Return type

**crate::models::TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_role

> crate::models::GetTeamRoleResponse get_team_role(id)
One saved team role with the store grants following it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_team_security

> crate::models::GetTeamSecurityResponse get_team_security()
The team's two-step sign-in rule, with which teammates have a second factor.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_team_invites

> crate::models::ListTeamInvitesResponse list_team_invites(store, status, sort, q, page, page_size)
List team invitations with the stores each adds the person to.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**store** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**sort** | Option<**String**> |  |  |
**q** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListTeamInvitesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_team_members

> crate::models::ListTeamMembersResponse list_team_members(store, role, permission, status, last_active, sort, q, page, page_size)
List team members with the stores each staffs (search, store, preset, permission, status, last active).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**store** | Option<**String**> | A store id, or 'all' (members holding the all-stores entry). |  |
**role** | Option<**String**> | A preset id (viewer…admin), 'custom', the account role 'account_admin', or `role:<id>` (a saved team role's followers). |  |
**permission** | Option<**String**> |  |  |
**status** | Option<**String**> | active = reaches at least one store; no_stores = a seat with no store yet. |  |
**last_active** | Option<**String**> |  |  |
**sort** | Option<**String**> |  |  |
**q** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListTeamMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_team_roles

> crate::models::ListTeamRolesResponse list_team_roles(page, page_size)
List the saved custom team roles, each with how many store grants follow it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListTeamRolesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_team_stores

> crate::models::ListTeamStoresResponse list_team_stores()
The stores whose team you may see, invite to and manage.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListTeamStoresResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team

> crate::models::OkResponse update_team(member_id, update_team_request)
Update a team member's scopes (owner only).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**member_id** | **String** |  | [required] |
**update_team_request** | **UpdateTeamRequest** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team_alert_routing

> crate::models::UpdateTeamAlertRoutingResponse update_team_alert_routing(update_team_alert_routing_request)
Set who gets one alert group's alerts in a store (teammates, the owner, channels).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_team_alert_routing_request** | **UpdateTeamAlertRoutingRequest** |  | [required] |

### Return type

**crate::models::UpdateTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team_member_governance

> crate::models::GetTeamMemberGovernanceResponse update_team_member_governance(id, update_team_member_governance_request)
Set or clear a teammate's access window (end date) and working hours.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_team_member_governance_request** | **UpdateTeamMemberGovernanceRequest** |  | [required] |

### Return type

**crate::models::GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team_member_store

> crate::models::TeamMemberStoreResponse update_team_member_store(id, store, update_team_member_store_request)
Set a member's permissions and limits in one store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**store** | **String** |  | [required] |
**update_team_member_store_request** | **UpdateTeamMemberStoreRequest** |  | [required] |

### Return type

**crate::models::TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team_role

> crate::models::CreateTeamRoleResponse update_team_role(id, update_team_role_request)
Change a saved team role; a permission change reaches every store grant following it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_team_role_request** | **UpdateTeamRoleRequest** |  | [required] |

### Return type

**crate::models::CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_team_security

> crate::models::GetTeamSecurityResponse update_team_security(update_team_security_request)
Require (or stop requiring) two-step sign-in of every teammate.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_team_security_request** | **UpdateTeamSecurityRequest** |  | [required] |

### Return type

**crate::models::GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

