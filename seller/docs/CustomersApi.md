# \CustomersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_customer_bulk_delete**](CustomersApi.md#create_customer_bulk_delete) | **POST** /v1/customers/bulk-delete | Bulk blocklist customer handles.
[**create_customer_bulk_export**](CustomersApi.md#create_customer_bulk_export) | **POST** /v1/customers/bulk-export | Bulk export aggregated customers as CSV.
[**create_customer_refresh_profile**](CustomersApi.md#create_customer_refresh_profile) | **POST** /v1/customers/{handle}/refresh-profile | Queue a fresh read of a customer's buyer profiles on every platform they ordered on.
[**create_customer_send_coupon**](CustomersApi.md#create_customer_send_coupon) | **POST** /v1/customers/{handle}/send-coupon | Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer's thread.
[**create_loyalty_airdrop_cancel**](CustomersApi.md#create_loyalty_airdrop_cancel) | **POST** /v1/loyalty/airdrops/{id}/cancel | Cancel a queued or failed airdrop (one already sent is the member’s).
[**create_loyalty_airdrop_check**](CustomersApi.md#create_loyalty_airdrop_check) | **POST** /v1/loyalty/airdrops/{id}/check | Read a submitted airdrop’s receipt again now.
[**create_loyalty_airdrop_prepare**](CustomersApi.md#create_loyalty_airdrop_prepare) | **POST** /v1/loyalty/airdrops/{id}/prepare | The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.
[**create_loyalty_airdrop_submit**](CustomersApi.md#create_loyalty_airdrop_submit) | **POST** /v1/loyalty/airdrops/{id}/submit | Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.
[**create_loyalty_program_invite**](CustomersApi.md#create_loyalty_program_invite) | **POST** /v1/loyalty/program/invite | Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.
[**create_loyalty_program_member_override**](CustomersApi.md#create_loyalty_program_member_override) | **POST** /v1/loyalty/program/members/{id}/override | Pin a member to a tier (tierId null clears the pin), with a reason.
[**create_loyalty_program_member_point**](CustomersApi.md#create_loyalty_program_member_point) | **POST** /v1/loyalty/program/members/{id}/points | Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.
[**create_loyalty_tier**](CustomersApi.md#create_loyalty_tier) | **POST** /v1/loyalty/tiers | Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).
[**create_store_credit**](CustomersApi.md#create_store_credit) | **POST** /v1/store-credit | Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.
[**create_store_credit_account_adjust**](CustomersApi.md#create_store_credit_account_adjust) | **POST** /v1/store-credit/accounts/{id}/adjust | Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.
[**delete_loyalty_reward**](CustomersApi.md#delete_loyalty_reward) | **DELETE** /v1/loyalty/rewards/{rewardId} | Take a reward off the shelf. Perks already redeemed stay with their buyers.
[**delete_loyalty_tier**](CustomersApi.md#delete_loyalty_tier) | **DELETE** /v1/loyalty/tiers/{id} | Delete a tier; its members are re-evaluated.
[**get_customer**](CustomersApi.md#get_customer) | **GET** /v1/customers/{handle} | Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.
[**get_customer_note**](CustomersApi.md#get_customer_note) | **GET** /v1/customers/{handle}/notes | Your private notes on a customer (empty when none). Works before their first order.
[**get_customer_resolve**](CustomersApi.md#get_customer_resolve) | **GET** /v1/customers/resolve | The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.
[**get_loyalty_airdrop**](CustomersApi.md#get_loyalty_airdrop) | **GET** /v1/loyalty/airdrops/{id} | One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.
[**get_loyalty_club**](CustomersApi.md#get_loyalty_club) | **GET** /v1/loyalty/club | Your loyalty club: tiers and how many members are in each.
[**get_loyalty_program**](CustomersApi.md#get_loyalty_program) | **GET** /v1/loyalty/program | Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.
[**get_loyalty_program_member**](CustomersApi.md#get_loyalty_program_member) | **GET** /v1/loyalty/program/members/{id} | One member: standing, tier, progress, perks held, history and any override.
[**get_store_credit_account**](CustomersApi.md#get_store_credit_account) | **GET** /v1/store-credit/accounts/{id} | One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.
[**get_store_credit_customer**](CustomersApi.md#get_store_credit_customer) | **GET** /v1/store-credit/customers/{buyerId} | A customer’s store credit account at your store, or null when they hold none.
[**get_store_credit_customer_by_handle**](CustomersApi.md#get_store_credit_customer_by_handle) | **GET** /v1/store-credit/customers/by-handle/{handle} | The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.
[**get_store_credit_policy**](CustomersApi.md#get_store_credit_policy) | **GET** /v1/store-credit/policy | Your store credit policy: how many days newly issued credit lasts (null = never expires) and the bonus on returns refunded as credit (basis points).
[**list_customers**](CustomersApi.md#list_customers) | **GET** /v1/customers | List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.
[**list_loyalty_airdrops**](CustomersApi.md#list_loyalty_airdrops) | **GET** /v1/loyalty/airdrops | NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.
[**list_loyalty_members**](CustomersApi.md#list_loyalty_members) | **GET** /v1/loyalty/members | Your loyalty club’s members, by spend with you.
[**list_loyalty_program_invite_candidates**](CustomersApi.md#list_loyalty_program_invite_candidates) | **GET** /v1/loyalty/program/invite-candidates | Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.
[**list_loyalty_program_member_points**](CustomersApi.md#list_loyalty_program_member_points) | **GET** /v1/loyalty/program/members/{id}/points | A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.
[**list_loyalty_program_members**](CustomersApi.md#list_loyalty_program_members) | **GET** /v1/loyalty/program/members | Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.
[**list_loyalty_rewards**](CustomersApi.md#list_loyalty_rewards) | **GET** /v1/loyalty/rewards | Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.
[**list_store_credit**](CustomersApi.md#list_store_credit) | **GET** /v1/store-credit | Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. `meta.totalCents` is the credit outstanding.
[**update_customer_flag**](CustomersApi.md#update_customer_flag) | **PUT** /v1/customers/{handle}/flags | Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).
[**update_customer_note**](CustomersApi.md#update_customer_note) | **PUT** /v1/customers/{handle}/notes | Save your private notes on a customer (an empty string clears them).
[**update_loyalty_club**](CustomersApi.md#update_loyalty_club) | **PUT** /v1/loyalty/club | Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.
[**update_loyalty_program**](CustomersApi.md#update_loyalty_program) | **PUT** /v1/loyalty/program | Create or update your loyalty program settings.
[**update_loyalty_reward**](CustomersApi.md#update_loyalty_reward) | **PUT** /v1/loyalty/rewards | Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.
[**update_loyalty_reward_by_reward_id**](CustomersApi.md#update_loyalty_reward_by_reward_id) | **PUT** /v1/loyalty/rewards/{rewardId} | Add a reward to the shelf, or replace the one with this id.
[**update_loyalty_tier**](CustomersApi.md#update_loyalty_tier) | **PUT** /v1/loyalty/tiers/{id} | Replace a tier. Members holding it get the edited perks.
[**update_store_credit_policy**](CustomersApi.md#update_store_credit_policy) | **PUT** /v1/store-credit/policy | Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.



## create_customer_bulk_delete

> crate::models::CreateCustomerBulkDeleteResponse create_customer_bulk_delete(create_customer_bulk_delete_request)
Bulk blocklist customer handles.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_customer_bulk_delete_request** | **CreateCustomerBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateCustomerBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_customer_bulk_export

> String create_customer_bulk_export(create_customer_bulk_delete_request)
Bulk export aggregated customers as CSV.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_customer_bulk_delete_request** | **CreateCustomerBulkDeleteRequest** |  | [required] |

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_customer_refresh_profile

> crate::models::CreateCustomerRefreshProfileResponse create_customer_refresh_profile(handle)
Queue a fresh read of a customer's buyer profiles on every platform they ordered on.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |

### Return type

**crate::models::CreateCustomerRefreshProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_customer_send_coupon

> crate::models::CreateCustomerSendCouponResponse create_customer_send_coupon(handle, create_customer_send_coupon_request)
Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer's thread.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |
**create_customer_send_coupon_request** | **CreateCustomerSendCouponRequest** |  | [required] |

### Return type

**crate::models::CreateCustomerSendCouponResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_airdrop_cancel

> crate::models::LoyaltyAirdropResponse create_loyalty_airdrop_cancel(id)
Cancel a queued or failed airdrop (one already sent is the member’s).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_airdrop_check

> crate::models::LoyaltyAirdropResponse create_loyalty_airdrop_check(id)
Read a submitted airdrop’s receipt again now.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_airdrop_prepare

> crate::models::CreateLoyaltyAirdropPrepareResponse create_loyalty_airdrop_prepare(id)
The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateLoyaltyAirdropPrepareResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_airdrop_submit

> crate::models::LoyaltyAirdropResponse create_loyalty_airdrop_submit(id, create_loyalty_airdrop_submit_request)
Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_loyalty_airdrop_submit_request** | **CreateLoyaltyAirdropSubmitRequest** |  | [required] |

### Return type

**crate::models::LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_program_invite

> crate::models::CreateLoyaltyProgramInviteResponse create_loyalty_program_invite(create_loyalty_program_invite_request)
Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_loyalty_program_invite_request** | **CreateLoyaltyProgramInviteRequest** |  | [required] |

### Return type

**crate::models::CreateLoyaltyProgramInviteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_program_member_override

> crate::models::GetLoyaltyProgramMemberResponse create_loyalty_program_member_override(id, create_loyalty_program_member_override_request)
Pin a member to a tier (tierId null clears the pin), with a reason.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_loyalty_program_member_override_request** | **CreateLoyaltyProgramMemberOverrideRequest** |  | [required] |

### Return type

**crate::models::GetLoyaltyProgramMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_program_member_point

> crate::models::CreateLoyaltyProgramMemberPointResponse create_loyalty_program_member_point(id, create_loyalty_program_member_point_request)
Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_loyalty_program_member_point_request** | **CreateLoyaltyProgramMemberPointRequest** |  | [required] |

### Return type

**crate::models::CreateLoyaltyProgramMemberPointResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_loyalty_tier

> crate::models::CreateLoyaltyTierResponse create_loyalty_tier()
Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateLoyaltyTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_store_credit

> crate::models::CreateStoreCreditResponse create_store_credit()
Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_store_credit_account_adjust

> crate::models::CreateStoreCreditResponse create_store_credit_account_adjust(id)
Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_loyalty_reward

> crate::models::DeleteLiveClipResponse delete_loyalty_reward(reward_id)
Take a reward off the shelf. Perks already redeemed stay with their buyers.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**reward_id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_loyalty_tier

> crate::models::DeleteLiveClipResponse delete_loyalty_tier(id)
Delete a tier; its members are re-evaluated.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_customer

> crate::models::GetCustomerResponse get_customer(handle)
Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |

### Return type

**crate::models::GetCustomerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_customer_note

> crate::models::GetCustomerNoteResponse get_customer_note(handle)
Your private notes on a customer (empty when none). Works before their first order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |

### Return type

**crate::models::GetCustomerNoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_customer_resolve

> crate::models::GetCustomerResolveResponse get_customer_resolve(handle, platform)
The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |
**platform** | Option<**String**> | The platform the buyer is on in this thread / order. |  |

### Return type

**crate::models::GetCustomerResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_loyalty_airdrop

> crate::models::LoyaltyAirdropResponse get_loyalty_airdrop(id)
One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_loyalty_club

> crate::models::GetLoyaltyClubResponse get_loyalty_club()
Your loyalty club: tiers and how many members are in each.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetLoyaltyClubResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_loyalty_program

> crate::models::GetLoyaltyProgramResponse get_loyalty_program()
Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetLoyaltyProgramResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_loyalty_program_member

> crate::models::GetLoyaltyProgramMemberResponse get_loyalty_program_member(id)
One member: standing, tier, progress, perks held, history and any override.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetLoyaltyProgramMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_credit_account

> crate::models::GetStoreCreditAccountResponse get_store_credit_account(id)
One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetStoreCreditAccountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_credit_customer

> crate::models::GetStoreCreditCustomerResponse get_store_credit_customer(buyer_id)
A customer’s store credit account at your store, or null when they hold none.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**buyer_id** | **String** |  | [required] |

### Return type

**crate::models::GetStoreCreditCustomerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_credit_customer_by_handle

> crate::models::GetStoreCreditCustomerByHandleResponse get_store_credit_customer_by_handle(handle)
The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |

### Return type

**crate::models::GetStoreCreditCustomerByHandleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_store_credit_policy

> crate::models::GetStoreCreditPolicyResponse get_store_credit_policy()
Your store credit policy: how many days newly issued credit lasts (null = never expires) and the bonus on returns refunded as credit (basis points).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStoreCreditPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_customers

> crate::models::ListCustomersResponse list_customers(search, page, limit)
List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**search** | Option<**String**> | Match on the buyer handle. |  |
**page** | Option<**i32**> |  |  |[default to 1]
**limit** | Option<**i32**> | Page size; values above 100 are clamped to 100. |  |[default to 25]

### Return type

**crate::models::ListCustomersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_airdrops

> crate::models::ListLoyaltyAirdropsResponse list_loyalty_airdrops(status, limit, q, page, page_size)
NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**q** | Option<**String**> |  |  |
**page** | Option<**f32**> |  |  |
**page_size** | Option<**f32**> |  |  |

### Return type

**crate::models::ListLoyaltyAirdropsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_members

> crate::models::ListLoyaltyMembersResponse list_loyalty_members()
Your loyalty club’s members, by spend with you.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListLoyaltyMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_program_invite_candidates

> crate::models::ListLoyaltyProgramInviteCandidatesResponse list_loyalty_program_invite_candidates()
Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListLoyaltyProgramInviteCandidatesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_program_member_points

> crate::models::ListLoyaltyProgramMemberPointsResponse list_loyalty_program_member_points(id)
A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListLoyaltyProgramMemberPointsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_program_members

> crate::models::ListLoyaltyProgramMembersResponse list_loyalty_program_members()
Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListLoyaltyProgramMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_loyalty_rewards

> crate::models::ListLoyaltyRewardsResponse list_loyalty_rewards()
Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListLoyaltyRewardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_store_credit

> crate::models::ListStoreCreditResponse list_store_credit(q, limit, offset)
Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. `meta.totalCents` is the credit outstanding.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**offset** | Option<**f32**> |  |  |

### Return type

**crate::models::ListStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_customer_flag

> crate::models::UpdateCustomerFlagRequest update_customer_flag(handle, update_customer_flag_request)
Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |
**update_customer_flag_request** | **UpdateCustomerFlagRequest** |  | [required] |

### Return type

**crate::models::UpdateCustomerFlagRequest**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_customer_note

> crate::models::GetCustomerNoteResponse update_customer_note(handle, update_customer_note_request)
Save your private notes on a customer (an empty string clears them).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |
**update_customer_note_request** | **UpdateCustomerNoteRequest** |  | [required] |

### Return type

**crate::models::GetCustomerNoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_loyalty_club

> crate::models::GetLoyaltyClubResponse update_loyalty_club(update_loyalty_club_request)
Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_loyalty_club_request** | **UpdateLoyaltyClubRequest** |  | [required] |

### Return type

**crate::models::GetLoyaltyClubResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_loyalty_program

> crate::models::UpdateLoyaltyProgramResponse update_loyalty_program()
Create or update your loyalty program settings.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateLoyaltyProgramResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_loyalty_reward

> crate::models::ListLoyaltyRewardsResponse update_loyalty_reward(update_loyalty_reward_request)
Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_loyalty_reward_request** | **UpdateLoyaltyRewardRequest** |  | [required] |

### Return type

**crate::models::ListLoyaltyRewardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_loyalty_reward_by_reward_id

> crate::models::UpdateLoyaltyRewardByRewardIdResponse update_loyalty_reward_by_reward_id(reward_id)
Add a reward to the shelf, or replace the one with this id.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**reward_id** | **String** |  | [required] |

### Return type

**crate::models::UpdateLoyaltyRewardByRewardIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_loyalty_tier

> crate::models::CreateLoyaltyTierResponse update_loyalty_tier(id)
Replace a tier. Members holding it get the edited perks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateLoyaltyTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_store_credit_policy

> crate::models::GetStoreCreditPolicyResponse update_store_credit_policy()
Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetStoreCreditPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

