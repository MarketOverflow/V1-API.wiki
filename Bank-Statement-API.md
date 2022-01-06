Market Overflow Bank Statement API is available for lenders to retrieve a read-only copy of the bank statement submitted by the lead they have accepted on time of processing.

# Authentication

Market Overflow Bank Statement API uses [Basic Authentication](https://swagger.io/docs/specification/authentication/basic-authentication/).

You must encode your given username and password joined by a single colon using [base64](https://en.wikipedia.org/wiki/Base64).

You can try encoding sample credentials [here](https://www.base64encode.org).

This value must be supplied in the request header **Authorization: Basic <base64_encoded_credentials>**.

**Example Credentials**: Username: **ovf**  Password: **3KQcd+P$**

**Request Header**: Authorization: **Basic b3ZmIDozS1FjZCtQJA==**

In addition, the API is only accessible via [HTTPS](https://en.wikipedia.org/wiki/HTTPS).

# Retrieve By Id
GET /api/BankStatement/Get/{Id}

The Id is the tracking Id provided by Overflow when referring a lead.

Response Code: 200

Response Content Type: application/json

Response Body: Json Bank Statement

# Retrieve By Email
GET /api/BankStatement/Token?token={token}

The token is the email of the accepted lead encoded via Base64

Response Code: 200

Response Content Type: application/json

Response Body: Json Bank Statement

# Test Ennvironment
https://test.overflow.com.au/swagger/