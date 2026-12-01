# \ReturnsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_policy_return_received**](ReturnsApi.md#create_policy_return_received) | **POST** /v1/policy-returns/{id}/received | Mark a return received: refunds the buyer, less the restocking or try fee you keep. `refundAs: \"store_credit\"` refunds it as store credit at your store (plus your return bonus) instead of to the card.
[**create_return**](ReturnsApi.md#create_return) | **POST** /v1/returns | Open a return record on an order (rejects if another open return exists).
[**create_return_accept**](ReturnsApi.md#create_return_accept) | **POST** /v1/returns/{id}/accept | Accept a Crossly-marketplace return request: a prepaid return label to your return address (the buyer has 14 days to ship), a return record linked to it, and optionally a refund now (refund: { amount? } in dollars; needs orders:refund). Without one, the rest is refunded when the return is delivered. Safe to repeat. Crossposted orders: not_supported_on_platform.
[**create_return_decline**](ReturnsApi.md#create_return_decline) | **POST** /v1/returns/{id}/decline | Decline a Crossly-marketplace return request with a reason (required, 8-2000 chars), posted to the buyer as your response. It does not close the request: the buyer can reply or ask Crossly to decide. Not after the label is issued.
[**create_return_label**](ReturnsApi.md#create_return_label) | **POST** /v1/returns/{id}/label | Buy a prepaid return label for a return record on any order (the order addresses swapped, paid from the shipping wallet). Returns the buyer-shareable label link; sendToBuyer posts it to the buyer through the order messages. A return that has its label returns it (alreadyPurchased).
[**create_return_label_send**](ReturnsApi.md#create_return_label_send) | **POST** /v1/returns/{id}/label/send | Send a return record's label link to the buyer through the order messages.
[**get_return**](ReturnsApi.md#get_return) | **GET** /v1/returns/{id} | Get one return record.
[**get_return_back_to_selling**](ReturnsApi.md#get_return_back_to_selling) | **GET** /v1/returns/{id}/back-to-selling | What an inspected or restocked return can do next (\"Back to selling\"): relist on the marketplaces it came off (restockPrompt: republish with POST /v1/restock-prompts/{id}/republish), the condition downgrades (apply with the listing bulk update), and whether grading (worth >= $100), rentals and wholesale apply. choices lists what applies now. Read-only.
[**get_return_refund_quote**](ReturnsApi.md#get_return_refund_quote) | **GET** /v1/returns/{id}/refund-quote | What a refund on this return sends back, in cents: what is left on the order (capCents less refundedCents) less the restocking fee, plus the fee the store return policy would set (policy.percent / policy.cents).
[**list_policy_returns**](ReturnsApi.md#list_policy_returns) | **GET** /v1/policy-returns | Returns Crossly buyers opened under your return policy or try at home; filter by orderId.
[**list_returns**](ReturnsApi.md#list_returns) | **GET** /v1/returns | List returns. Default: your return records (the physical-return workflow), status=open|closed|<exact>. source=request: the OPEN return requests buyers made on the Crossly marketplace, newest first; accept or decline each with POST /v1/returns/{id}/accept | decline.
[**update_return**](ReturnsApi.md#update_return) | **PATCH** /v1/returns/{id} | Transition return status (received/inspected/restocked) and bump inventory on restock.
[**update_return_assignee**](ReturnsApi.md#update_return_assignee) | **PATCH** /v1/returns/assignee | Assign many returns to a teammate, round robin across several, or unassign them (null).
[**update_return_assignee_by_id**](ReturnsApi.md#update_return_assignee_by_id) | **PATCH** /v1/returns/{id}/assignee | Assign one return to a teammate, or unassign it (null).



## create_policy_return_received

> crate::models::CreatePolicyReturnReceivedResponse create_policy_return_received(id, create_policy_return_received_request)
Mark a return received: refunds the buyer, less the restocking or try fee you keep. `refundAs: \"store_credit\"` refunds it as store credit at your store (plus your return bonus) instead of to the card.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_policy_return_received_request** | Option<**CreatePolicyReturnReceivedRequest**> |  |  |

### Return type

**crate::models::CreatePolicyReturnReceivedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_return

> crate::models::GetReturnResponse create_return(create_return_request)
Open a return record on an order (rejects if another open return exists).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_return_request** | **CreateReturnRequest** |  | [required] |

### Return type

**crate::models::GetReturnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_return_accept

> crate::models::CreateReturnAcceptResponse create_return_accept(id, create_return_accept_request)
Accept a Crossly-marketplace return request: a prepaid return label to your return address (the buyer has 14 days to ship), a return record linked to it, and optionally a refund now (refund: { amount? } in dollars; needs orders:refund). Without one, the rest is refunded when the return is delivered. Safe to repeat. Crossposted orders: not_supported_on_platform.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_return_accept_request** | Option<**CreateReturnAcceptRequest**> |  |  |

### Return type

**crate::models::CreateReturnAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_return_decline

> crate::models::ListReturnsItem create_return_decline(id, create_return_decline_request)
Decline a Crossly-marketplace return request with a reason (required, 8-2000 chars), posted to the buyer as your response. It does not close the request: the buyer can reply or ask Crossly to decide. Not after the label is issued.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_return_decline_request** | **CreateReturnDeclineRequest** |  | [required] |

### Return type

**crate::models::ListReturnsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_return_label

> crate::models::CreateReturnLabelResponse create_return_label(id, create_return_label_request)
Buy a prepaid return label for a return record on any order (the order addresses swapped, paid from the shipping wallet). Returns the buyer-shareable label link; sendToBuyer posts it to the buyer through the order messages. A return that has its label returns it (alreadyPurchased).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_return_label_request** | Option<**CreateReturnLabelRequest**> |  |  |

### Return type

**crate::models::CreateReturnLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_return_label_send

> crate::models::CreateReturnLabelResponse create_return_label_send(id)
Send a return record's label link to the buyer through the order messages.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateReturnLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_return

> crate::models::GetReturnResponse get_return(id)
Get one return record.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetReturnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_return_back_to_selling

> crate::models::GetReturnBackToSellingResponse get_return_back_to_selling(id)
What an inspected or restocked return can do next (\"Back to selling\"): relist on the marketplaces it came off (restockPrompt: republish with POST /v1/restock-prompts/{id}/republish), the condition downgrades (apply with the listing bulk update), and whether grading (worth >= $100), rentals and wholesale apply. choices lists what applies now. Read-only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetReturnBackToSellingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_return_refund_quote

> crate::models::GetReturnRefundQuoteResponse get_return_refund_quote(id)
What a refund on this return sends back, in cents: what is left on the order (capCents less refundedCents) less the restocking fee, plus the fee the store return policy would set (policy.percent / policy.cents).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetReturnRefundQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_policy_returns

> crate::models::ListPolicyReturnsResponse list_policy_returns(order_id)
Returns Crossly buyers opened under your return policy or try at home; filter by orderId.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**order_id** | Option<**String**> |  |  |

### Return type

**crate::models::ListPolicyReturnsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_returns

> crate::models::ListReturnsResponse list_returns(status, source, page, limit, assignee)
List returns. Default: your return records (the physical-return workflow), status=open|closed|<exact>. source=request: the OPEN return requests buyers made on the Crossly marketplace, newest first; accept or decline each with POST /v1/returns/{id}/accept | decline.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> | 'open' (requested … inspected), 'closed' (restocked, damaged, resold, cancelled) or one exact status. |  |
**source** | Option<**String**> | 'request': the open buyer return requests from the Crossly marketplace instead of your return records. |  |
**page** | Option<**i32**> |  |  |[default to 1]
**limit** | Option<**i32**> | Page size, at most 100. |  |[default to 25]
**assignee** | Option<**String**> | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id. |  |

### Return type

**crate::models::ListReturnsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_return

> crate::models::GetReturnResponse update_return(id, update_return_request)
Transition return status (received/inspected/restocked) and bump inventory on restock.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_return_request** | **UpdateReturnRequest** |  | [required] |

### Return type

**crate::models::GetReturnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_return_assignee

> crate::models::UpdateOrderAssigneeResponse update_return_assignee()
Assign many returns to a teammate, round robin across several, or unassign them (null).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_return_assignee_by_id

> crate::models::UpdateOrderAssigneeByIdResponse update_return_assignee_by_id(id)
Assign one return to a teammate, or unassign it (null).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::UpdateOrderAssigneeByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

