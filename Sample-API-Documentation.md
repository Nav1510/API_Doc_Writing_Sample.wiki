# Razorpay

## What is Orders API?

The **Orders API** enables businesses to **create and manage orders**, which serve as a key step in initiating and tracking payments.

## How to Connect?
Use the Base URL: https://api.razorpay.com/v1, and append the appropriate endpoint path to the base URL.

**Note:** You also need to register for an account on [Razorpay](razorpay.com) to be able to have full access.

## How to Authenticate?
Razorpay uses Basic Authentication to authenticate API requests. Provide your **Key ID** as the username and your **Key Secret** as the password.

For example, if your API credentials are:

`Key ID: rzp_test_123456789`\
`Key Secret: your_key_secret`

the authentication configuration would look like:

`Username: rzp_test_123456789`\
`Password: your_key_secret`

## Supported Requests

|Request|HTTP Method|Endpoint|Description|
|---|---|---|---|
|Create order|`POST`|`/v1/orders`|Creates an order for the payment|
|Fetch order|`GET`|`/v1/orders/{order_id}`|Retrieves details of a specific order|
|Fetch all orders|`GET`|`/v1/orders`|Retrieves the list of created orders|

## Create an Order
Use the `Create an Order` request to create an order and generate a unique order ID by specifying basic details such as the amount and currency.

### Endpoint
Use the `POST` operation for this request.\
Use the endpoint: `[/v1/orders](https://api.razorpay.com/v1/orders)`

### Responses
Responses will return standard codes.

**Code `200: OK`**: Returned when the request is successful.

```json
`{
    "amount": 10000,
    "amount_due": 10000,
    "amount_paid": 0,
    "attempts": 0,
    "created_at": 1755598355,
    "currency": "INR",
    "entity": "order",
    "id": "order_R79imLhexM52Pi",
    "notes": {
        "notes_key_1": "Tea, Earl Grey, Hot",
        "notes_key_2": "Tea, Earl Grey… decaf."
    },
    "offer_id": null,
    "receipt": "Receipt no. 1",
    "status": "created"
}`
```
**Code `400: Bad Request`**: Returned when the request contains an invalid value for a parameter such as `receipt`; the value must conform to the expected format and length.

```json
`{
    "error": {
        "code": "BAD_REQUEST_ERROR",
        "description": "Authentication failed"
    }
}`
```
The `receipt` parameter is used to associate the Razorpay order with the corresponding order in your application. For example, you can pass ORD-10025 as the receipt value for your internal order number 10025.

### Parameters
|Parameter|Type|Required|Description|
|---|---|---|---|
|`receipt`|string|No|A unique identifier for the order provided by the merchant.|