Welcome to the api_documentation_writing_sample wiki!

This is the technical writing portfolio of Stacey Charters.

# Sample Stripe API Documentation 
## Introduction 
-> What is Stripe; What's this API all about; Use this API for... financial management of online stores...

## How to Connect to the Strip API
...To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

##How to Authenticate to the Stripe API
Go there...do that...obtain the API key.
Stripe API supports the following types of authentication:
- bearer token...
Give an example of how it may look like:

curl https://api.stripe.com/v1/charges \
  -u sk_test_26PHem9...U623DfE1x4sdsk_test_26PHem9AhJZvU623DfE1x4sd:
The colon prevents curl from asking for a password.

## Requests and Responses of the Stripe API
What are the requests you can use...
What can you expect as a repsonse...

## Functionality
What can one do using the Stripe API?
As a developer, you can:
- Check balances on a credit card
- Upload files


# Request Data
Use these common HTTP methods when requesting data using the API

## Retrieve balance
End-point for this `GET` operation:
`{{baseUrl}}/v1/balance`

Responses will return standard code.

Example:
```
{`
    `"error": {`
        `"message": "Invalid API Key provided: <BearerT*ken>",`
        `"type": "invalid_request_error"`
    `}`
`}
```




