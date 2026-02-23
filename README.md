# Payments API

> Note: When writing these examples, I assumed the role of a Technical Writer in a fictional company that develops a Payments API, so all examples are illustrative.

The Payments API is a system that coordinates and monitors transactions between client systems and external financial systems. Its primary use is for processing credit cards and e-commerce transactions.

The API uses **REST architecture** and **JSON** data format.

## Project structure

This repository is organized as follows:

* [openapi.yaml](openapi.yaml) - The full API specification (OpenAPI 3.0)

* [examples](./examples) - A collection of JSON snippets for request, responses, and errors.

* [docs](./docs/) - Detailed documentation

  * [Status codes and errors](./docs/status-codes.md)

  * [Testing guide](./docs/testing-guide.md)

* [webhooks](./webhooks/) - Integration guide for asynchronous notifications.

## Authentication

This API requires authentication so all requests must include a bearer token in the `Authorization` header.

| Header | Required | Description | Example |
| ------ | -------- | ----------- | ------- |
| `Authorization` | yes | Bearer API key generated in your dashboard. | Bearer <YOUR_TOKEN> |

## Environments

* **Sandbox (test)**: <https://api.test.payments.com/v1>

* **Production**: <https://api.payments.com/v1>

## Endpoint: Create a payment `POST /payments`

### Description

Initiates a payment transaction.

### Request headers

| Header | Required | Description | Example |
| ------ | -------- | ----------- | ------- |
| `Authorization` | yes | Bearer API key. | Bearer <YOUR_TOKEN> |

### Request body

| Field | Type | Required | Description | Example |
| ----- | ---- | -------- | ----------- | ------- |
| `amount` | number | yes | Payment amount. | `50.50` |
| `currency` | string | yes | ISO 4217 currency code. | `EUR` |
| `paymentSource` | string | yes | Payment source. Can be a payment card token. | `tok_visa_123` |
| `customerId` | string | no | Unique customer identifier. | `cust_4455` |
| `description` | string | no | Payment description. | `Premium subscription` |

**Request example**

```JSON
{
  "amount": 50.50,
  "currency": "EUR",
  "paymentSource": "tok_visa_123",
  "description": "Premium subscription",
  "customerId": "cust_4455"
}
```

### Response body

| Field | Type | Required | Description | Example |
| ----- | ---- | -------- | ----------- | ------- |
| `paymentId` | string | yes | Unique payment identifier. | `pay_98765XYZ` |
| `status` | string | yes | Current payment status. | `pending` |
| `amount` | number | yes | Payment amount. | `50.50` |
| `currency` | string | yes | ISO 4217 currency code. | `EUR` |
| `customerId` | string | no | Unique customer identifier. | `cust_4455` |
| `createdAt` | string | yes | ISO 8601 timestamp of payment creation. | `2026-02-11T14:00:00Z` |

**Response example**

```JSON
{
  "paymentId": "pay_98765XYZ",
  "status": "pending",
  "amount": 50.50,
  "currency": "EUR",
  "customerId": "cust_4455",
  "createdAt": "2026-02-11T14:00:00Z"
}
```

## Error handling

The Payments API uses HTTP status codes to show the success or failure of an API request. Check the [Status codes](./docs/status-codes.md) for a full list of status codes and errors.

### Error response body

| Field | Type | Required | Description | Example |
| ----- | ---- | -------- | ----------- | ------- |
| `code` | string | yes | Short error description. | `card_expired` |
| `message` | string | yes | User-friendly error message with more details. | `Your transaction was declined because your card expired. Please use a valid card and try again.` |
| `param` | string | no | Parameter that caused the error. | `paymentSource` |

**Error response example**

```JSON
{
  "error": {
    "code": "card_expired",
    "message": "Your transaction was declined because your card expired. Please use a valid card and try again.",
    "param": "paymentSource"
  }
}
```

### Common errors

| Code | Name | Description |
| ---- | ---- | ----------- |
| `400` | Bad Request | Invalid parameters or missing required fields. |
| `401` | Unauthorized | Invalid or missing API key. |
| `402` | Payment Required | Transaction was declined (e.g., `card_expired`) |
| `500` | Server Error | Internal server error. Please try again later. |

**Tip**: For `402` errors, the response body contains a specific `code` that identifies the decline reason.

## Webhooks

The Payments API can notify your system that an event happened because due to the asynchronous nature of the payment process, your system cannot immediately know the final payment status.

For more information please check out the [Payments API webhook docs](https://github.com/nina-je/payments-api-webhooks-docs).
