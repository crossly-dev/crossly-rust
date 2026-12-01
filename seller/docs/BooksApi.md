# \BooksApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_book_expense**](BooksApi.md#create_book_expense) | **POST** /v1/books/expenses | Log a business expense: date, amountCents, a Schedule C category, vendor, description, receipt link, optionally recurring monthly or yearly.
[**create_book_expense_import**](BooksApi.md#create_book_expense_import) | **POST** /v1/books/expenses/import | Import expenses from CSV text (`csv`; headers date, amount, category, vendor, note). With commit false (default) answers a preview: each row with its errors and whether it repeats an expense already in the books (same date, amount and vendor) or an earlier row; commit true imports the valid new rows as source csv.
[**create_book_receipt_inbox_receipt_accept**](BooksApi.md#create_book_receipt_inbox_receipt_accept) | **POST** /v1/books/receipt-inbox/receipts/{id}/accept | Book a pending receipt as one expense (source email, the attachment as its receipt). Fields given (date, amountCents, category, vendor, description) replace the pre-fill. Accepting twice answers the same expense.
[**create_book_receipt_inbox_receipt_dismiss**](BooksApi.md#create_book_receipt_inbox_receipt_dismiss) | **POST** /v1/books/receipt-inbox/receipts/{id}/dismiss | Dismiss a pending receipt: it never reaches the books.
[**delete_book_expense**](BooksApi.md#delete_book_expense) | **DELETE** /v1/books/expenses/{id} | Delete a logged expense. It leaves the P&L and the exports.
[**get_book**](BooksApi.md#get_book) | **GET** /v1/books | Profit and loss for a year and period on the Schedule C lines: income, COGS, gross profit, expenses (marketplace fees, postage, mileage, your categories), net profit, monthly table, per-marketplace table with 1099-K expectations, Part III COGS, estimated tax and sales tax collected by marketplaces. Money in cents.
[**get_book1099k**](BooksApi.md#get_book1099k) | **GET** /v1/books/1099k | Per marketplace for a year: the 1099-K gross you recorded beside the gross Crossly computed, the difference, and whether a form is expected (federal: over $20,000 and over 200 transactions).
[**get_book_expense**](BooksApi.md#get_book_expense) | **GET** /v1/books/expenses | Your logged business expenses in a year and period (recurring ones expanded), with their Schedule C category. Amounts in cents.
[**get_book_nexus**](BooksApi.md#get_book_nexus) | **GET** /v1/books/nexus | Sales-tax economic nexus for your direct channels (Crossly storefront, wholesale, POS, live, your own web stores): taxable sales and transactions per ship-to state over the trailing 12 months and the calendar year to date, against the state threshold (as of 2026), with progress and status (below, approaching at 80%, over). Marketplace-facilitated sales, exempt (resale certificate) sales and sales outside the US are reported beside the totals, not in them. Money in cents. Not tax advice.
[**get_book_receipt_inbox**](BooksApi.md#get_book_receipt_inbox) | **GET** /v1/books/receipt-inbox | Your receipt inbox: the receipts+<token>@email.crossly.net address to email or forward receipts to, whether it is on, how many receipts wait, and when the last one arrived.
[**get_book_receipt_inbox_receipt**](BooksApi.md#get_book_receipt_inbox_receipt) | **GET** /v1/books/receipt-inbox/receipts | Receipts emailed to your receipt inbox, newest first, with the pre-filled vendor, amount (cents), date, suggested Schedule C category and the attachment link. status pending (default), accepted or dismissed. Paged.
[**get_book_tax_profile**](BooksApi.md#get_book_tax_profile) | **GET** /v1/books/tax-profile | Your tax profile: time zone for books boundaries, filing status, state, set-aside and rate assumptions, accounting method, and business name, EIN and address.
[**get_book_transaction**](BooksApi.md#get_book_transaction) | **GET** /v1/books/transactions | The sale rows behind any P&L line, newest first: gross, refunded, fee and fee source, shipping, COGS, tax collected and net, in cents.
[**update_book1099k**](BooksApi.md#update_book1099k) | **PUT** /v1/books/1099k | Record what a marketplace reported on its 1099-K for a year (gross in cents, transactions, notes). Answers the year's reconciliation, as GET /v1/books/1099k does.
[**update_book_expense**](BooksApi.md#update_book_expense) | **PATCH** /v1/books/expenses/{id} | Change a logged expense.
[**update_book_tax_profile**](BooksApi.md#update_book_tax_profile) | **PUT** /v1/books/tax-profile | Update your tax profile: time zone, filing status, state, set-aside and rate assumptions (basis points), accounting method, business name, EIN and address. Fields left out are unchanged.



## create_book_expense

> crate::models::CreateBookExpenseResponse create_book_expense(create_book_expense_request)
Log a business expense: date, amountCents, a Schedule C category, vendor, description, receipt link, optionally recurring monthly or yearly.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_book_expense_request** | **CreateBookExpenseRequest** |  | [required] |

### Return type

**crate::models::CreateBookExpenseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_book_expense_import

> crate::models::CreateBookExpenseImportResponse create_book_expense_import()
Import expenses from CSV text (`csv`; headers date, amount, category, vendor, note). With commit false (default) answers a preview: each row with its errors and whether it repeats an expense already in the books (same date, amount and vendor) or an earlier row; commit true imports the valid new rows as source csv.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBookExpenseImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_book_receipt_inbox_receipt_accept

> crate::models::CreateBookReceiptInboxReceiptAcceptResponse create_book_receipt_inbox_receipt_accept(id)
Book a pending receipt as one expense (source email, the attachment as its receipt). Fields given (date, amountCents, category, vendor, description) replace the pre-fill. Accepting twice answers the same expense.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The receipt id (from GET /v1/books/receipt-inbox/receipts). | [required] |

### Return type

**crate::models::CreateBookReceiptInboxReceiptAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_book_receipt_inbox_receipt_dismiss

> crate::models::CreateBookReceiptInboxReceiptDismissResponse create_book_receipt_inbox_receipt_dismiss(id)
Dismiss a pending receipt: it never reaches the books.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The receipt id (from GET /v1/books/receipt-inbox/receipts). | [required] |

### Return type

**crate::models::CreateBookReceiptInboxReceiptDismissResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_book_expense

> crate::models::DeleteStoryResponse delete_book_expense(id)
Delete a logged expense. It leaves the P&L and the exports.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The expense id. | [required] |

### Return type

**crate::models::DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book

> crate::models::GetBookResponse get_book(year, period, tz)
Profit and loss for a year and period on the Schedule C lines: income, COGS, gross profit, expenses (marketplace fees, postage, mileage, your categories), net profit, monthly table, per-marketplace table with 1099-K expectations, Part III COGS, estimated tax and sales tax collected by marketplaces. Money in cents.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**year** | Option<**i32**> | Tax year. Default the current year. |  |
**period** | Option<**String**> | fy = full year (default), ytd, q1-q4, m01-m12. Boundaries are in your tax-profile time zone. |  |
**tz** | Option<**String**> | IANA zone; default your tax profile zone. |  |

### Return type

**crate::models::GetBookResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book1099k

> crate::models::GetBook1099kResponse get_book1099k(year)
Per marketplace for a year: the 1099-K gross you recorded beside the gross Crossly computed, the difference, and whether a form is expected (federal: over $20,000 and over 200 transactions).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**year** | Option<**i32**> | Tax year. Default the current year. |  |

### Return type

**crate::models::GetBook1099kResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_expense

> crate::models::GetBookExpenseResponse get_book_expense(year, period, category, page, size)
Your logged business expenses in a year and period (recurring ones expanded), with their Schedule C category. Amounts in cents.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**year** | Option<**i32**> | Tax year. Default the current year. |  |
**period** | Option<**String**> | fy = full year (default), ytd, q1-q4, m01-m12. Boundaries are in your tax-profile time zone. |  |
**category** | Option<**String**> | An expense category id, e.g. supplies, postage, software_subscriptions. |  |
**page** | Option<**i32**> | 1-indexed page. Default 1. |  |
**size** | Option<**i32**> | Rows per page, at most 100. Default 25. |  |

### Return type

**crate::models::GetBookExpenseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_nexus

> crate::models::GetBookNexusResponse get_book_nexus()
Sales-tax economic nexus for your direct channels (Crossly storefront, wholesale, POS, live, your own web stores): taxable sales and transactions per ship-to state over the trailing 12 months and the calendar year to date, against the state threshold (as of 2026), with progress and status (below, approaching at 80%, over). Marketplace-facilitated sales, exempt (resale certificate) sales and sales outside the US are reported beside the totals, not in them. Money in cents. Not tax advice.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBookNexusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_receipt_inbox

> crate::models::GetBookReceiptInboxResponse get_book_receipt_inbox()
Your receipt inbox: the receipts+<token>@email.crossly.net address to email or forward receipts to, whether it is on, how many receipts wait, and when the last one arrived.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBookReceiptInboxResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_receipt_inbox_receipt

> crate::models::GetBookReceiptInboxReceiptResponse get_book_receipt_inbox_receipt(status, page, size)
Receipts emailed to your receipt inbox, newest first, with the pre-filled vendor, amount (cents), date, suggested Schedule C category and the attachment link. status pending (default), accepted or dismissed. Paged.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**page** | Option<**i32**> |  |  |
**size** | Option<**i32**> |  |  |

### Return type

**crate::models::GetBookReceiptInboxReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_tax_profile

> crate::models::GetBookTaxProfileResponse get_book_tax_profile()
Your tax profile: time zone for books boundaries, filing status, state, set-aside and rate assumptions, accounting method, and business name, EIN and address.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBookTaxProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_book_transaction

> crate::models::GetBookTransactionResponse get_book_transaction(year, period, tz, platform, status, page, size)
The sale rows behind any P&L line, newest first: gross, refunded, fee and fee source, shipping, COGS, tax collected and net, in cents.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**year** | Option<**i32**> | Tax year. Default the current year. |  |
**period** | Option<**String**> | fy = full year (default), ytd, q1-q4, m01-m12. Boundaries are in your tax-profile time zone. |  |
**tz** | Option<**String**> | IANA zone; default your tax profile zone. |  |
**platform** | Option<**String**> | One platform id. |  |
**status** | Option<**String**> | completed = counted in income; pending = details not in yet (no money); default all. |  |
**page** | Option<**i32**> | 1-indexed page. Default 1. |  |
**size** | Option<**i32**> | Rows per page, at most 100. Default 50. |  |

### Return type

**crate::models::GetBookTransactionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_book1099k

> crate::models::GetBook1099kResponse update_book1099k(update_book1099k_request)
Record what a marketplace reported on its 1099-K for a year (gross in cents, transactions, notes). Answers the year's reconciliation, as GET /v1/books/1099k does.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_book1099k_request** | **UpdateBook1099kRequest** |  | [required] |

### Return type

**crate::models::GetBook1099kResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_book_expense

> crate::models::CreateBookExpenseResponse update_book_expense(id, update_book_expense_request)
Change a logged expense.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The expense id. | [required] |
**update_book_expense_request** | **UpdateBookExpenseRequest** |  | [required] |

### Return type

**crate::models::CreateBookExpenseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_book_tax_profile

> crate::models::GetBookTaxProfileResponse update_book_tax_profile(update_book_tax_profile_request)
Update your tax profile: time zone, filing status, state, set-aside and rate assumptions (basis points), accounting method, business name, EIN and address. Fields left out are unchanged.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_book_tax_profile_request** | **UpdateBookTaxProfileRequest** |  | [required] |

### Return type

**crate::models::GetBookTaxProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

