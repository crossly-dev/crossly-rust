# \WebhooksApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_webhook**](WebhooksApi.md#create_webhook) | **POST** /v1/webhooks | Register a webhook of any type (kind: json|slack|discord|teams|telegram|google_chat|mattermost|basecamp|zapier; default json). eventDelivery false = automation only (notify.* steps). Returns the signing secret once (json).
[**create_webhook_delivery_redeliver**](WebhooksApi.md#create_webhook_delivery_redeliver) | **POST** /v1/webhooks/{id}/deliveries/{deliveryId}/redeliver | Redeliver one past delivery: a new delivery (new Crossly-Delivery-Id) of the same event id and payload.
[**create_webhook_rotate_secret**](WebhooksApi.md#create_webhook_rotate_secret) | **POST** /v1/webhooks/{id}/rotate-secret | Rotate a signed (json) webhook’s signing secret. Returns the new secret once; for 24 h every delivery is signed with the old and the new secret (two v1 values in Crossly-Signature), so you can swap it without missing a delivery.
[**create_webhook_test**](WebhooksApi.md#create_webhook_test) | **POST** /v1/webhooks/{id}/test | Fire a test to one webhook: test.ping (json/zapier) or a test message (chat types), or a sample of any event (body {\"event\":\"order.created\"}, payload marked test: true).
[**delete_webhook**](WebhooksApi.md#delete_webhook) | **DELETE** /v1/webhooks/{id} | Delete a webhook endpoint.
[**get_webhook_delivery**](WebhooksApi.md#get_webhook_delivery) | **GET** /v1/webhooks/{id}/deliveries/{deliveryId} | Get one delivery to a webhook: event, status, attempts, the request sent (body and non-secret headers) and the response (HTTP status, body truncated to 2,000 characters, latency).
[**get_webhook_stream**](WebhooksApi.md#get_webhook_stream) | **GET** /v1/webhooks/stream | Stream this account's webhook events as they happen (SSE).
[**list_webhook_deliveries**](WebhooksApi.md#list_webhook_deliveries) | **GET** /v1/webhooks/{id}/deliveries | List deliveries to one webhook (30 days, newest first): event, status, attempts, last HTTP status and error, payload.
[**list_webhook_events**](WebhooksApi.md#list_webhook_events) | **GET** /v1/webhooks/events | List every webhook event you can subscribe to: id, group (family), label, description, and whether a workflow can start on it.
[**list_webhook_types**](WebhooksApi.md#list_webhook_types) | **GET** /v1/webhooks/types | List webhook types (json, slack, discord, teams, telegram, google_chat, mattermost, basecamp, zapier) with their fields and hosts.
[**list_webhooks**](WebhooksApi.md#list_webhooks) | **GET** /v1/webhooks | List your webhooks of every type. Optional: q (url, name, label or app), status (healthy|failing|disabled), event, kind, failing=true, page, pageSize.
[**update_webhook**](WebhooksApi.md#update_webhook) | **PATCH** /v1/webhooks/{id} | Edit a webhook: name, description, events, enabled, eventDelivery, and its destination fields (url, botToken, chatId, channel, headers). The type never changes.



## create_webhook

> crate::models::CreateWebhookResponse create_webhook(create_webhook_request)
Register a webhook of any type (kind: json|slack|discord|teams|telegram|google_chat|mattermost|basecamp|zapier; default json). eventDelivery false = automation only (notify.* steps). Returns the signing secret once (json).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_webhook_request** | **CreateWebhookRequest** |  | [required] |

### Return type

**crate::models::CreateWebhookResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_webhook_delivery_redeliver

> crate::models::CreateWebhookDeliveryRedeliverResponse create_webhook_delivery_redeliver(id, delivery_id)
Redeliver one past delivery: a new delivery (new Crossly-Delivery-Id) of the same event id and payload.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**delivery_id** | **String** |  | [required] |

### Return type

**crate::models::CreateWebhookDeliveryRedeliverResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_webhook_rotate_secret

> crate::models::CreateWebhookRotateSecretResponse create_webhook_rotate_secret(id)
Rotate a signed (json) webhook’s signing secret. Returns the new secret once; for 24 h every delivery is signed with the old and the new secret (two v1 values in Crossly-Signature), so you can swap it without missing a delivery.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateWebhookRotateSecretResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_webhook_test

> crate::models::CreateWebhookTestResponse create_webhook_test(id, create_webhook_test_request)
Fire a test to one webhook: test.ping (json/zapier) or a test message (chat types), or a sample of any event (body {\"event\":\"order.created\"}, payload marked test: true).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_webhook_test_request** | Option<**CreateWebhookTestRequest**> |  |  |

### Return type

**crate::models::CreateWebhookTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_webhook

> crate::models::OkResponse delete_webhook(id)
Delete a webhook endpoint.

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


## get_webhook_delivery

> crate::models::GetWebhookDeliveryResponse get_webhook_delivery(id, delivery_id)
Get one delivery to a webhook: event, status, attempts, the request sent (body and non-secret headers) and the response (HTTP status, body truncated to 2,000 characters, latency).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**delivery_id** | **String** |  | [required] |

### Return type

**crate::models::GetWebhookDeliveryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_webhook_stream

> String get_webhook_stream()
Stream this account's webhook events as they happen (SSE).

A long-lived text/event-stream. Each event is one `data:` line of JSON: {eventName, eventId, createdAt, payload}. Used by `crossly dev` to forward live events to a local URL without exposing the machine to the internet. Does not replay history — you see what happens from the moment you connect.

### Parameters

This endpoint does not need any parameter.

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/event-stream, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_webhook_deliveries

> crate::models::ListWebhookDeliveriesResponse list_webhook_deliveries(id, status, limit)
List deliveries to one webhook (30 days, newest first): event, status, attempts, last HTTP status and error, payload.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**status** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |[default to 25]

### Return type

**crate::models::ListWebhookDeliveriesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_webhook_events

> crate::models::ListWebhookEventsResponse list_webhook_events()
List every webhook event you can subscribe to: id, group (family), label, description, and whether a workflow can start on it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListWebhookEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_webhook_types

> crate::models::ListWebhookTypesResponse list_webhook_types()
List webhook types (json, slack, discord, teams, telegram, google_chat, mattermost, basecamp, zapier) with their fields and hosts.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListWebhookTypesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_webhooks

> crate::models::ListWebhooksResponse list_webhooks()
List your webhooks of every type. Optional: q (url, name, label or app), status (healthy|failing|disabled), event, kind, failing=true, page, pageSize.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListWebhooksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_webhook

> crate::models::UpdateWebhookResponse update_webhook(id, update_webhook_request)
Edit a webhook: name, description, events, enabled, eventDelivery, and its destination fields (url, botToken, chatId, channel, headers). The type never changes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_webhook_request** | Option<**UpdateWebhookRequest**> |  |  |

### Return type

**crate::models::UpdateWebhookResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

