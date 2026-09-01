# Razorpay

## What is Orders API?

The **Orders API** enables businesses to **create and manage orders**, which serve as a key step in initiating and tracking payments.

## How to connect?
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
Creates an order using the basic details such as payment amount and currency.

### Endpoint
POST /v1/orders
**Note:** Append this endpoint to the Base URL to initiate this API request.

### Request Headers
 