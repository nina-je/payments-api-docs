# API Testing Guide: Payments API (v1.0)

## System overview

The Payments API coordinates and monitors transactions between client applications and external financial systems.

* **Base URL (Sandbox)**: <https://api.test.payments.com/v1>

* **Data format**: JSON

* **Authentication**: Bearer Token (API key)

## Key endpoints

| Method | Endpoint | Description | Risk Level |
| ------ | -------- | ----------- | ---------- |
| POST | `/payments` | Initiates a payment transaction. | High |

## Testing scenarios

Use the following matrix to validate the `/payments` endpoint implementation.

### Functional testing (Happy path)

| ID | Scenario | Input | Expected status | Note |
| -- | -------- | ----- | --------------- | ---- |
| PAY-01 | Successful authorization | `tok_visa_success` | `201 Created` | Check if `paymentId` is generated. |
| PAY-02 | Minimal request | `tok_visa_success` | `201 Created` | Test with required fields only. |
| SEC-01 | Idempotency test | Send same request twice | `201 Created` | System returns the same `paymentId`. |

### Edge cases and error handling (Negative tests)

| ID | Scenario | Input | Expected status | Note |
| -- | -------- | ----- | --------------- | ---- |
| ERR-01 | Insufficient funds | `tok_visa_declined` | `402 Payment Required` | `insufficient_funds` |
| ERR-02 | Card expired | `tok_visa_expired` | `402 Payment Required` | `card_expired` |
| ERR-03 | Missing amount | Empty `amount` field | `400 Bad Request` | `missing_required_param` |
| ERR-04 | Invalid currency | `currency: CCC` | `400 Bad Request` | `invalid_currency` |

## Security checklist

Since this API handles sensitive financial data, the following must be verified:

* **Data masking**: Card numbers or sensitive tokens must be masked in server logs.

* **HTTPS enforcement**: The API rejects any request made over unencrypted `HTTP`.

* **Idempotency**: Sending the same request twice does not result in duplicate records.

* **Input sanitization**: User-provided strings (like `description`) must be stripped of malicious characters to prevent injection-style attacks, like SQLi or XSS.

## Testing tools

* **Postman**: For manual endpoint validation and automated collection runs.

* **cURL**: For quick command line testing.

* **MockServer**: To simulate external system downtimes (503 errors).
