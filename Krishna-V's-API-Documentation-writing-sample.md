# Sample Stripe API Documentation

## Introduction

### What is Stripe
Stripe is...

### What can Stripe API be used for
Use this API for ....

## How to connect to the Stripe API

To connect to Stripe API, you need to use the ... base URL.

You also need to register for an account on stripe.com to ...

## How to authenticate to the Stripe API

Go there ... do that ... obtain the API key

Stripe API supports the following types of authentication:
- bearer token

Authentication Example:

## Requests and responses of the Stripe API

Requests you can use:


Responses you can expect:


## Functionality of the Stripe API

As a developer using the Stripe API, you can
- Check the Balance ...

### Balance

You can use the balance request to ...

#### Operation and Endpoint details

Use the `GET` operation for balance requests.

Use the `{{baseUrl}}/v1/balance` endpoint for balance requests.

#### Responses

Response code: `401 Unauthorized`

`{`
    `"error": {`
        `"message": "Invalid API Key provided: <BearerT************************************************************************************************************AwS2",`
        `"type": "invalid_request_error"`
    `}`
`}`

#### Parameters

Information on parameters

