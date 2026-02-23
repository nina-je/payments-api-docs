# Status codes

## Transaction statuses

Every payment object has a `status` field that represents its current state in the processing lifecycle.

| Status | Description | Recommended action |
| ------ | ----------- | ------------------ |
| `pending` | The payment was received and being processed by the financial system. | Do not complete the request yet. Wait for a webhook notification or poll the GET endpoint for updates. |
| `succeeded` | The transaction was successful and the funds are captured. | Success. You can complete the request per your business logic. |
| `failed` | The transaction was declined or an error occurred during processing. | Transaction closed. Notify the user and prompt them to try an alternative payment method. |

## HTTP response codes

| Code | Name | Meaning |
| ---- | ---- | ------- |
| `201` | `Created` | The payment request was accepted and a `paymentId` generated. |
| `400` | `Bad Request` | The request was invalid (e.g., missing `amount` field). Check the error `message` for details. |
| `401` | `Unauthorized` | No valid API key was provided in the header. |
| `402` | `Payment Required` | The parameters were valid but the transaction failed (e.g., `insufficient_funds` or `card_expired`). |
| `404` | `Not Found` | The requested resource (e.g., `paymentId`) was missing. |
| `500` | `Internal Server Error` | Something went wrong on our end. This is rare and usually temporary. |

## Detailed error codes for 402 errors

When you receive a `402 Payment Required` status, check the `error.code` field in the JSON response to see the cause of error.

| Error code | Reason | Suggested user message |
| ---------- | ------ | ---------------------- |
| `insufficient_funds` | The card does not have sufficient balance. | "Your transaction was declined due to insufficient funds. Please check your balance and try again." |
| `card_expired` | The card's expiration date has passed. | "Your transaction was declined because your card expired. Please use a valid card and try again." |
| `processing_error` | A temporary error occurred on the bank side. | "An unexpected error occurred while processing your transaction. Please try again later." |

**Tip**: Check the [examples](../examples) folder for JSON snippets of success and error scenarios.
