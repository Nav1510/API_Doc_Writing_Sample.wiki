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
